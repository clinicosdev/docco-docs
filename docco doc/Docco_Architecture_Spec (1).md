# Docco — Platform Architecture Specification
**Classification: Internal Engineering · Version 1.0 · June 2026**
**Authors: Principal Engineering · Status: Pre-development reference**

---

> This document is the authoritative architecture specification for Docco. It is written to be handed to a team of senior engineers before a single line of production code is written. Every decision here has a reason. Every trade-off is named.

---

## 1. Vision

### Philosophy

Docco is not a clinic management app. It is a **platform** on which clinic management is one of many applications. This distinction is not semantic — it is the most consequential architectural decision we make on day one.

A clinic app is built around features: appointments, prescriptions, billing. A platform is built around **tenants, identity, membership, and resources**. Features are modules that plug into the platform. The platform itself is the product.

Every major SaaS company that has achieved durable scale — Salesforce, Notion, Slack, GitHub, Linear, Stripe — made this bet early. They built the platform first, then built products on top of it. The companies that built features first spent years rewriting their core to support enterprise customers, multi-org users, and white-label use cases. We will not make that mistake.

### Why multi-tenancy?

A single deployment of Docco serves thousands of clinics simultaneously. Each clinic is a **tenant**: a completely isolated unit of data, configuration, and users. Multi-tenancy means:

- One codebase, one deployment, infinite clinics
- Operational cost scales sub-linearly with tenant count
- A bug fix or feature ships to all clinics simultaneously
- Enterprise customers can have their own isolated environment on the same infrastructure

### Why organization-first?

Users do not exist in isolation. A doctor at City Ortho Clinic is a different entity from the same doctor at Metro Hospital. Their permissions, their patient access, their billing context — all of it is defined by their relationship to an organization, not by who they are as a global user.

This is why the hierarchy is `Platform → Organization → User`, not `User → Organization`. The organization is the unit of trust. Everything is scoped to it.

### Why does everything belong to a tenant?

Data isolation is not just a security feature — it is a legal requirement (DPDP Act 2023, HIPAA alignment) and a trust guarantee. A patient record created at Clinic A must be physically unreachable by Clinic B, regardless of what code runs. The architecture must enforce this at the data layer, not just the application layer.

---

## 2. High-Level Hierarchy

```
Platform (Docco)
│
├── Users (global identity)
│
└── Organizations (Tenants)
    │
    ├── Branches (physical locations)
    │   │
    │   └── Departments (e.g. OPD, IPD, Lab, Pharmacy)
    │
    ├── Members (User ↔ Organization relationship)
    │   │
    │   ├── Roles (Owner, Admin, Doctor, Nurse, etc.)
    │   │
    │   └── Permissions (resource-level grants)
    │
    └── Resources
        ├── Patients
        ├── Appointments
        ├── Prescriptions
        ├── Billing records
        ├── Inventory
        ├── Lab orders
        └── Documents
```

### Layer definitions

**Platform:** The Docco infrastructure itself. It owns the global user registry, authentication, billing plans, and the tenant provisioning engine. No clinic-specific data lives here.

**User:** A global identity. A user is identified by their email or phone number. They have no inherent permissions anywhere. Permissions exist only through Memberships in Organizations. A user can belong to zero or many organizations.

**Organization (Tenant):** A clinic, hospital, or clinic chain. It is the root of all data ownership. Every record — patient, appointment, prescription — belongs to exactly one organization. An organization has a plan (subscription), branding configuration, and one or more branches.

**Branch:** A physical location. City Ortho Clinic's main location and satellite location are both branches of the same organization. Branches can have independent queues, staff, and schedules, but share the same patient master and billing configuration.

**Department:** A functional unit within a branch. OPD, IPD, Lab, Pharmacy, Radiology. Departments define the resource scope for role-based access — a pharmacist's permissions apply only within the Pharmacy department.

**Member:** The relationship record between a User and an Organization. It carries the role, branch assignments, department assignments, join date, and invitation metadata. This is the central RBAC anchor.

**Role:** A named collection of permissions assigned to a Member. Roles are defined at the organization level and can be customized. Built-in roles cannot be deleted, only extended.

**Permission:** A granular capability grant: `appointments:create`, `patients:view`, `billing:void`. Permissions are additive. Roles aggregate permissions. Members can have role-level and individual-level permission grants.

**Resource:** Any entity owned by an organization — patients, appointments, prescriptions, invoices, etc. Resources carry a `tenant_id` on every row. Access to a resource is always checked against the requesting member's permissions within that tenant context.

---

## 3. Identity Model

### Design principles

Identity is **global**. Authorization is **local** (scoped to a tenant). This separation is non-negotiable. It allows one user to be a doctor at Clinic A and a receptionist at Clinic B without any data bleed between the two contexts.

### Authentication methods

| Method | Implementation | Notes |
|---|---|---|
| Email + password | Argon2id hash, bcrypt fallback | Passwords never stored in plaintext |
| Google OAuth 2.0 | PKCE flow | Link to existing account if email matches |
| Apple Sign-in | OIDC | Required for iOS App Store |
| Phone OTP | SMS via AWS SNS / Kaleyra | Primary for Indian doctors without Google |
| Magic link | Time-limited signed URL | Fallback for low-friction access |
| SSO (SAML 2.0) | Phase 3, enterprise tier only | For hospital chains with IdPs |

### Token architecture

```
Access Token (JWT)
  ├── sub: user_id (UUID)
  ├── email: string
  ├── active_tenant: tenant_id (set on org switch)
  ├── active_role: role_slug
  ├── permissions: string[] (flattened, cached at login)
  ├── exp: 15 minutes
  └── jti: unique token ID (for revocation)

Refresh Token
  ├── Opaque random 256-bit string
  ├── Stored hashed in database (refresh_tokens table)
  ├── Expiry: 30 days (rolling)
  └── Bound to: user_id + device_fingerprint + IP range

Session
  ├── Stored in Redis with TTL
  ├── Key: session:{jti}
  └── Contains: user_id, tenant_id, device_id, issued_at
```

### Token flow

1. User authenticates → Auth service issues Access Token (JWT, 15 min) + Refresh Token (opaque, 30 days)
2. Access Token is stored in memory (never localStorage). Refresh Token in an HttpOnly, Secure, SameSite=Strict cookie.
3. On every API request: API gateway validates JWT signature + expiry + checks Redis session (not revoked).
4. On 401: client sends Refresh Token to `/auth/refresh` → new Access Token + rotated Refresh Token.
5. Logout: Refresh Token deleted from DB. `jti` added to Redis revocation set with TTL = remaining access token lifetime.

### MFA

- TOTP (Google Authenticator, Authy) — mandatory for Owner and Super Admin roles
- Aadhaar OTP — used as MFA for ABHA-linked workflows
- Recovery codes — 10 single-use codes generated at MFA setup, stored hashed
- MFA enforcement is configurable per organization (enterprise feature)

### Password reset

1. User requests reset → signed URL with 1-hour expiry sent to verified email/phone
2. URL contains `token` (random 256-bit, hashed in DB) and `user_id`
3. On reset: validate token, update password hash, invalidate all existing refresh tokens for user, force re-login
4. Audit log entry written with IP, user agent, timestamp

### Future SSO (SAML 2.0 / OIDC)

The identity model supports SSO from day one architecturally:
- `auth_providers` table links external IdP identities to internal `user_id`
- `organizations.sso_config` stores IdP metadata URL, entity ID, certificate
- JIT (Just-in-Time) provisioning: SSO login creates a Member record if none exists, using org-configured default role
- Org-enforced SSO: blocks password/social login for members of SSO-enabled orgs

---

## 4. Tenant Architecture

### Tenant provisioning lifecycle

```
Sign up
  → Create User (global)
  → Create Organization (tenant)
  → Provision tenant schema in PostgreSQL
  → Create default Branch ("Main")
  → Create Owner membership for founding user
  → Set plan: Free Trial (14 days)
  → Send welcome email + onboarding checklist
  → Emit: OrganizationCreated event
```

### Tenant data model

```sql
-- Global (public schema)
organizations
  id              UUID PK
  name            TEXT
  slug            TEXT UNIQUE          -- used in subdomains: slug.docco.in
  plan_id         UUID FK → plans
  status          TEXT                 -- active | suspended | cancelled | archived
  trial_ends_at   TIMESTAMPTZ
  created_at      TIMESTAMPTZ
  deleted_at      TIMESTAMPTZ          -- soft delete

organization_settings
  org_id          UUID FK → organizations
  key             TEXT
  value           JSONB
  -- e.g. key='branding', value={logo_url, primary_color, bot_name}
  -- e.g. key='specialty_preset', value="pediatrics"
  -- e.g. key='sso_config', value={idp_metadata_url, ...}
```

### Subdomain and custom domain

Every organization gets a subdomain: `{slug}.docco.in`.

Enterprise orgs can configure a custom domain: `app.cityortho.com`. The platform:
1. Provisions a TLS certificate via Let's Encrypt / AWS ACM
2. Updates Cloudflare DNS via API
3. Stores `custom_domain` on the organization record
4. Tenant resolver middleware matches requests by `Host` header before JWT validation

### Subscription and billing

Plans are defined in the platform (`plans` table). An organization's plan controls:
- Feature flags (which modules are enabled)
- Seat limits (max members)
- Storage quotas
- API rate limits
- Support tier

Billing is handled by Stripe. `stripe_customer_id` and `stripe_subscription_id` are stored on the organization. Webhooks from Stripe update the plan status in real time. Dunning logic (payment failure → grace period → suspension) is handled by a background worker.

### Tenant lifecycle states

```
Trial → Active → Suspended → Cancelled → Archived
                     ↑              ↓
                  Grace Period    Restore (within 90 days)
```

- Suspended: login blocked, data read-only, 14-day grace period
- Cancelled: login blocked, data frozen, 90-day restore window
- Archived: data exported to cold storage (S3 Glacier), schema dropped
- Restore: re-provisions schema from backup, reactivates subscription

### Data isolation

Schema-per-tenant in PostgreSQL. Each organization's data lives in `tenant_{org_id}` schema. The `public` schema contains only shared reference data (drugs, ICD codes, plans, global users). The tenant resolver middleware injects `SET search_path = tenant_{org_id}, public` into every database connection. No application-level `WHERE tenant_id = ?` filter is needed or allowed — the schema boundary enforces isolation physically.

---

## 5. Membership Model

### Why memberships, not user roles?

The naive approach is to store a `role` column on the `users` table. This fails the moment a user belongs to two organizations, or changes roles, or is invited to a new organization.

The correct model is a **Membership** record that represents the relationship between a User and an Organization. The membership carries the role, the permissions, the join date, the status (active/invited/suspended), and the branch/department scope.

```
users (global, public schema)
  id, email, phone, name, avatar_url, created_at

memberships (per-tenant schema)
  id              UUID PK
  user_id         UUID              -- reference to global users.id
  org_id          UUID              -- denormalized for index performance
  role_id         UUID FK → roles
  status          TEXT              -- invited | active | suspended | removed
  branches        UUID[]            -- branch scope (empty = all branches)
  departments     UUID[]            -- dept scope (empty = all departments)
  invited_by      UUID FK → users
  joined_at       TIMESTAMPTZ
  last_active_at  TIMESTAMPTZ
  created_at      TIMESTAMPTZ
```

### Invitation flow

```
Admin sends invite (email or phone)
  → Create membership record (status: invited)
  → Generate signed invitation token (24-hour expiry)
  → Send invite link: docco.in/invite/{token}
  → Emit: UserInvited event → WhatsApp/email notification

Invitee clicks link
  → If no account: create user, then activate membership
  → If has account: verify identity, activate membership
  → membership.status = 'active', joined_at = now()
  → Emit: UserJoined event
```

### Multi-org user experience

When a user belongs to multiple organizations, they see an org switcher on login. Switching org:
1. Issues new JWT with `active_tenant` set to selected org
2. Updates `active_tenant` in Redis session
3. Refreshes permission cache for new context
4. Does not require re-authentication

---

## 6. RBAC — Role-Based Access Control

### Design

Docco implements a hybrid **RBAC + resource-level permission** system, designed to evolve into ABAC (Attribute-Based Access Control) in Phase 3.

### Built-in roles (ordered by privilege)

| Role | Description | Key capabilities |
|---|---|---|
| `owner` | Founding member, one per org | All permissions + billing + delete org |
| `super_admin` | Delegated full admin | All permissions except billing and delete org |
| `admin` | Org-level administrator | Manage members, roles, settings, all modules |
| `doctor` | Clinical practitioner | EMR, prescriptions, appointments (own patients) |
| `receptionist` | Front desk | Queue, appointments, basic patient registration |
| `nurse` | Clinical support | Vitals, nursing notes, IPD observations |
| `lab_technician` | Lab operations | Lab orders, results, lab billing |
| `pharmacist` | Pharmacy operations | Inventory, drug dispense, pharmacy billing |
| `accountant` | Finance | Billing, receipts, reports, no clinical access |
| `viewer` | Read-only | View-only across assigned modules |

### Permission naming convention

```
{resource}:{action}:{scope}

Examples:
  patients:create           -- create any patient
  patients:view:own         -- view only own patients (assigned doctor)
  appointments:delete:own   -- delete only own appointments
  billing:void              -- void any receipt
  inventory:write           -- create/update inventory items
  reports:export            -- export data
  members:invite            -- invite new members
  settings:billing          -- access billing settings
```

### Permission resolution order

```
1. Check if user is Owner → grant all
2. Check explicit member-level DENY grants → deny
3. Check explicit member-level ALLOW grants
4. Check role-level permissions
5. Check department-level role overrides
6. Default → deny
```

### Custom roles

Organizations can create custom roles by composing permissions:

```sql
roles
  id          UUID PK
  org_id      UUID            -- NULL for system built-in roles
  name        TEXT
  slug        TEXT
  is_system   BOOLEAN
  permissions TEXT[]          -- e.g. ['patients:view', 'appointments:create']
  created_at  TIMESTAMPTZ

member_permission_overrides   -- individual-level grants/denies
  membership_id  UUID FK
  permission     TEXT
  granted        BOOLEAN      -- true = grant, false = deny
  granted_by     UUID FK
  created_at     TIMESTAMPTZ
```

### Future ABAC

The permission model is designed to accept attribute context without breaking existing RBAC:

```
can(user, 'patients:view', patient) where patient.assigned_doctor = user.id
can(user, 'appointments:create', branch) where branch in user.membership.branches
```

ABAC policies will be stored as JSON rules and evaluated by a policy engine (OPA — Open Policy Agent) in Phase 3. The existing permission check interface will not change — the implementation behind it evolves.

---

## 7. Database Architecture

### Strategy: Schema-per-tenant on PostgreSQL

Three options exist for multi-tenant database isolation:

| Strategy | Isolation | Complexity | Cost |
|---|---|---|---|
| Shared table (row-level) | Weak | Low | Low |
| Schema-per-tenant | Strong | Medium | Medium |
| Database-per-tenant | Maximum | High | High |

Schema-per-tenant gives strong isolation at manageable cost. It allows per-tenant point-in-time recovery, logical replication to analytics, and zero cross-tenant query risk. Database-per-tenant is reserved for enterprise contracts requiring dedicated infrastructure.

### UUID strategy

All primary keys are **UUID v7** (time-ordered UUIDs). UUID v7 embeds a timestamp prefix, making them:
- Sortable by creation time without a separate `created_at` index
- K-sortable in B-tree indexes (unlike UUID v4 which causes random page splits)
- Globally unique without coordination

Never use integer autoincrement PKs. They leak record counts (enumeration attack) and make horizontal sharding impossible.

### Standard audit columns (every table)

```sql
id           UUID DEFAULT gen_uuid_v7() PRIMARY KEY
created_at   TIMESTAMPTZ DEFAULT now() NOT NULL
updated_at   TIMESTAMPTZ DEFAULT now() NOT NULL
created_by   UUID         -- user_id of creator
updated_by   UUID         -- user_id of last editor
deleted_at   TIMESTAMPTZ  -- NULL = not deleted (soft delete)
deleted_by   UUID
version      INTEGER DEFAULT 1  -- optimistic locking
```

### Soft deletes

No production table uses `DELETE`. All deletions set `deleted_at`. Application queries always filter `WHERE deleted_at IS NULL`. A partial index on `deleted_at IS NULL` keeps these queries fast.

Hard deletes happen only via scheduled purge jobs (GDPR right-to-erasure requests), and only after an archive export to S3.

### Indexing strategy

```sql
-- Every foreign key gets an index
CREATE INDEX idx_memberships_user_id ON memberships(user_id);
CREATE INDEX idx_memberships_org_id ON memberships(org_id);

-- Soft delete filter (partial index — only indexes non-deleted rows)
CREATE INDEX idx_patients_active ON patients(id) WHERE deleted_at IS NULL;

-- Composite for common query patterns
CREATE INDEX idx_appointments_clinic_date 
  ON appointments(branch_id, scheduled_at) 
  WHERE deleted_at IS NULL AND status != 'cancelled';

-- Full-text search on patient names
CREATE INDEX idx_patients_name_fts 
  ON patients USING gin(to_tsvector('english', name));
```

### Versioning and optimistic locking

Mutable records (prescriptions, billing) use optimistic locking via the `version` column:

```sql
UPDATE prescriptions 
SET diagnosis = $1, version = version + 1, updated_at = now()
WHERE id = $2 AND version = $3  -- $3 = client's expected version
```

If `rowcount = 0`, the client sends a stale version → 409 Conflict response → client reloads and retries. This prevents concurrent edits from silently overwriting each other.

### Append-only tables

Prescriptions, audit logs, and billing receipts are append-only. Corrections create new records with a `supersedes_id` foreign key pointing to the replaced record. The current valid record is the one with no superseder pointing at it (`WHERE superseded_by IS NULL`). This is medico-legally required and makes the full history trivially reconstructible.

---

## 8. Core Modules

Every module is a bounded domain. It owns its data, its business logic, and its event contracts. Modules communicate with each other only through:
1. Domain events on the event bus (preferred)
2. Internal API calls (when synchronous response is required)
3. Never by directly reading another module's tables

### Appointments module

**Owns:** `appointments`, `appointment_slots`, `queue_entries`, `block_dates`

**Key behaviors:**
- Slot generation from doctor availability + block dates
- Walk-in registration (no slot required)
- Queue management with status transitions: `booked → checked_in → in_consultation → completed | cancelled | no_show`
- Bulk rescheduling: given a date range and a doctor, reschedule all booked appointments to new dates
- Emits: `AppointmentCreated`, `AppointmentCompleted`, `AppointmentCancelled`

### Patients module

**Owns:** `patients`, `patient_contacts`, `family_groups`, `patient_documents`, `vital_readings`

**Key behaviors:**
- Deduplication via phone number + name + DOB matching on registration
- ABHA linking: store `abha_id`, verify via ABDM bridge
- Family group: multiple patients linked under one phone number
- PHR timeline: ordered view of all vitals, visits, documents
- Emits: `PatientCreated`, `PatientMerged`

### EMR module

**Owns:** `prescriptions`, `rx_lines`, `clinical_notes`, `case_summaries`, `assessments`

**Key behaviors:**
- Prescription is append-only. Amendments create a new record with `supersedes_id`.
- AI scribe: async transcript → draft prescription via AI service
- Drug interaction check: sync call to AI service before finalization
- Specialty data stored as JSONB keyed by specialty slug
- Emits: `PrescriptionCreated`, `PrescriptionAmended`

### Billing module

**Owns:** `receipts`, `receipt_lines`, `estimates`, `payment_transactions`, `dues`

**Key behaviors:**
- Receipts are append-only. Cancellation creates a credit note, not a deletion.
- GST computation: CGST + SGST for intra-state, IGST for inter-state
- Estimate lifecycle: Draft → Sent → Accepted → Redeemed | Cancelled
- Patient dues: running balance per patient, auto-reminder triggers
- Emits: `ReceiptCreated`, `PaymentReceived`, `DueCreated`

### Inventory module

**Owns:** `items`, `batches`, `stock_movements`, `purchase_orders`, `suppliers`

**Key behaviors:**
- Batch-level tracking: each batch has expiry date, MRP, purchase price
- FIFO dispense: oldest batch consumed first automatically
- Low stock alerts: configurable reorder point per item
- Pharmacy dispense: linked to prescription → auto-deducts stock
- Emits: `StockLow`, `BatchExpiring`, `ItemDispensed`

### Lab module

**Owns:** `lab_orders`, `lab_tests`, `lab_results`, `lab_reports`

**Key behaviors:**
- Order created from prescription or standalone
- Test catalog: built-in + clinic-customizable
- Result entry: manual or HL7 feed from analyzer
- DICOM support for radiology: file stored in S3, viewer URL generated
- Partner lab: webhook receives result, auto-links to order
- Emits: `LabOrderCreated`, `LabResultReceived`

### Notifications module

**Owns:** `notification_log`, `notification_preferences`, `message_templates`

**Key behaviors:**
- Template engine: Handlebars-style variable substitution with language support
- Channel priority: WhatsApp → SMS → push → email (configurable per clinic)
- Delivery tracking: sent, delivered, read (where channel supports it)
- Rate limiting per patient (max 3 messages/day)
- All routine notifications (appointment reminders, Rx delivery, follow-up) are free. Broadcast is metered.

### Analytics module

**Owns:** Read-only materialized views on a read replica + ClickHouse for time-series

**Key metrics:** Daily OPD count, revenue by service, doctor performance, follow-up conversion, inventory turnover, outstanding dues

**Architecture:** Analytics queries never touch the primary DB. They read from a streaming replica or a ClickHouse table populated by Kafka events. This keeps analytics from impacting OLTP performance.

### Payments module

**Owns:** `payment_intents`, `payment_links`, `lending_applications`

Integrations: Razorpay (primary), DoccoPay (embedded BNPL), PhonePe, UPI deep-links

---

## 9. Service Architecture

### Phase 1: Modular Monolith

Do not start with microservices. Start with a **modular monolith** — a single deployable unit organized into strict module boundaries. This gives us:
- Zero network latency between modules
- Single deployment, single database connection pool
- Easy debugging and local development
- Enforced module boundaries that make the future microservices extraction trivial

The monolith is structured so that each module is a self-contained package with its own models, services, controllers, and event handlers. Cross-module communication uses an internal event bus (in-process in the monolith, Kafka in the distributed future).

### Service boundaries (future microservices extraction order)

```
Extraction priority: highest coupling risk first

1. Auth service          — always stateless, easy to extract, high security value
2. Notification service  — high traffic, spiky, benefits from independent scaling  
3. AI service            — Python runtime, GPU requirements, different scaling profile
4. Analytics service     — read-heavy, ClickHouse, separate from OLTP
5. File service          — S3 abstraction, CDN integration, independent
6. Search service        — Elasticsearch, independent scaling
7. Billing service       — financial isolation, compliance boundary
8. Core EMR service      — last to extract, highest coupling
```

### Service contracts

Each service owns its API contract. Services communicate via:
- HTTP/JSON for synchronous request-response (internal service calls)
- gRPC for high-throughput internal calls (AI inference, search)
- Kafka events for async communication (everything else)

No service reads another service's database. If Service A needs data owned by Service B, it calls Service B's API or consumes its events. This is enforced by database-level access controls in the distributed future — Service A's DB user has no privileges on Service B's tables.

---

## 10. API Design

### REST conventions

```
Base URL: https://api.docco.in/v1

Resource naming: plural nouns
  GET    /v1/patients              -- list
  POST   /v1/patients              -- create
  GET    /v1/patients/{id}         -- read
  PATCH  /v1/patients/{id}         -- partial update
  DELETE /v1/patients/{id}         -- soft delete

Nested resources (when relationship is always accessed via parent):
  GET    /v1/appointments/{id}/prescriptions
  POST   /v1/patients/{id}/vitals

Tenant context: from JWT active_tenant, not from URL path
  No: /v1/tenants/{tenant_id}/patients
  Yes: /v1/patients (tenant resolved from token)
```

### Request/response envelope

```json
// Success
{
  "data": { ... },
  "meta": {
    "request_id": "uuid",
    "timestamp": "ISO8601"
  }
}

// List response
{
  "data": [ ... ],
  "pagination": {
    "cursor": "base64_encoded_cursor",
    "has_more": true,
    "total": 1247
  },
  "meta": { "request_id": "uuid" }
}

// Error
{
  "error": {
    "code": "PATIENT_NOT_FOUND",
    "message": "Patient with id abc-123 not found",
    "field": null,
    "docs_url": "https://docs.docco.in/errors/PATIENT_NOT_FOUND"
  },
  "meta": { "request_id": "uuid" }
}
```

### Pagination

Use **cursor-based pagination**, not offset-based. Offset pagination breaks when records are inserted during iteration (page 2 may skip or repeat records). Cursor encodes the last-seen `id` + `created_at` and is base64-encoded opaque to clients.

```
GET /v1/patients?limit=50&cursor=eyJpZCI6Ii4uLiJ9
```

### Filtering and sorting

```
GET /v1/appointments?
  status=booked,checked_in    -- comma-separated enum values
  &doctor_id=uuid             -- exact match
  &date_from=2026-06-01       -- range start (ISO8601 date)
  &date_to=2026-06-30         -- range end
  &sort=scheduled_at:asc      -- field:direction
  &search=sharma              -- full-text search
```

### Versioning

URL-based versioning: `/v1/`, `/v2/`. A new version is created only when a breaking change cannot be avoided. Non-breaking additions (new optional fields, new endpoints) are made within the current version. Old versions are supported for minimum 18 months after a new version is released.

### Idempotency

Write operations (POST, PATCH) accept an `Idempotency-Key` header (UUID generated by client). The server stores the key + response in Redis for 24 hours. Duplicate requests within that window return the cached response. This prevents double-booking, double-charging, and duplicate patient creation in poor network conditions.

```
POST /v1/appointments
Idempotency-Key: 7f3a9b2c-4e1d-4f8a-9c0e-1234567890ab
```

### Rate limiting

Per API key (or per user for consumer-facing APIs):
- Default: 1,000 requests/minute
- Burst: 5,000 requests/30 seconds
- WhatsApp send: 100 messages/minute per clinic
- AI inference: 60 requests/minute per clinic

Headers returned: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`

On limit exceeded: `429 Too Many Requests` with `Retry-After` header.

### Future GraphQL

GraphQL will be introduced in Phase 3 as a **supplementary** API for complex data fetching (patient timeline, analytics dashboards). It will not replace REST. The REST API remains the primary integration surface. GraphQL is served at `/graphql` from an Apollo Server that calls internal REST services — it does not access the database directly.

---

## 11. Event Architecture

### Why events?

Events decouple modules. When an appointment is completed, the following things need to happen:
- Send Rx to patient on WhatsApp
- Trigger Google Review prompt (2 hours later)
- Update analytics
- Sync to ABDM
- Run Google Reviews check

If the Appointment module called all of these directly, it would own code from 6 different domains. With events, the Appointment module emits `AppointmentCompleted` and knows nothing about what happens next. Each downstream module subscribes to the events it cares about.

### Event schema

```typescript
interface DomainEvent {
  id: string;           // UUID v7
  type: string;         // e.g. "appointment.completed"
  version: number;      // event schema version
  tenant_id: string;
  actor_id: string;     // user who caused the event
  occurred_at: string;  // ISO8601
  data: Record<string, unknown>;
  metadata: {
    source_service: string;
    correlation_id: string;  // trace ID
    causation_id: string;    // parent event ID
  };
}
```

### Core events catalog

| Event | Producer | Consumers |
|---|---|---|
| `patient.created` | Patient | Notifications (welcome), Analytics |
| `appointment.created` | Appointments | Notifications (confirmation + maps link), Analytics |
| `appointment.completed` | Appointments | Notifications (Rx, review prompt), Analytics, ABDM |
| `appointment.cancelled` | Appointments | Notifications (cancellation), Analytics |
| `prescription.finalized` | EMR | Notifications (Rx PDF), Lab (if orders), ABDM, Analytics |
| `lab_result.received` | Lab | EMR (link to note), Notifications (patient alert) |
| `receipt.created` | Billing | Notifications (receipt), Analytics |
| `payment.received` | Payments | Billing (mark paid), Analytics, Notifications |
| `member.invited` | Members | Notifications (invite email/WA) |
| `member.joined` | Members | Analytics, Notifications (welcome) |
| `stock.low` | Inventory | Notifications (staff alert) |
| `batch.expiring` | Inventory | Notifications (staff alert) |

### Event bus

- **Phase 1 (Monolith):** In-process event bus using Node.js EventEmitter. Events are synchronous within the same process. Async handlers are wrapped in `setImmediate`.
- **Phase 2 (Distributed):** Apache Kafka on AWS MSK. Topics partitioned by `tenant_id` for ordering guarantees within a tenant. At-least-once delivery with idempotent consumers.
- **Dead letter queue:** Failed events after 3 retries go to `{topic}.dlq`. An alerting job monitors DLQ depth.

### Webhooks

External systems (partner labs, payment gateways, hospital HIS) can subscribe to Docco webhooks:

```
POST https://customer-endpoint.com/webhook
Headers:
  X-Docco-Signature: HMAC-SHA256 of payload with clinic's webhook secret
  X-Docco-Event: appointment.completed
  X-Docco-Delivery: uuid

Body: { event payload }
```

Delivery: up to 3 retries with exponential backoff (1min, 5min, 30min). Failure after 3 retries → alert to clinic admin.

---

## 12. File Storage

### Storage abstraction

Never reference S3 directly in application code. A `FileService` interface abstracts the storage backend:

```typescript
interface FileService {
  upload(file: Buffer, options: UploadOptions): Promise<FileRecord>
  getSignedUrl(fileId: string, expiresIn: number): Promise<string>
  delete(fileId: string): Promise<void>
}
```

This allows swapping AWS S3 for GCS or Azure Blob with zero application code changes.

### Storage organization

```
s3://docco-files-prod/
  tenants/{tenant_id}/
    patients/{patient_id}/
      documents/
      reports/
      images/
    prescriptions/{prescription_id}/
      pdf/
    invoices/{receipt_id}/
      pdf/
    branding/
      logo
      letterhead
  shared/
    drug-images/
    icd-reference/
```

### File record in database

```sql
files (in tenant schema)
  id              UUID PK
  entity_type     TEXT    -- 'patient_document' | 'prescription_pdf' | 'lab_report' | ...
  entity_id       UUID    -- FK to the owning record
  filename        TEXT    -- original filename
  mime_type       TEXT
  size_bytes      BIGINT
  s3_key          TEXT    -- path in S3 (never expose to client)
  cdn_path        TEXT    -- Cloudflare CDN path (if publicly cacheable)
  is_public       BOOLEAN -- false = always signed URL
  uploaded_by     UUID
  created_at      TIMESTAMPTZ
```

### Signed URLs

Patient documents and clinical files are never served via public URLs. Access is via time-limited signed URLs generated by the File service:

```
GET /v1/files/{file_id}/url?expires=3600
→ { "url": "https://cdn.docco.in/files/...?X-Amz-Signature=..." }
```

Signed URLs expire in 1 hour by default. The frontend requests a fresh URL when needed. The S3 bucket policy denies all public GetObject access.

### CDN

Cloudflare CDN is placed in front of S3. Cache behavior:
- Prescription PDFs: no cache (always fresh signed URL)
- Drug images, ICD reference data: long cache (1 year, versioned by filename hash)
- Clinic branding assets: 24-hour cache with stale-while-revalidate

---

## 13. Security

### Tenant isolation (primary control)

Schema-per-tenant enforced at the database connection level via `search_path`. Even if application code had a bug that omitted a `tenant_id` filter, the schema boundary prevents cross-tenant reads. This is a defense-in-depth measure — the second line of defense after application-level tenant context injection.

### Encryption

| Data | Encryption |
|---|---|
| Data at rest | AWS RDS AES-256 encryption enabled at volume level |
| Data in transit | TLS 1.3 minimum everywhere (enforced by Cloudflare) |
| Sensitive fields (Aadhaar, ABHA ID) | AES-256-GCM at application layer with AWS KMS-managed keys |
| Passwords | Argon2id with memory=64MB, iterations=3, parallelism=4 |
| Refresh tokens | SHA-256 hash stored; plaintext never persisted |
| Webhook secrets | Stored in AWS Secrets Manager; never in environment variables or code |

### Audit logs

Every write operation to clinical, billing, and member data produces an immutable audit log entry:

```sql
audit_logs (append-only, never updated or deleted)
  id             UUID PK
  tenant_id      TEXT
  entity_type    TEXT        -- 'prescription' | 'receipt' | 'member' | ...
  entity_id      UUID
  action         TEXT        -- 'create' | 'update' | 'delete' | 'view' (for sensitive)
  actor_id       UUID        -- user who performed action
  actor_role     TEXT        -- role at time of action (denormalized)
  actor_ip       INET
  actor_ua       TEXT        -- user agent
  before_state   JSONB       -- serialized previous state
  after_state    JSONB       -- serialized new state
  diff           JSONB       -- computed diff (field-level changes)
  occurred_at    TIMESTAMPTZ
```

The audit log table has a dedicated PostgreSQL role with INSERT only — no UPDATE, no DELETE. This is enforced at the database level, not the application level.

### SQL injection prevention

- All queries use parameterized statements via the ORM (Prisma). Raw SQL is never constructed from user input.
- Prisma's query engine generates parameterized queries by default. Raw queries are disallowed except in a single `db/raw.ts` module subject to code review.
- Input validation: Zod schemas on every API handler. Requests that fail validation are rejected with 400 before reaching the ORM.

### XSS prevention

- React's JSX auto-escapes all string interpolations. `dangerouslySetInnerHTML` is banned via ESLint rule.
- Content Security Policy header: `default-src 'self'; script-src 'self'; object-src 'none'`
- All user-generated content rendered through a sanitizer (DOMPurify) before display.

### CSRF prevention

- API is stateless JWT-based. No session cookies used for API requests.
- The refresh token cookie is `SameSite=Strict`, preventing cross-origin inclusion.
- For any state-changing requests that use cookies: double-submit cookie pattern + `Origin` header validation.

### HIPAA/DPDP readiness

| Requirement | Implementation |
|---|---|
| Access controls | RBAC with audit trail on every access |
| Audit controls | Immutable audit log with actor, action, before/after state |
| Data integrity | Optimistic locking, append-only prescriptions and receipts |
| Transmission security | TLS 1.3 everywhere, no plaintext channels |
| Data residency | All data in AWS ap-south-1 (Mumbai) — no data leaves India |
| Right to erasure | Soft-delete + hard purge job on verified request, with audit trail |
| Consent | ABDM consent management integration; local consent records per patient |

---

## 14. Scaling Strategy

### 100 clinics (MVP, months 1-6)

Architecture: Single modular monolith. Single PostgreSQL instance (RDS db.t3.medium). Redis for sessions and caching. One Cloudflare worker for edge routing.

- No need for Kafka — in-process events
- No need for separate services — one Node.js process
- No need for read replicas — primary handles all reads
- Focus: correctness, security, UX quality

### 1,000 clinics (months 6-18)

Changes:
- RDS upgrade to db.r6g.large with 1 read replica
- Add Redis cluster (ElastiCache)
- Extract Notification service (high spike traffic, WhatsApp API rate limits)
- Add background job queue (BullMQ on Redis)
- Add CDN caching for static assets and drug database
- Horizontal scaling: 3 app instances behind ALB

### 10,000 clinics (year 2)

Changes:
- Introduce Kafka (MSK) to replace in-process event bus
- Extract AI service (Python/FastAPI on GPU instances, separate scaling)
- Extract Analytics service (ClickHouse for OLAP, never touches primary DB)
- Add PgBouncer connection pooling (at 10K tenants, connection count becomes an issue)
- Read replicas per region for sub-200ms latency
- Add Elasticsearch cluster for patient search and drug search

### 100,000 clinics (year 3)

Changes:
- PostgreSQL horizontal sharding by tenant_id hash (Citus extension or manual shard routing)
- Shard assignment stored in a global routing table (Redis-cached)
- Each shard: 10,000-tenant capacity on db.r6g.xlarge
- Multi-AZ deployment in Mumbai (primary) + Hyderabad (DR)
- Global CDN with edge caching for prescription PDFs (clinic-specific signed URL distribution)
- Background job workers scale independently of API tier
- Feature flags system for gradual rollouts

### Database partitioning

High-volume tables partitioned by time:
```sql
-- appointments partitioned by month
CREATE TABLE appointments PARTITION BY RANGE (scheduled_at);
CREATE TABLE appointments_2026_06 PARTITION OF appointments
  FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');

-- audit_logs partitioned by month (retention: 7 years)
-- vital_readings partitioned by month (time-series pattern)
```

### Caching strategy

| Cache layer | Technology | What is cached |
|---|---|---|
| Session cache | Redis | JWT sessions, active tenant context |
| Permission cache | Redis (per user per tenant, 5 min TTL) | Flattened permission set |
| Drug database | Redis (per clinic, 24h TTL) | Clinic-specific drug library |
| Template cache | Redis (per clinic, 1h TTL) | Rx and message templates |
| Queue state | Redis | Today's appointment queue (real-time) |
| Reference data | Cloudflare KV | ICD codes, specialty configs (globally cached) |
| Signed URLs | Client memory | File access URLs (1h TTL) |

Cache invalidation rules:
- Permission cache: invalidated immediately on role/permission change
- Drug library: invalidated on any inventory write
- Queue state: invalidated on any appointment status change

---

## 15. Folder Structure — Monorepo

```
docco/
├── apps/
│   ├── web/                    React 19 + Vite (doctor/staff EMR)
│   ├── mobile/                 React Native (Expo) — iOS + Android
│   ├── patient-web/            Next.js (patient PHR portal)
│   └── admin/                  Internal Docco ops dashboard
│
├── packages/
│   ├── api-client/             Generated TypeScript SDK from OpenAPI spec
│   ├── ui/                     Shared component library (design system)
│   ├── shared-types/           TypeScript interfaces shared across apps
│   ├── validators/             Zod schemas shared between server and client
│   └── config/                 ESLint, TypeScript, Prettier base configs
│
├── services/
│   ├── api/                    Main backend (modular monolith)
│   │   ├── src/
│   │   │   ├── modules/
│   │   │   │   ├── auth/
│   │   │   │   │   ├── auth.controller.ts
│   │   │   │   │   ├── auth.service.ts
│   │   │   │   │   ├── auth.repository.ts
│   │   │   │   │   └── auth.events.ts
│   │   │   │   ├── tenants/
│   │   │   │   ├── members/
│   │   │   │   ├── patients/
│   │   │   │   ├── appointments/
│   │   │   │   ├── emr/
│   │   │   │   ├── billing/
│   │   │   │   ├── inventory/
│   │   │   │   ├── lab/
│   │   │   │   └── notifications/
│   │   │   ├── infrastructure/
│   │   │   │   ├── database/   -- Prisma client, tenant connection pool
│   │   │   │   ├── cache/      -- Redis abstraction
│   │   │   │   ├── events/     -- Event bus (in-process → Kafka adapter)
│   │   │   │   ├── files/      -- S3 abstraction
│   │   │   │   └── queue/      -- BullMQ job queues
│   │   │   ├── shared/
│   │   │   │   ├── middleware/ -- auth, tenant, rbac, rate-limit
│   │   │   │   ├── guards/
│   │   │   │   └── decorators/
│   │   │   └── main.ts
│   ├── ai-service/             Python FastAPI — scribe, drug checks, NLP
│   ├── notification-worker/    BullMQ worker — WhatsApp, SMS, push
│   └── sync-worker/            Offline sync replay processor
│
├── infra/
│   ├── terraform/              AWS infrastructure as code
│   ├── k8s/                    Kubernetes manifests
│   └── docker/                 Dockerfiles and compose for local dev
│
├── scripts/
│   ├── migrate-tenant.ts       Per-tenant migration runner
│   ├── seed.ts                 Development seed data
│   └── gen-api-client.ts       OpenAPI → TypeScript SDK generator
│
└── docs/
    ├── architecture/           This document and diagrams
    ├── api/                    OpenAPI spec
    └── runbooks/               Operational runbooks
```

### Why this structure?

- `apps/` contains deployable frontends — each has its own build, its own routing, its own bundle
- `packages/` contains shared code with no side effects — imported by apps and services
- `services/` contains deployable backends — each is independently deployable in the microservices future
- `infra/` is infrastructure code, versioned alongside application code
- Module boundaries within `services/api/src/modules/` are enforced by an ESLint rule that forbids cross-module imports (only the module's own `index.ts` is the public interface)

---

## 16. Development Roadmap

### Phase 1 — Platform foundation (Months 1-4)

Goal: A working offline-first EMR with billing that a solo doctor can use on day one.

- Week 1-2: Monorepo setup, CI/CD pipeline, database provisioning automation
- Week 3-4: Auth service (email, Google, OTP), JWT, refresh tokens, MFA
- Week 5-6: Tenant provisioning, schema-per-tenant, org settings, subdomain routing
- Week 7-8: Membership model, RBAC, invitation flow, role management
- Week 9-10: Patient module (registration, ABHA stub, family groups, vitals)
- Week 11-12: Appointments module (booking, queue, status transitions, bulk reschedule)
- Week 13-14: EMR module (prescription pad, drug library, templates, drug interaction v1)
- Week 15-16: Offline-first (service worker, IndexedDB, sync queue, CRDT merge)

**Exit criteria:** A pediatrician can register patients, book appointments, write offline prescriptions, and have them sync when online. Zero reliance on connectivity for core EMR.

### Phase 2 — Revenue and operations (Months 5-8)

- Billing module (GST, receipts, estimates, dues tracking, audit trail)
- Inventory / pharmacy module (batches, expiry, FIFO, low-stock alerts)
- Lab module (orders, results, partner lab webhooks, DICOM)
- Notification module (WhatsApp Business API, all routine notifications free)
- ABDM / ABHA full integration (FHIR, HL7, consent management)
- Analytics (ClickHouse, revenue charts, footfall, follow-up conversion)
- DoccoPay (embedded patient lending via Razorpay partner)

**Exit criteria:** A 10-doctor clinic can run entirely on Docco: appointments, billing, pharmacy, lab, and analytics. Revenue is trackable. No Excel sheets needed.

### Phase 3 — Intelligence and scale (Months 9-18)

- AI Scribe (Whisper STT → Claude claude-sonnet-4-6 → SOAP notes → Rx draft, built into EMR pad)
- Gatekeeper bot (WhatsApp AI triage, intent classification, payment-before-consult flow)
- Google Reviews funnel (post-visit WA → positive → review link, automated)
- IPD module (admission, nursing notes, discharge summary)
- Multi-location (polyclinic admin, cross-branch patient access)
- Kafka migration (replace in-process events)
- Extract AI service and Notification service as independent deployments
- OPA for ABAC policy evaluation
- SAML 2.0 SSO for enterprise hospital chains
- White-label offering (custom domain + full branding)
- "Dost Doctor" referral program (built into product)
- Marketplace (third-party integrations: insurance, diagnostics, pharmacy chains)

---

## 17. Technology Recommendations

### Backend

| Component | Recommendation | Rationale |
|---|---|---|
| Runtime | Node.js 22 LTS | Async I/O ideal for API servers; large ecosystem; TypeScript native |
| Framework | Fastify | 2-3x faster than Express; schema validation built-in; TypeScript first |
| Language | TypeScript 5 (strict mode) | Type safety across monorepo; shared types between client and server |
| ORM | Prisma | Schema-per-tenant support; migrations; type-safe queries; good DX |
| Validation | Zod | Runtime + compile-time validation; shared between client and server |
| AI service | Python 3.12 + FastAPI | Best ecosystem for ML/NLP; async; auto-generated OpenAPI docs |
| ABDM bridge | Java 21 + Spring Boot | NHA provides Java SDKs; existing ecosystem; required for FHIR/HL7 |

### Frontend

| Component | Recommendation | Rationale |
|---|---|---|
| Web framework | React 19 | RSC, concurrent rendering; largest ecosystem |
| Build tool | Vite | Near-instant HMR; fast production builds |
| Mobile | React Native (Expo) | Code sharing with web; OTA updates via Expo EAS |
| Styling | Tailwind CSS + custom design tokens | Utility-first with Docco brand system |
| State | Zustand (global) + React Query (server state) | Lightweight; offline-aware with React Query |
| Offline storage | Dexie.js (IndexedDB wrapper) | TypeScript-first; querying capabilities; versioned schema migrations |
| Service worker | Workbox | Cache strategies; background sync; offline detection |

### Data

| Component | Recommendation | Rationale |
|---|---|---|
| Primary DB | PostgreSQL 16 on AWS RDS | Schema-per-tenant; JSONB; full-text search; PostGIS future |
| Cache | Redis 7 on AWS ElastiCache | Sessions; permission cache; queue state; rate limiting |
| Event streaming | Apache Kafka on AWS MSK | At-least-once delivery; ordered per tenant; replay capability |
| OLAP | ClickHouse (self-hosted on EC2) | 100x faster than Postgres for analytics; columnar; SQL |
| Search | Elasticsearch 8 on AWS | Drug search; patient name search; ICD code search |
| Time-series | TimescaleDB (Postgres extension) | Vitals trending; no separate DB needed in Phase 1 |
| Object storage | AWS S3 | Prescriptions, reports, DICOM, documents |
| File metadata | PostgreSQL (files table) | Structured metadata; access control; signed URL generation |

### Infrastructure and operations

| Component | Recommendation | Rationale |
|---|---|---|
| Cloud | AWS (ap-south-1 primary, ap-south-2 DR) | India data residency; strong HIPAA tooling |
| Container orchestration | Kubernetes (AWS EKS) | Horizontal scaling; rolling deploys; resource isolation |
| CDN | Cloudflare | DDoS protection; edge caching; Workers for subdomain routing |
| CI/CD | GitHub Actions + ArgoCD | GitOps for K8s; PR-based deploy previews |
| IaC | Terraform | Reproducible infrastructure; state management |
| Secrets | AWS Secrets Manager | Rotation; audit; no secrets in environment variables |
| APM | Datadog | Distributed tracing; custom metrics; alerting |
| Error tracking | Sentry | Real-time error aggregation; release tracking |
| Logging | Structured JSON logs → AWS CloudWatch → Datadog | Searchable; correlated via trace_id |
| Monitoring | Datadog dashboards + PagerDuty for on-call | SLO tracking; incident management |

### Trade-offs acknowledged

**Prisma vs Drizzle:** Prisma has better multi-tenant and migration tooling but is heavier. Drizzle is faster and lighter but has less ecosystem. Choose Prisma for Phase 1; re-evaluate at scale if query overhead becomes measurable.

**Fastify vs NestJS:** NestJS provides more structure (decorators, DI container) but is slower and more opinionated. Fastify with a lightweight DI approach gives better performance and more flexibility. For a team of senior engineers, Fastify's structure is sufficient.

**Monolith vs microservices from day one:** Microservices from day one means N times the operational complexity with zero traffic to justify it. The modular monolith gives clean module boundaries that make extraction trivial when the time comes. This is not a compromise — it is the correct decision for a 0-to-1 product.

---

## 18. Architecture Diagrams

Diagrams are maintained as Mermaid sources in `docs/architecture/diagrams/`. They are rendered in the architecture portal at `internal.docco.in/arch`.

### Platform hierarchy

```mermaid
graph TD
  P[Docco Platform] --> U[Global Users]
  P --> O[Organizations / Tenants]
  O --> B[Branches]
  O --> M[Members]
  B --> D[Departments]
  M --> R[Roles]
  R --> PM[Permissions]
  O --> RES[Resources]
  RES --> PAT[Patients]
  RES --> APT[Appointments]
  RES --> EMR[Prescriptions]
  RES --> BIL[Billing]
```

### Authentication flow

```mermaid
sequenceDiagram
  participant C as Client
  participant GW as API Gateway
  participant AS as Auth Service
  participant DB as PostgreSQL
  participant RD as Redis

  C->>GW: POST /auth/login {email, password}
  GW->>AS: Forward request
  AS->>DB: SELECT user WHERE email = ?
  DB-->>AS: User record
  AS->>AS: Verify Argon2id hash
  AS->>DB: INSERT refresh_token (hashed)
  AS->>RD: SET session:{jti} = {user_id, tenant_id}
  AS-->>C: { access_token (JWT 15min), refresh_token (cookie) }

  Note over C,GW: Subsequent requests
  C->>GW: GET /v1/patients (Bearer token)
  GW->>RD: GET session:{jti} -- validate not revoked
  RD-->>GW: Session valid
  GW->>GW: Verify JWT signature + expiry
  GW->>GW: Inject tenant context (search_path)
  GW->>AS: Forward to service
```

### Tenant request flow

```mermaid
sequenceDiagram
  participant C as Client
  participant CF as Cloudflare
  participant GW as Kong Gateway
  participant TR as Tenant Resolver
  participant SVC as Service
  participant PG as PostgreSQL

  C->>CF: GET cityortho.docco.in/v1/patients
  CF->>GW: Route to API (Host: cityortho.docco.in)
  GW->>TR: Extract tenant from subdomain
  TR->>TR: slug=cityortho → org_id=uuid
  TR->>GW: Inject X-Tenant-ID header
  GW->>GW: Validate JWT, check permissions
  GW->>SVC: Forward with tenant context
  SVC->>PG: SET search_path = tenant_uuid, public
  PG-->>SVC: Query results (scoped to tenant)
  SVC-->>C: { data: [...] }
```

### RBAC permission flow

```mermaid
flowchart TD
  REQ[Incoming request] --> OWNER{Is Owner?}
  OWNER -->|Yes| GRANT[Grant all]
  OWNER -->|No| DENY_CHECK{Explicit deny override?}
  DENY_CHECK -->|Yes| DENY[Deny]
  DENY_CHECK -->|No| ALLOW_CHECK{Explicit allow override?}
  ALLOW_CHECK -->|Yes| GRANT
  ALLOW_CHECK -->|No| ROLE_CHECK{Role has permission?}
  ROLE_CHECK -->|Yes| SCOPE{Within branch/dept scope?}
  ROLE_CHECK -->|No| DENY
  SCOPE -->|Yes| GRANT
  SCOPE -->|No| DENY
```

### Event flow

```mermaid
graph LR
  APT[Appointments module] -->|AppointmentCompleted| EB[Event bus / Kafka]
  EB --> NOTIF[Notification service]
  EB --> ANALYTICS[Analytics service]
  EB --> ABDM[ABDM bridge]
  EB --> GROWTH[Growth service]
  NOTIF -->|WhatsApp| WA[Meta Business API]
  NOTIF -->|SMS| SMS[Kaleyra / AWS SNS]
  GROWTH -->|Delayed 2h| REVIEW[Review prompt]
```

### Module dependency map

```mermaid
graph TD
  AUTH[Auth] --> TENANT[Tenants]
  TENANT --> MEMBERS[Members]
  MEMBERS --> RBAC[RBAC]
  RBAC --> PATIENTS[Patients]
  PATIENTS --> APPOINTMENTS[Appointments]
  APPOINTMENTS --> EMR[EMR / Prescriptions]
  EMR --> LAB[Lab]
  APPOINTMENTS --> BILLING[Billing]
  BILLING --> PAYMENTS[Payments]
  EMR --> NOTIFICATIONS[Notifications]
  BILLING --> NOTIFICATIONS
  LAB --> NOTIFICATIONS
  ALL --> AUDIT[Audit log]
  ALL --> FILES[File service]
  ALL --> ANALYTICS[Analytics]
```

---

## 19. Design Principles

### Single Responsibility + module cohesion

Every module owns exactly one domain. The Appointments module knows about scheduling. It does not know how to send WhatsApp messages. It does not know how to compute GST. Cross-domain concerns are handled by events and infrastructure services (Notifications, Audit, Files). This principle is enforced structurally: cross-module imports between domain modules are banned by ESLint.

### Domain-Driven Design

The codebase is organized around the business domain, not technical layers. We do not have a `controllers/` folder containing all controllers. We have a `modules/appointments/` folder containing everything related to appointments: controller, service, repository, events, validators. This makes the codebase readable to a domain expert, not just a framework expert.

### Hexagonal architecture (Ports and Adapters)

Each module's business logic is isolated from infrastructure concerns via interfaces:

```
Domain logic (pure TypeScript, no framework)
  ↕ (Port interface)
Infrastructure adapters (Prisma, Redis, S3, Kafka, WhatsApp API)
```

This means business logic can be tested without a database, cache, or external API. Tests run in milliseconds, not seconds. Infrastructure can be swapped without touching business logic.

### API-first

The OpenAPI spec is the source of truth for the API contract, not the implementation. The spec is written first, reviewed, then implemented. The TypeScript client SDK is generated from the spec. This prevents the API from drifting away from documentation and ensures client and server share the same types.

### Event-driven, not request-driven

Inter-module communication defaults to events. Synchronous HTTP calls between modules are used only when the caller needs an immediate response. Everything else is async. This prevents cascading failures (if Notifications is down, Appointments still works) and allows independent scaling.

### Modular monolith first, microservices later

The monolith is not a stepping stone — it is the right architecture for Phase 1 through Year 1. The discipline is maintaining hard module boundaries so that extraction is possible when justified. The rule: a module becomes a service when it has a distinct scaling requirement, a distinct deployment cadence, or a distinct runtime requirement (e.g. Python for AI). Not before.

### Developer experience

A new engineer should be able to clone the repo and have a fully working local environment in under 10 minutes. This means:
- `docker compose up` starts all dependencies (Postgres, Redis, Kafka in Phase 2)
- Seed data is realistic (fake clinic, fake patients, full RBAC setup)
- Type errors are caught at compile time, not runtime
- Every PR has a deploy preview (Vercel for frontends, AWS ECS for API)
- Test coverage gates on CI: unit tests for business logic, integration tests for API endpoints

### Never sacrifice correctness for speed

In a healthcare platform, a wrong drug interaction result or a missing prescription is not a UX bug — it is a patient safety incident. Clinical data paths have zero tolerance for:
- Silent data loss
- Optimistic UI that never confirms
- Background sync that can silently fail
- Eventual consistency in the prescription finalization path

These paths are synchronous, confirmed, and audited. Speed is a goal; correctness is a constraint.

---

## 20. Final Blueprint

### The complete picture

Docco is a **platform-first, tenant-isolated, event-driven, offline-capable SaaS** built on a foundation of strong identity, flexible RBAC, and strict data ownership.

Every architectural decision reinforces four outcomes:

**1. Trust:** Clinic A's data is physically unreachable by Clinic B. Every action is audited. Prescriptions are append-only. Receipts cannot be deleted. The platform is trusted because the architecture makes betrayal of that trust structurally impossible, not just policy-forbidden.

**2. Scale:** The platform is designed for 100,000 clinics from day one in its data model, its event architecture, and its module boundaries. The implementation starts simple (monolith, single DB) and scales along a clear, pre-designed path. No rewrite is needed — only extraction and horizontal scaling.

**3. Speed:** Doctors see their EMR in under 200ms. The offline-first architecture means a poor network is not an obstacle. Prescriptions are saved locally and synced when connectivity returns. The system is faster than writing on paper.

**4. Extensibility:** New modules plug into the platform by subscribing to existing events and registering new ones. Enterprise features (SSO, ABAC, white-label, custom domain) are built into the core model — not retrofitted. The marketplace (Phase 3) allows third-party modules to extend the platform without touching core code.

### How all components interact

```
User authenticates via Auth service
  → JWT issued with user_id + active_tenant
  → All subsequent requests validated at API gateway

API gateway resolves tenant from subdomain/JWT
  → Injects search_path for schema-per-tenant DB isolation
  → Enforces RBAC via permission cache (Redis)
  → Routes to service module

Service module executes business logic
  → Reads/writes to tenant-scoped PostgreSQL schema
  → Emits domain events to event bus
  → Writes to audit log (append-only)

Event bus routes events to subscribers
  → Notifications service → WhatsApp, SMS, push
  → Analytics service → ClickHouse for reporting
  → ABDM bridge → FHIR records
  → Growth service → Review funnels, referral tracking

AI service (async)
  → Called synchronously for drug interaction checks
  → Called async for scribe (streams back to client via WebSocket)
  → Never owns persistent data — returns results to caller

File service
  → All uploads go through abstraction layer → S3
  → All downloads via signed URLs (never public)
  → CDN for non-sensitive cacheable assets

Offline client
  → Service worker caches today's data in IndexedDB
  → Writes buffered in sync queue with vector clock
  → On reconnect: sync queue replayed to server → CRDT merge → delta returned
```

### Why this architecture can evolve to enterprise scale

The path from 100 clinics to 100,000 clinics requires no rewrite of business logic. It requires:
- Extracting services (already designed with clean boundaries)
- Adding Kafka (event bus interface is already abstracted)
- Sharding the database (tenant_id is the natural shard key — already present everywhere)
- Adding a second region (all infrastructure is code, reproducible via Terraform)

The path from SMB clinics to enterprise hospital chains requires:
- SAML SSO (hook already in identity model)
- ABAC policies (OPA hook already in RBAC model)
- Custom domains (already in tenant model)
- Dedicated infrastructure (database-per-tenant is already a supported tier in the architecture)

Every enterprise feature that Salesforce, GitHub, or Stripe charges 10x for is architected into Docco from day one. We do not discover these requirements at enterprise sales time — we build for them from the first commit.

This is a platform. Build it like one.

---

*Architecture Specification v1.0 · Docco Engineering · June 2026*
*This document should be re-reviewed at 1,000 tenants, 10,000 tenants, and before any major module extraction.*
