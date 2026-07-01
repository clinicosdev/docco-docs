# ClinicsForce — System Design Document
**Version 1.0 | June 2026**

---

## 1. Architecture overview

ClinicsForce is a multi-tenant SaaS platform deployed on AWS (Mumbai + Hyderabad regions for data residency compliance). It follows a microservices architecture with an event-driven backbone, an offline-first client layer, and a schema-per-tenant PostgreSQL isolation model.

### Guiding principles

- **Offline-first.** The EMR must work completely without internet. Doctors in rural clinics and tier-3 cities cannot be blocked by connectivity loss.
- **Schema-per-tenant.** Each clinic's data lives in its own PostgreSQL schema. Cross-tenant data never touches, enforced at query time by a tenant resolver middleware.
- **Event-driven core.** Every significant action produces a Kafka event. Analytics, audit logs, notifications, and offline sync all consume from the same event bus — no polling, no tight coupling.
- **AI as infrastructure.** The AI engine is not a bolt-on — it is a first-class service that every other service can call. Drug checks, SOAP notes, and scribe output all come from the same AI service layer.
- **Mobile = web.** No feature ships that isn't available on mobile and tablet. The frontend is React (web) + React Native (mobile), sharing 80%+ of business logic via a shared core package.

---

## 2. Technology stack

### Frontend
| Layer | Technology | Reason |
|---|---|---|
| Web app | React 19 + Vite | Fast builds, RSC-ready |
| Mobile / tablet | React Native (Expo) | Code sharing with web |
| Offline storage | IndexedDB (Dexie.js) | Structured, queryable local DB |
| Service worker | Workbox | Intercepts API calls, cache-first |
| State management | Zustand + React Query | Simple, offline-aware |
| UI system | Custom design system (Tailwind base) | Clinic-branded theming |

### Backend services
| Service | Language / Framework | Reason |
|---|---|---|
| API gateway | Kong / AWS API Gateway | Auth, rate limiting, routing |
| All microservices | Node.js + TypeScript (Fastify) | Consistent language, fast I/O |
| AI engine | Python + FastAPI | LLM integrations, NLP models |
| ABDM bridge | Java + Spring Boot | Required by NHA for FHIR compliance |

### Data layer
| Store | Use case |
|---|---|
| PostgreSQL 16 (RDS) | Primary relational store, schema-per-tenant |
| Redis (ElastiCache) | Session cache, rate limit counters, real-time queue state |
| Kafka (MSK) | Event bus for async communication and offline sync |
| Elasticsearch | Drug database search, ICD-10/11 search, patient name search |
| S3 | Document and file storage (prescriptions, reports, DICOM) |
| TimescaleDB | Vitals time-series (BP, glucose, weight trends) |

### Infrastructure
| Component | Technology |
|---|---|
| Orchestration | Kubernetes (EKS) |
| CDN | Cloudflare |
| CI/CD | GitHub Actions → ArgoCD |
| Observability | Datadog (APM + logs + traces) |
| Secrets | AWS Secrets Manager |
| IaC | Terraform |

---

## 3. Multi-tenancy model

### Schema-per-tenant isolation

Every clinic (tenant) gets a dedicated PostgreSQL schema: `clinic_{uuid}`. The `public` schema holds only the shared reference tables (drug database, ICD codes, specialty templates).

```
public schema:
  drugs
  icd_codes
  specialty_templates
  plans

clinic_a9f3 schema (City Ortho Clinic):
  patients
  appointments
  prescriptions
  rx_lines
  billing_receipts
  documents
  ...

clinic_b2e1 schema (Paeds Wellness):
  patients
  appointments
  ...
```

### Tenant resolver middleware

Every HTTP request passes through a tenant resolver before reaching any service:

1. Extract subdomain from `Host` header (`cityortho.clinicsforce.com` → `clinic_a9f3`)
2. Validate JWT — confirm `clinic_id` claim matches resolved tenant
3. Inject `search_path = clinic_{uuid}, public` into the database connection
4. All subsequent queries in that request automatically hit the correct schema

This means no service ever needs to add `WHERE clinic_id = ?` — the schema context handles it at the connection level.

### Clinic configuration object

Stored as JSONB in `public.clinics`:

```json
{
  "clinic_id": "a9f3...",
  "specialty_preset": "orthopedics",
  "pad_config": {
    "sections_enabled": ["chief_complaint", "examination", "diagnosis", "rx", "investigations", "advice"],
    "specialty_fields": ["musculoskeletal_exam", "xray_findings"],
    "vitals_fields": ["bp", "weight", "spo2"]
  },
  "branding": {
    "subdomain": "cityortho",
    "bot_name": "City Ortho Assistant",
    "logo_url": "s3://...",
    "primary_color": "#1D4E89",
    "letterhead_template": "s3://..."
  },
  "whatsapp_number": "+919876543210",
  "wa_business_account_id": "...",
  "language_preference": "hi"
}
```

---

## 4. Core data model

### Key design decisions

**`clinic_id` is implicit.** Because the schema-per-tenant model sets `search_path` at connection time, tables inside a tenant schema do not carry a `clinic_id` column. This eliminates an entire class of cross-tenant data leak bugs.

**Prescriptions are append-only.** A prescription is never updated after finalization. Corrections create a new prescription with `supersedes_id` pointing to the old one. This is medico-legally required and makes audit trivial.

**`jsonb` for specialty data.** Specialty-specific examination fields (e.g. `musculoskeletal_exam`, `dental_chart`, `ophthal_readings`) are stored as JSONB on the `prescriptions` table under `specialty_data`. This avoids the alternative of 80 different tables. The specialty config defines which fields render in the UI.

**CRDT-friendly fields.** Every mutable field carries a `updated_at` timestamp and `updated_by` (device_id). The sync engine uses these for last-write-wins conflict resolution at the field level.

### Core tables (abbreviated)

```sql
-- Patients
CREATE TABLE patients (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  abha_id         TEXT UNIQUE,
  name            TEXT NOT NULL,
  dob             DATE,
  gender          TEXT,
  phone           TEXT,
  alt_phone       TEXT,
  family_group_id UUID REFERENCES family_groups(id),
  allergies       JSONB DEFAULT '[]',
  pmh             JSONB DEFAULT '{}',
  tags            TEXT[],
  created_at      TIMESTAMPTZ DEFAULT now(),
  updated_at      TIMESTAMPTZ DEFAULT now(),
  updated_by      TEXT
);

-- Appointments
CREATE TABLE appointments (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  patient_id      UUID REFERENCES patients(id),
  doctor_id       UUID REFERENCES doctors(id),
  scheduled_at    TIMESTAMPTZ NOT NULL,
  type            TEXT CHECK (type IN ('in_clinic','teleconsult','home_visit')),
  status          TEXT CHECK (status IN ('booked','checked_in','in_consultation','completed','cancelled','no_show')),
  visit_purpose   TEXT CHECK (visit_purpose IN ('new','follow_up','renewal','procedure')),
  last_paid_at    TIMESTAMPTZ,
  created_at      TIMESTAMPTZ DEFAULT now()
);

-- Prescriptions (append-only)
CREATE TABLE prescriptions (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  appointment_id      UUID REFERENCES appointments(id),
  doctor_id           UUID REFERENCES doctors(id),
  supersedes_id       UUID REFERENCES prescriptions(id),
  chief_complaint     TEXT,
  diagnosis           TEXT,
  icd_codes           TEXT[],
  case_summary        TEXT,
  specialty_data      JSONB DEFAULT '{}',
  vitals_snapshot     JSONB,
  ai_transcript_id    UUID,
  finalized_at        TIMESTAMPTZ,
  created_at          TIMESTAMPTZ DEFAULT now()
);

-- Prescription lines
CREATE TABLE rx_lines (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  prescription_id     UUID REFERENCES prescriptions(id),
  drug_id             UUID REFERENCES public.drugs(id),
  drug_name           TEXT NOT NULL,
  dose                TEXT,
  frequency           TEXT,
  duration            TEXT,
  instructions        TEXT,
  is_highlighted      BOOLEAN DEFAULT false,
  sort_order          INT
);

-- Billing receipts
CREATE TABLE billing_receipts (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  appointment_id  UUID REFERENCES appointments(id),
  receipt_number  TEXT UNIQUE NOT NULL,
  subtotal        NUMERIC(10,2),
  gst_amount      NUMERIC(10,2),
  total           NUMERIC(10,2),
  payment_mode    TEXT,
  status          TEXT CHECK (status IN ('paid','cancelled','pending')),
  cancelled_at    TIMESTAMPTZ,
  cancel_reason   TEXT,
  created_at      TIMESTAMPTZ DEFAULT now()
);

-- Audit log (append-only, never deleted)
CREATE TABLE audit_log (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  entity_type TEXT NOT NULL,
  entity_id   UUID NOT NULL,
  action      TEXT NOT NULL,
  actor_id    UUID,
  actor_role  TEXT,
  before_data JSONB,
  after_data  JSONB,
  created_at  TIMESTAMPTZ DEFAULT now()
);
```

---

## 5. Offline-first architecture

### How it works

The client (both web and mobile) operates in two modes: online and offline. The goal is that the doctor never sees a difference in the EMR interface — the same screens, the same data, the same speed.

**On first load (online):**
1. Service worker pre-caches the app shell and today's data: today's appointments, patient records for those appointments, the clinic's drug library, templates, and ICD code index.
2. All this is written into IndexedDB on the client device.

**During offline use:**
1. API calls from the app are intercepted by the service worker.
2. Read requests are served from IndexedDB.
3. Write requests (save prescription, check in patient, add vital) are written to IndexedDB immediately (optimistic) and also appended to a local **sync queue** as operation log entries.
4. Each operation is stamped with a local timestamp and a vector clock entry.

**On reconnect:**
1. The network state monitor detects connectivity.
2. The sync queue is drained — operations are POSTed to `/api/sync/replay` in order.
3. The server CRDT merge engine processes each operation:
   - **Rx fields:** last-write-wins per field (not per document)
   - **Patient demographics:** server authoritative — offline edits queued for review flag
   - **Billing receipts:** append-only — no offline billing to prevent fraud
   - **Queue state:** server clock wins
4. The server returns a delta of changes that happened server-side since the client's `last_sync` timestamp.
5. Client applies the delta to IndexedDB and re-renders.

### What is available offline

| Feature | Offline support |
|---|---|
| View today's appointments | Yes — pre-cached |
| Open patient record | Yes — pre-cached for today's patients |
| Write prescription | Yes — sync queued |
| Enter vitals | Yes — sync queued |
| Drug search | Yes — local drug library cached |
| ICD code search | Yes — ICD index cached |
| Apply templates | Yes — templates cached |
| Create billing receipt | No — requires server (fraud prevention) |
| Send WhatsApp | No — requires network |
| Lab orders | No — requires network |

---

## 6. AI engine design

The AI engine is a separate Python/FastAPI service. All other services call it via internal HTTP. It never calls out to other services — it only receives requests and returns results.

### AI scribe flow

```
Doctor starts consultation
    → Client opens WebSocket to AI engine
    → Audio streamed in real-time
    → AI engine: STT (Whisper v3) → NLP (Claude claude-sonnet-4-6) → draft SOAP note
    → Draft streamed back to client as tokens
    → Doctor sees suggestion appear in the pad in real time
    → Doctor edits / approves
    → On approval: prescription saved to EMR service
```

### Drug interaction checker

Called synchronously before any prescription is finalized:

```
POST /ai/drug-interaction-check
{
  "drugs": [
    {"drug_id": "...", "name": "Warfarin", "dose": "5mg OD"},
    {"drug_id": "...", "name": "Aspirin", "dose": "75mg OD"}
  ],
  "patient_allergies": ["penicillin"],
  "patient_conditions": ["atrial_fibrillation"]
}

Response:
{
  "interactions": [
    {
      "severity": "major",
      "drugs": ["Warfarin", "Aspirin"],
      "description": "Increased bleeding risk. Monitor INR closely.",
      "action": "warn_block"
    }
  ],
  "allergy_alerts": []
}
```

Severity levels: `info` (show silently), `moderate` (show warning, allow save), `major` (block save, require doctor override with reason).

### Pediatric dose calculator

```
POST /ai/peds-dose
{
  "drug_id": "...",
  "drug_name": "Amoxicillin",
  "weight_kg": 14.5,
  "age_months": 36,
  "indication": "AOM"
}

Response:
{
  "recommended_dose": "50mg/kg/day",
  "calculated_dose": "725mg/day",
  "suggested_frequency": "250mg TDS",
  "formulation": "Syrup 125mg/5ml",
  "volume_per_dose": "10ml",
  "max_dose_per_day": "1500mg",
  "note": "Based on AAP guidelines for AOM. Adjust if renal impairment."
}
```

---

## 7. WhatsApp integration design

ClinicsForce uses the WhatsApp Business Platform (Meta Cloud API). Each clinic gets its own WhatsApp Business number — the bot speaks as "City Ortho Assistant," not "ClinicsForce."

### Message architecture

```
Inbound WA message
    → Meta webhook → Messaging service
    → Gatekeeper bot classifies intent:
        "book appointment" → Appointment service → confirmation
        "my prescription" → EMR service → PDF → WA media message
        "pay bill" → Billing service → UPI link
        "I need to speak to doctor" (consultation intent) → Payment link first
        "lab results" → Lab service → report PDF
        unclassified → Queue for staff reply
```

### Outbound message triggers (all free, no per-message charge)

| Event | Message | Trigger |
|---|---|---|
| Appointment booked | Confirmation + clinic maps link | `appointment.created` Kafka event |
| 30 min before appointment | Reminder | Scheduler cron |
| Prescription finalized | PDF + follow-up date | `prescription.finalized` Kafka event |
| Follow-up due | Reminder in preferred language | Scheduler cron |
| Vaccine due | Reminder with vaccine name | `vaccine_schedule.due` Kafka event |
| Medicine time | Dose reminder | Per-Rx scheduler |
| Post-visit | "Rate your experience?" | `appointment.completed` + 2hr delay |
| Positive rating | Google Review link | User response classifier |

---

## 8. ABDM / ABHA integration

### ABHA creation flow

```
Receptionist selects "Add via Aadhaar"
    → ABDM bridge service
    → UIDAI: send OTP to patient's Aadhaar-linked mobile
    → Patient enters OTP (or uses fingerprint via L1 device)
    → ABDM bridge: create/fetch ABHA ID
    → Link ABHA ID to patient record in EMR service
    → Health records consent request sent to patient
```

### FHIR health record sync

Every finalized prescription is converted to a FHIR R4 `MedicationRequest` bundle and pushed to the ABDM HIE (Health Information Exchange) via the ABDM bridge. The patient's consent status controls whether this happens automatically or on request.

---

## 9. Microservices communication patterns

### Synchronous (HTTP/gRPC) — user is waiting

- Doctor saves prescription → drug interaction check (AI engine)
- Receptionist searches patient → patient service
- Queue state fetch → appointments service
- Any user-facing read

### Asynchronous (Kafka events) — fire and forget

| Event topic | Producers | Consumers |
|---|---|---|
| `appointment.created` | Appointments svc | Messaging svc, Analytics svc |
| `appointment.completed` | Appointments svc | Messaging svc (Rx send), Growth svc (review trigger), Analytics svc |
| `prescription.finalized` | EMR svc | Messaging svc, ABDM bridge, Lab svc (if orders attached), Analytics svc |
| `payment.received` | Billing svc | Analytics svc, Messaging svc (receipt send) |
| `sync.ops` | Sync API | All services (offline replay) |
| `lab.result.received` | Lab svc | EMR svc (link to note), Messaging svc (notify patient) |

---

## 10. Security and compliance

### Authentication and authorization

- JWT-based authentication with 1-hour access tokens + 30-day refresh tokens
- MFA enforced for all doctor accounts (TOTP or Aadhaar OTP)
- RBAC roles: `superadmin`, `clinic_admin`, `doctor`, `nurse`, `receptionist`, `pharmacy_staff`, `lab_tech`
- Permission matrix stored in `public.role_permissions` — all endpoints check it at gateway level

### Data encryption

- At rest: AES-256 via AWS RDS encryption + S3 SSE-S3
- In transit: TLS 1.3 minimum everywhere
- Sensitive fields (Aadhaar number, ABHA ID): additionally encrypted at application level with AWS KMS

### Audit trail

Every mutation to patient data, billing data, and prescription data emits an `audit_log` entry. The audit log is append-only — no service has DELETE permission on it. It stores `before_data` and `after_data` as JSONB snapshots, making any state at any point in time reconstructible.

### Data residency

All data stored in AWS `ap-south-1` (Mumbai) primary and `ap-south-2` (Hyderabad) DR. No patient data leaves Indian soil. Required for DPDP Act 2023 compliance.

---

## 11. Observability

- **Traces:** Distributed tracing via OpenTelemetry → Datadog APM. Every request carries a `trace-id` from gateway to all downstream services.
- **Metrics:** Custom business metrics pushed to Datadog: prescriptions/min, sync queue depth, WA message delivery rate, offline session duration.
- **Alerts:**
  - Sync queue depth > 1000 ops for > 5 min → PagerDuty
  - Drug interaction service P99 > 2s → alert (it blocks Rx save)
  - WA delivery failure rate > 5% → alert
  - Any service error rate > 1% → alert

---

## 12. Scalability targets

| Metric | Target |
|---|---|
| Clinics (tenants) | 100,000 by year 3 |
| Concurrent active users | 50,000 |
| Prescriptions/day | 2,000,000 |
| API P99 latency | < 200ms |
| Drug interaction check P99 | < 500ms |
| Sync replay throughput | 10,000 ops/sec |
| WA message throughput | 500,000 messages/day |
| RPO (data loss tolerance) | < 1 minute |
| RTO (recovery time) | < 15 minutes |

### Scaling strategy

- **EMR service and Patient service:** stateless, horizontal pod autoscaling on CPU + request queue depth
- **AI engine:** GPU-backed pods, scale on inference queue depth; cheaper CPU pods for non-LLM tasks (dose calc, interaction check from rules DB)
- **PostgreSQL:** read replicas for reporting; connection pooling via PgBouncer; partitioned `audit_log` and `vital_readings` by month
- **Kafka:** 3-broker cluster, 30-day retention, compacted topics for latest-state views
- **WhatsApp gateway:** rate-limited at 1000 msg/sec per number; queue + retry with exponential backoff

---

## 13. Phase 1 implementation order (months 1–4)

The critical path for getting to a working, shippable EMR:

1. **Tenant provisioning** — clinic signup, schema creation, JSONB config
2. **Auth service** — JWT, RBAC, MFA
3. **Patient service** — create, search, family linking, ABHA stub
4. **Appointments service** — create, queue, status transitions
5. **EMR service** — prescription pad, Rx lines, templates (basic)
6. **Offline foundation** — service worker, IndexedDB, sync queue, sync API
7. **Drug database** — import and index 50,000 drugs, interaction rules (rule-based v1)
8. **Billing service** — receipt, GST, audit log
9. **Messaging service** — WA integration, appointment reminders (free tier)
10. **ABHA integration** — basic OTP flow

Ship phases 1–8 together as the MVP. That's a working offline-first EMR with billing. The rest of the roadmap layers on top.

---

*System design document v1.0 — ClinicsForce. June 2026.*
