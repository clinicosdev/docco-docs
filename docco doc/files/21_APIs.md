# Docco — Product Requirements Document
## 21. Public APIs

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Platform Team
**Requirement ID prefix:** `API`

---

### 1. Purpose

The Public API is Docco's programmatic interface to the outside world. It allows third-party developers, enterprise customers, and Docco's own first-party apps (web, mobile, WhatsApp bot) to interact with the platform under the same authentication, authorization, and tenancy model that governs the product itself. The API is not a backend convenience layer — it is a strategic product surface that determines Docco's extensibility, ecosystem viability, and enterprise readiness.

### 2. Problem

Healthcare SaaS platforms that ship without a well-designed public API become walled gardens. Hospital chains have existing HIS (Hospital Information Systems), insurance portals, and diagnostic lab software that they will not abandon for Docco. A platform-first architecture without API access is a contradiction — platforms must be programmable to earn that name.

### 3. Business value

A public API unlocks three commercial outcomes:
1. **Enterprise deal-closer** — hospital chains cite API availability as a top-3 requirement in RFPs.
2. **Partner ecosystem** — insurance integrators, diagnostic chains, and pharmaceutical companies build on Docco rather than competing with it.
3. **ISV revenue** — the Marketplace (`18_Marketplace.md`) is only possible if third-party developers can build on a stable, versioned API.

### 4. User value

An enterprise IT team can integrate Docco with their existing hospital HIS, HRMS, or insurance portal without requiring Docco to build a bespoke integration for every customer.

### 5. Goals

- Ship a REST API covering all core resource operations (Patients, Appointments, Prescriptions, Billing, Lab, Inventory) by end of Phase 1.
- Provide API keys with org-level and permission-scoped access.
- Version the API from day one (`/v1/`) with a formal deprecation policy.
- Provide OpenAPI 3.1 specification, an auto-generated SDK (TypeScript + Python Phase 1), and a developer portal with live documentation.
- Enforce the same RBAC permission model on API requests as on UI requests — no API bypass.
- Support webhooks for all major domain events.

### 6. Non-goals

- GraphQL API — specified as a Phase 3 addition; REST is Phase 1.
- Real-time subscriptions (WebSockets for live updates to external consumers) — Phase 3.
- AI inference API (exposing drug interaction or SOAP generation externally) — Phase 3 research track.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Enterprise Sales | API availability closes deals; API maturity accelerates trust |
| Engineering (Platform) | API design is the most expensive to change after publication |
| Security/Compliance | API keys are a primary attack surface; scope-limiting and audit are critical |
| Third-party developers | Developer experience, SDK quality, documentation clarity |

### 8. Primary users

Enterprise clinic IT teams, systems integrators building on behalf of hospital chains, and third-party ISV developers building Marketplace apps.

### 9. Secondary users

Docco's own first-party clients (web app, mobile app, WhatsApp bot) are internal consumers of the same API surface — this guarantees the API is real, not ceremonial.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `01_Authentication.md` | API keys are associated with an authenticated user/org context |
| `05_RBAC.md` | All API requests are evaluated against the RBAC permission model |
| `02_Organization.md` | API keys are scoped to an organization |
| `18_Marketplace.md` | Third-party Marketplace apps use the Public API |

| Depended on by | Reason |
|---|---|
| `22_Integrations.md` | All integrations consume the Public API |
| `18_Marketplace.md` | Marketplace app runtime depends on the API |

### 11. Business rules

- **API-RULE-01:** Every API request must include either a valid JWT (user-context request, same as UI) or a valid API key (machine-to-machine). No anonymous API access is permitted for any endpoint.
- **API-RULE-02:** An API key is scoped to one organization and one or more permission scopes (a subset of the RBAC permission catalog). A key cannot grant more permissions than the creating user's own permission set — no privilege escalation via API key creation.
- **API-RULE-03:** API keys are shown in plaintext exactly once at creation time. After that, only the key prefix (first 8 characters) and metadata are visible. Lost keys must be rotated, not recovered.
- **API-RULE-04:** An API key can be given an expiry date (optional). Expired keys are rejected with `401 Unauthorized`, not silently treated as active.
- **API-RULE-05:** All API requests are rate-limited per API key. Default limits: 1,000 requests/minute, burst 5,000/30 seconds. Enterprise keys have negotiable limits. Rate limit headers are returned on every response.
- **API-RULE-06:** Every API response includes a `X-Request-ID` header containing a UUID v7 that links the request to the distributed trace in Datadog. Third-party developers include this ID in support tickets.
- **API-RULE-07:** API versioning is URL-prefix-based (`/v1/`, `/v2/`). A new major version is created only for breaking changes. Non-breaking additions (new optional response fields, new endpoints) are made in the current version. A deprecation notice is published minimum 12 months before any version is sunset.
- **API-RULE-08:** All write operations (POST, PATCH, DELETE) accept an `Idempotency-Key` header (UUID, client-generated). Duplicate requests with the same key within 24 hours return the cached response. This prevents double-booking, double-billing, and double-registration from retry logic.
- **API-RULE-09:** Pagination on list endpoints is cursor-based. Offset pagination is not offered. Cursors are opaque base64-encoded strings; clients must not parse or construct them.
- **API-RULE-10:** Webhook deliveries are signed with an HMAC-SHA256 signature using the clinic's webhook secret (per `11_EventArchitecture` in the Architecture Spec). Third-party receivers must validate this signature before processing.

### 12. API surface — Phase 1 endpoints

#### Patients
```
GET    /v1/patients                  List patients (paginated, filterable)
POST   /v1/patients                  Create patient
GET    /v1/patients/{id}             Get patient
PATCH  /v1/patients/{id}             Update patient demographics
GET    /v1/patients/{id}/vitals      List vitals (paginated)
POST   /v1/patients/{id}/vitals      Record vital reading
GET    /v1/patients/{id}/timeline    Chronological health timeline
```

#### Appointments
```
GET    /v1/appointments              List appointments (filter: date, doctor, status, branch)
POST   /v1/appointments              Create appointment
GET    /v1/appointments/{id}         Get appointment
PATCH  /v1/appointments/{id}/status  Transition appointment status
POST   /v1/appointments/bulk-reschedule  Bulk reschedule for a date range
```

#### Prescriptions (read-only in Phase 1 external API)
```
GET    /v1/prescriptions             List prescriptions (filter: patient, date)
GET    /v1/prescriptions/{id}        Get prescription
GET    /v1/prescriptions/{id}/pdf    Download prescription PDF (signed URL)
```

#### Billing
```
GET    /v1/receipts                  List receipts (paginated)
POST   /v1/receipts                  Create receipt
GET    /v1/receipts/{id}             Get receipt
PATCH  /v1/receipts/{id}/cancel      Cancel receipt (creates credit note)
GET    /v1/patients/{id}/dues        Get patient outstanding dues
```

#### Lab
```
GET    /v1/lab/orders                List lab orders
POST   /v1/lab/orders                Create lab order
GET    /v1/lab/orders/{id}           Get lab order
POST   /v1/lab/orders/{id}/result    Submit lab result (for partner lab integration)
```

#### Organization (metadata, read-only)
```
GET    /v1/organization              Get current organization details
GET    /v1/organization/members      List active members
GET    /v1/organization/branches     List branches
```

#### Webhooks
```
GET    /v1/webhooks                  List registered webhook endpoints
POST   /v1/webhooks                  Register webhook endpoint
DELETE /v1/webhooks/{id}             Remove webhook endpoint
GET    /v1/webhooks/{id}/deliveries  List recent delivery attempts + status
```

### 13. Webhook event catalog

| Event | Payload includes |
|---|---|
| `patient.created` | patient_id, name, phone (masked), branch_id |
| `appointment.created` | appointment_id, patient_id, doctor_id, scheduled_at, type |
| `appointment.status_changed` | appointment_id, old_status, new_status |
| `prescription.finalized` | prescription_id, patient_id, appointment_id, drug_count |
| `lab_result.received` | order_id, patient_id, result_status (normal/abnormal) |
| `receipt.created` | receipt_id, patient_id, total, payment_mode |
| `payment.received` | receipt_id, amount, payment_mode |
| `member.joined` | user_id, role, branch_ids |
| `member.removed` | user_id |

### 14. Developer portal requirements

- **API reference:** Auto-generated from OpenAPI 3.1 spec. Always in sync with the actual API — generated from the same spec the gateway validates against.
- **Try-it console:** Live API explorer with sandbox organization — developers can make real API calls against a seeded test clinic without affecting production.
- **SDK downloads:** TypeScript and Python SDKs auto-generated from spec, published to npm and PyPI. CLI tool (`docco api`) for rapid testing.
- **Changelog:** Every API change (additive or breaking) documented with version, date, and migration guide.
- **Status page:** Real-time API uptime and latency metrics at `status.docco.in`.
- **Webhook tester:** Replay recent webhook deliveries, inspect payloads, and trigger test events to a developer's endpoint.

### 15. User stories

**API-001**
As an enterprise hospital IT integrator,
I want to create an API key scoped to only patient-read and appointment-create permissions,
So that the integration I'm building has the minimum required access and cannot accidentally write clinical or billing data.

*Acceptance Criteria*
- Given I am an Admin or Owner, When I create an API key, Then I can select a subset of permissions from my organization's allowed permission set; I cannot grant permissions I don't personally hold.
- Given the key is created, When I copy it, Then I see the full key exactly once; subsequent views show only the prefix and creation metadata.

**API-002**
As a partner lab's integration system,
I want to POST lab results back to Docco via a webhook receiver pattern,
So that lab results appear in the patient's timeline automatically when ready.

*Acceptance Criteria*
- Given I have a valid API key with `lab:write` scope, When I POST to `/v1/lab/orders/{id}/result` with a valid result payload, Then the result is attached to the order, the patient's timeline updates, and a `lab_result.received` webhook is fired to any registered receivers.
- Given my API key is expired, When I make the POST request, Then I receive `401 Unauthorized` with a response body identifying key expiry, not a generic failure.

**API-003**
As a developer building a Marketplace app,
I want idempotent appointment creation,
So that retry logic in my integration doesn't create duplicate appointments during network instability.

*Acceptance Criteria*
- Given I send `POST /v1/appointments` with `Idempotency-Key: abc-123`, When the request succeeds, Then the appointment is created and the response is cached for 24 hours.
- Given I send the identical request again with `Idempotency-Key: abc-123` within 24 hours, When processed, Then the same appointment ID and response are returned without creating a second appointment.

### 16. Edge cases

| Edge case | Expected behavior |
|---|---|
| API key is used from an IP not previously seen for that key | Currently: no IP restriction enforcement in Phase 1. Log the event. Phase 3: optional IP allowlist per key. |
| Webhook receiver endpoint returns 5xx repeatedly | Retry with exponential backoff (1min, 5min, 30min, 2h, 24h). After 5 consecutive failures, webhook endpoint is auto-disabled and Admin notified. Re-enable is manual. |
| API consumer sends a payload with unknown/extra JSON fields | Unknown fields are silently ignored (Postel's Law). Response validation strictly enforces the schema in the outbound direction. |
| API key deleted while a long-running batch request is mid-flight | The in-flight request completes (it passed authentication at initiation); subsequent requests with the deleted key are rejected. |
| Two API consumers simultaneously create the same patient via concurrent POST requests | Same duplicate detection as UI path (PAT-RULE-03) — second creation attempt that triggers duplicate detection returns a `409 Conflict` with the existing patient ID in the response body, allowing the caller to use the existing record. |

### 17. Permissions

| Action | Owner | Admin | Other roles |
|---|---|---|---|
| Create API key | Yes | Yes | No |
| View API key list (prefix + metadata only) | Yes | Yes | No |
| Delete/rotate API key | Yes | Yes (own keys) | No |
| Register webhook endpoint | Yes | Yes | No |
| View webhook delivery logs | Yes | Yes | No |

### 18. Validation

| Field | Rule |
|---|---|
| API key permissions | Must be a non-empty subset of the creating user's own permission set |
| API key expiry | Must be a future date, or null (no expiry) |
| Webhook URL | Valid HTTPS URL; no localhost or private IP ranges; validated with a test delivery on registration |
| `Idempotency-Key` | UUID format, max 64 characters |
| Pagination limit | Max 100 per page; default 20 |

### 19. Notifications

| Event | Channel | Recipient |
|---|---|---|
| New API key created | Email | Owner |
| API key deleted | Email | Owner |
| Webhook endpoint auto-disabled (repeated failure) | Email + in-app | Owner, Admins |
| API key approaching expiry (7 days before) | Email | Key creator, Owners |

### 20. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `api.key_created` | permission_count, has_expiry | API adoption |
| `api.key_used` | endpoint, method, status_code, latency_ms | Usage monitoring |
| `api.rate_limit_hit` | key_id | Capacity planning |
| `api.webhook_delivered` | event_type, latency_ms | Webhook reliability |
| `api.webhook_failed` | event_type, attempt_number | Reliability tracking |

### 21. Success metrics

| Metric | Target |
|---|---|
| API P99 latency | ≤ 200ms for read endpoints, ≤ 500ms for writes |
| API availability | 99.9% |
| Webhook delivery success rate (first attempt) | ≥ 95% |
| SDK download-to-first-API-call time | ≤ 30 minutes (developer onboarding metric) |
| Organizations with at least one active API key | ≥ 10% of enterprise-tier orgs by end FY2027 |

### 22. Failure states

| Failure | System response |
|---|---|
| API gateway unavailable | Returns `503 Service Unavailable` with `Retry-After` header; clients should not interpret as a 4xx (authentication/permission issue) |
| Database read timeout on list endpoint | Returns `503` with specific error code `DATABASE_TIMEOUT`; instructs caller to retry with smaller page size or narrower filters |
| Idempotency cache (Redis) unavailable | Write requests without idempotency key proceed normally; requests with an `Idempotency-Key` return `503` (we cannot guarantee idempotency without the cache, so we decline rather than risk double-writes) |

### 23. Non-functional requirements

| Requirement | Specification |
|---|---|
| Versioning | URL-prefix versioning; minimum 12-month deprecation notice before version sunset |
| Backward compatibility | New optional fields may be added to responses at any time; existing fields never renamed or removed within a version |
| Documentation | OpenAPI 3.1 spec maintained as the source of truth; auto-generated SDKs and reference docs; updated in sync with every release |
| Security | All endpoints HTTPS only; TLS 1.3 minimum; API keys transmitted only in headers, never query parameters |
| Compliance | All API access logged in the audit trail with actor (key ID), action, timestamp, and IP |

### 24. Future considerations

- GraphQL API as a supplementary surface for complex queries (patient timeline, nested appointment+prescription data) — Phase 3.
- Real-time WebSocket API for live queue state updates (e.g., external queue display screens in clinic waiting rooms) — Phase 3.
- Public AI inference API (drug interaction check, dose calculation) for verified healthcare software vendors — Phase 3 research track.
- Per-endpoint rate limit customization per API key (currently all keys share the default limit profile; enterprise keys need configurable limits).

### 25. Open questions

| Question | Owner | Status |
|---|---|---|
| Should prescription write access be available in the Phase 1 public API, or intentionally kept read-only externally until the API's security model is validated in production? | Product + Security | Open — current recommendation: read-only prescription access in Phase 1 external API; write access via API in Phase 2 after audit of access patterns |
| Should we offer a webhooks-to-Kafka bridge for enterprise customers (direct Kafka topic subscription instead of HTTP webhooks)? | Engineering + Enterprise Sales | Open — Phase 3 consideration |

### 26. Out of scope

- Internal service-to-service API (covered in Architecture Specification) — this PRD covers only the publicly documented, versioned, external-facing API
- AI model inference APIs — see `13_AI.md`
- Consumer (patient-facing) API — tracked in the Consumer App workstream (separate PRD)

---

*Module PRD 21 of 22. Cross-references: `01_Authentication.md`, `02_Organization.md`, `05_RBAC.md`, `18_Marketplace.md`, `22_Integrations.md`.*
