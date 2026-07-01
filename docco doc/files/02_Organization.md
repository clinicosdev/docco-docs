# Docco — Product Requirements Document
## 02. Organization

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Platform Team
**Requirement ID prefix:** `ORG`

---

### 1. Purpose

The Organization is the root tenant entity in Docco. It is the unit of data ownership, billing, branding, and trust. Every clinical record, every appointment, every invoice belongs to exactly one organization. This module governs the creation, configuration, lifecycle, and eventual archival of organizations.

### 2. Problem

A clinic is not a single doctor — it is a business entity with staff, a brand, a billing relationship, and continuity that outlives any individual employee. Software that models "the clinic" as an attribute of a user account (rather than as its own first-class entity) breaks the moment a second doctor joins, the moment an owner leaves, or the moment two clinics merge. Docco must model the organization as independent from any individual user from the first record created.

### 3. Business value

The organization is the billable unit. Subscription plans, seat limits, and feature entitlements are all attached here. Correct organization lifecycle management (trial, active, suspended, cancelled, archived) directly controls revenue recognition and churn measurement.

### 4. User value

A clinic owner can set up their practice once, invite their team, configure their brand identity, and have confidence that the organization persists correctly even as staff join, leave, or change roles — without needing to understand or touch any underlying technical complexity.

### 5. Goals

- Provide a guided organization creation flow that takes a new user from zero to a configured, usable clinic workspace in under 5 minutes.
- Support one user creating and owning multiple independent organizations (e.g., a doctor who owns two separate clinics).
- Enforce strict lifecycle states with clear, predictable transitions (trial → active → suspended → cancelled → archived).
- Support specialty-based configuration presets at creation time to minimize post-creation setup.

### 6. Non-goals

- This module does not define billing/payment processing logic — see `09_Billing.md` for in-clinic patient billing, and Commercial Strategy (separate document) for Docco's own subscription billing of the organization.
- This module does not define branch-level configuration in detail — see `03_Workspace.md`.
- This module does not define invitation mechanics — see `04_Membership.md`.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Sales | Organization creation is the activation moment for every deal |
| Customer Success | Lifecycle state transitions drive onboarding and retention playbooks |
| Finance | Subscription state is the source of truth for revenue recognition |
| Engineering (Platform team) | Tenant provisioning correctness and isolation guarantees |

### 8. Primary users

The founding user of a clinic (typically the doctor-owner) who creates the organization. Subsequently, any member holding the Owner or Admin role who modifies organization-level settings.

### 9. Secondary users

Docco's internal Platform Admin team, who can view and act on organization lifecycle state (suspend, restore) for billing or compliance reasons — specified in `17_Admin.md`.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `01_Authentication.md` | Organization creation requires an authenticated user |

| Depended on by | Reason |
|---|---|
| `03_Workspace.md` | A workspace/branch always belongs to exactly one organization |
| `04_Membership.md` | Membership is the link between a user and an organization |
| `05_RBAC.md` | Roles and permissions are scoped within an organization |
| All resource modules (Patients, Appointments, EMR, Billing, Inventory, Lab) | Every resource record belongs to exactly one organization |

### 11. Business rules

- **ORG-RULE-01:** Every organization has exactly one Owner at all times. Ownership can be transferred but never removed without a replacement assigned in the same transaction.
- **ORG-RULE-02:** An organization's `slug` (used in its subdomain, e.g., `cityortho.docco.in`) is globally unique across the platform, immutable once set unless changed via a manual support-assisted process to prevent broken external links and bookmarks.
- **ORG-RULE-03:** A new organization is created in `trial` status with a 14-day trial period. No credit card is required to start a trial.
- **ORG-RULE-04:** An organization transitions from `trial` to `active` only upon a successful payment method being added and the first subscription charge succeeding.
- **ORG-RULE-05:** An organization with a failed subscription payment enters `suspended` status after a 7-day grace period with repeated payment retry attempts. Suspended organizations retain read access to data but cannot create new clinical or billing records.
- **ORG-RULE-06:** A `suspended` organization that remains unpaid for 14 additional days transitions to `cancelled`. Login is blocked entirely; data is frozen, not deleted.
- **ORG-RULE-07:** A `cancelled` organization can be restored to `active` within 90 days of cancellation by completing payment. After 90 days, the organization transitions to `archived`.
- **ORG-RULE-08:** An `archived` organization has its live schema decommissioned after data export to cold storage. Restoration after archival requires a manual Platform Admin process and is not guaranteed within any SLA.
- **ORG-RULE-09:** Deleting an organization is never instantaneous or irreversible from the user-facing UI. The only user-facing action is "Cancel Subscription," which triggers the lifecycle above. True deletion only happens via the archival → purge pipeline after the legally required retention period.
- **ORG-RULE-10:** Organization `name` can be changed at any time by Owner or Admin; this does not affect the immutable `slug`.
- **ORG-RULE-11:** A specialty preset selected at creation pre-configures the EMR module's default fields and templates (see `08_EMR.md`) but does not restrict the organization from operating as a multi-specialty practice — it is a starting default, never a constraint.

### 12. User stories

**ORG-001**
As a doctor opening my first clinic on Docco,
I want to create an organization by entering my clinic name and selecting my specialty,
So that I have a working, pre-configured workspace within minutes.

*Acceptance Criteria*
- Given I am an authenticated user with zero organizations, When I complete the creation form (clinic name, specialty, phone), Then an organization is created in `trial` status, I am assigned as Owner, a default branch named "Main" is created, and I am redirected to the dashboard.
- Given I select "Pediatrics" as my specialty, When the organization is created, Then the EMR module is pre-configured with the pediatric template set (per `08_EMR.md`).
- Given the clinic name I enter results in a slug that is already taken, When I submit the form, Then the system auto-suggests an available variant (e.g., `cityortho2`) for my confirmation before creating.

**ORG-002**
As a clinic Owner,
I want to update my clinic's branding (logo, colors, WhatsApp bot name),
So that all patient-facing communication reflects my clinic's identity, not Docco's.

*Acceptance Criteria*
- Given I am the Owner, When I upload a logo image (PNG/JPG, max 5MB), Then it is validated, resized, and stored, and appears on the next-generated prescription PDF within the same session.
- Given I set a custom WhatsApp bot display name, When a patient receives the next automated message, Then the message is signed with the custom bot name, not "Docco."

**ORG-003**
As a clinic Owner whose subscription payment failed,
I want clear, repeated warning before losing access,
So that I am not surprised by a service interruption that affects my patients.

*Acceptance Criteria*
- Given my payment fails, When the failure is detected, Then I receive an immediate notification (email + WhatsApp + in-app banner) explaining the grace period and how to update payment.
- Given I am in the 7-day grace period, When I log in, Then I see a persistent, dismissible-but-recurring banner showing days remaining and a direct link to update payment.
- Given the grace period expires without payment, When my organization transitions to `suspended`, Then all members are notified and the login screen displays a clear, non-alarming explanation with a path to resolve.

**ORG-004**
As a doctor who owns two separate clinics,
I want each to be a fully independent organization,
So that staff, patients, and billing never mix between them.

*Acceptance Criteria*
- Given I am the Owner of Organization A, When I create a second organization (Organization B), Then no data, staff, or settings are shared between them by default.
- Given I am a member of both, When I use the organization switcher, Then I see both listed independently with my role in each (which may differ).

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| Owner attempts to leave the organization without transferring ownership first | Action is blocked with a clear message: "Transfer ownership before leaving." |
| Owner account is deleted at the platform level (rare, support-initiated) | Organization enters a `pending_ownership_transfer` flag state; Platform Admin must assign a new Owner from existing Admins before the organization can resume normal operation. |
| Two organizations attempt to claim the same slug simultaneously (race condition) | Database-level unique constraint on slug is the final arbiter; the losing request receives a `SLUG_TAKEN` error and is prompted to choose another, even if the slug appeared available at form-render time. |
| Organization's trial expires with zero members other than the Owner | Same lifecycle applies — trial expiry does not differ based on team size. |
| Custom domain DNS configuration fails validation | Organization continues operating on its `.docco.in` subdomain; custom domain status shows `verification_failed` in settings with a retry option, never blocks core functionality. |
| Branding logo upload contains inappropriate or malicious content | File is scanned (basic content-type and malware scan) before storage; flagged uploads are rejected with a generic error, not stored even temporarily in long-term storage. |
| Organization name changed to match another organization's existing name | Allowed — name is not unique, only slug is unique. Duplicate display names are a known acceptable state. |
| Suspended organization's Owner attempts to export their data | Read-only export remains available during `suspended` and `cancelled` states (not `archived`) — this is a deliberate business rule to avoid holding customer data hostage during payment disputes. |

### 14. Permissions

| Action | Owner | Admin | Other roles |
|---|---|---|---|
| Create organization | Any authenticated user | — | — |
| Update organization name/branding | Yes | Yes | No |
| Update organization settings (see `16_Settings.md`) | Yes | Yes (scoped, see RBAC) | No |
| View billing/subscription status | Yes | Yes | No |
| Cancel subscription | Yes | No | No |
| Transfer ownership | Yes | No | No |
| Export organization data | Yes | Yes | No |
| Configure custom domain | Yes | Yes | No |
| Archive/restore (platform-level) | Platform Admin only | Platform Admin only | — |

### 15. Validation

| Field | Validation rule |
|---|---|
| Organization name | 2–100 characters, no profanity filter false-positive list issues, allows Unicode for regional language names |
| Slug | 3–40 characters, lowercase alphanumeric + hyphens only, globally unique, cannot start/end with hyphen |
| Phone | Valid E.164 format, India default |
| Logo upload | PNG/JPG/SVG, max 5MB, min 200×200px |
| Custom domain | Valid FQDN format, DNS CNAME verification required before activation |
| Specialty preset | Must match an entry in the platform's specialty reference table (80+ options, see `06_Patients.md` and `08_EMR.md`) |

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Organization created | Email (welcome + onboarding checklist) | Owner |
| Trial ending in 3 days | Email + in-app banner | Owner, Admins |
| Payment failed | Email + WhatsApp + in-app banner | Owner |
| Organization suspended | Email + SMS | Owner, all Admins |
| Organization restored | Email | Owner, all Admins |
| Ownership transferred | Email | Old Owner, new Owner |
| Custom domain verified | Email + in-app | Owner |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `org.created` | specialty_preset, creation_method | Activation funnel |
| `org.trial_started` | — | Trial cohort tracking |
| `org.trial_converted` | days_to_conversion | Conversion rate measurement |
| `org.trial_expired_unconverted` | — | Churn analysis |
| `org.suspended` | reason | Involuntary churn tracking |
| `org.cancelled` | reason (voluntary/involuntary), tenure_days | Churn analysis |
| `org.restored` | days_since_cancellation | Win-back effectiveness |
| `org.branding_updated` | fields_changed | Engagement depth |
| `org.ownership_transferred` | — | Governance tracking |

### 18. Success metrics

| Metric | Target |
|---|---|
| Trial-to-active conversion rate | ≥ 35% |
| Median time from sign-up to organization creation | ≤ 3 minutes |
| Organization creation form completion rate | ≥ 90% |
| Involuntary churn (suspension → cancellation) rate | ≤ 5% of active organizations/quarter |
| Restore rate within 90-day window (of cancelled orgs) | ≥ 10% |

### 19. Failure states

| Failure | System response |
|---|---|
| Tenant schema provisioning fails during creation | Organization creation transaction is fully rolled back; user sees a generic retry-able error; no partial organization record exists. |
| Payment provider (Stripe) webhook delivery delayed | Organization remains in last-known state; a reconciliation job polls Stripe directly every 15 minutes to catch missed webhooks. |
| DNS verification service unavailable for custom domain | Verification status shows `pending` indefinitely with a manual "retry now" button; does not block any other functionality. |

### 20. Future considerations

- Organization merge/split tooling for clinic chain acquisitions and divestitures (Phase 3, enterprise).
- Multi-organization "Group" entity for hospital chains to manage several organizations under one umbrella billing relationship (Phase 3) — architecturally this would be a new entity above Organization, not a redesign of Organization itself.
- Self-service ownership transfer with identity re-verification (currently requires Owner-initiated flow only; no contested-transfer dispute process exists yet).

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| Should a grace-period organization be allowed to invite new members, or only existing members retain access? | Product + Finance | Open — current recommendation: block new invites during grace period |
| What is the legal data retention minimum before purge after archival, given Indian medical record retention requirements (varies 3–21 years by record type)? | Legal/Compliance | Open — pending legal review, default conservative assumption is 21 years for clinical records |

### 22. Out of scope

- Branch-level settings within an organization — see `03_Workspace.md`
- Invitation flow mechanics — see `04_Membership.md`
- Subscription plan tiers and pricing — see Commercial Strategy (separate document)
- Patient data export format specifics — see `06_Patients.md`

---

*Module PRD 02 of 22. Cross-references: `01_Authentication.md`, `03_Workspace.md`, `04_Membership.md`, `16_Settings.md`, `17_Admin.md`.*
