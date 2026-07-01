# Docco — Product Requirements Document
## 18. Marketplace

**Status:** Approved (Phase 3 scope) · **Owner:** Head of Product · **Module owner (Eng):** Platform Team
**Requirement ID prefix:** `MKT`

---

### 1. Purpose

This module governs Docco's extensibility surface: third-party integrations (diagnostic chains, insurance providers, pharmacy distributors), shareable custom role/configuration templates between organizations, and the structural foundation for the "Dost Doctor" referral program. It is the mechanism by which Docco grows capability without every feature being built by Docco's own engineering team.

### 2. Problem

A platform that can only grow through its own engineering team's roadmap capacity grows linearly. Enterprise customers and large hospital chains frequently require integrations with systems Docco cannot prioritize building natively for every customer (a specific regional insurance provider's claims API, a specific diagnostic chain's existing lab system). Without a marketplace/integration framework, every such requirement becomes a one-off engineering project that does not scale.

### 3. Business value

Marketplace integrations and partner referrals create a growth and retention loop that is structurally cheaper than direct sales and engineering-built integrations. The "Dost Doctor" referral mechanic (every clinic gets a unique referral link; successful referrals earn free months or branded merchandise) directly reduces customer acquisition cost.

### 4. User value

A clinic can extend Docco with the specific third-party tools relevant to their practice (a preferred diagnostic partner, an insurance TPA) without waiting for Docco's roadmap, and can earn tangible rewards for bringing other clinics onto the platform.

### 5. Goals

- Provide a structured integration framework (webhook-based, per the Architecture Spec's event architecture) allowing third-party partners to connect to Docco events and data with appropriate consent and scoping.
- Provide the "Dost Doctor" referral program: unique referral links, tracked conversion, and reward fulfillment.
- Provide a template-sharing mechanism for custom roles and configuration presets (referenced as a future consideration in `05_RBAC.md`).

### 6. Non-goals

- This module does not implement specific named third-party integrations (e.g., a specific insurance provider's API) — those are individually scoped, tracked in `22_Integrations.md`, and built as needed; this module defines the generic framework they plug into.
- This module is explicitly Phase 3 scope — it does not block or gate any Phase 1/2 module's launch.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Growth/Marketing | Owns the referral program's design and reward economics |
| Business Development | Owns partner relationships (diagnostic chains, insurance providers) that integrate through this framework |
| Engineering | Must ensure third-party integrations cannot compromise tenant data isolation or security posture |
| Enterprise Sales | Marketplace integrations are frequently a stated requirement in hospital chain RFPs |

### 8. Primary users

Clinic Owners who browse and enable marketplace integrations, and who participate in the referral program.

### 9. Secondary users

Third-party partner organizations whose systems integrate through this framework.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `01_Authentication.md` | Third-party integrations require a defined OAuth/API-key-based access pattern building on the platform's identity model |
| `05_RBAC.md` | Marketplace integration permissions must respect the same tenant-scoped access controls as any internal module |
| `02_Organization.md` | Referral attribution and reward fulfillment is organization-scoped |

| Depended on by | Reason |
|---|---|
| `22_Integrations.md` | Specific named integrations are built using this module's framework |
| `21_APIs.md` | Marketplace integrations consume the public API surface defined there |

### 11. Business rules

- **MKT-RULE-01:** Any third-party integration accessing organization data must be explicitly enabled by an Owner/Admin with informed consent describing exactly what data scope is being granted — no integration is enabled by default or silently.
- **MKT-RULE-02:** A third-party integration's data access is scoped using the same RBAC permission model used internally (per `05_RBAC.md`'s permission catalog) — an integration is, architecturally, treated as a special class of API-key-authenticated member with explicitly defined, narrow permissions, never a blanket organization-wide grant.
- **MKT-RULE-03:** An organization can revoke a marketplace integration's access at any time, with immediate effect (consistent with the permission cache invalidation behavior defined in `05_RBAC.md`).
- **MKT-RULE-04:** "Dost Doctor" referral rewards are earned only upon a referred organization completing trial-to-paid conversion (per `ORG-RULE-04`), not merely upon trial sign-up, to align incentives with genuine value creation rather than link-sharing volume alone.
- **MKT-RULE-05:** A referral link is uniquely attributable to the referring organization; referral attribution is locked at the referred organization's creation time and cannot be retroactively reassigned.
- **MKT-RULE-06:** Custom role/configuration templates shared via the marketplace are anonymized of any organization-identifying details (no patient data, no organization name, only the structural permission/configuration definition) before being made shareable.

### 12. User stories

**MKT-001**
As a clinic Owner who refers another doctor to Docco,
I want to track whether my referral converts to a paying customer,
So that I know when I've earned my reward.

*Acceptance Criteria*
- Given I share my unique referral link, When a new organization signs up using it, Then the referral is attributed and visible in my referral dashboard with status "Trial Started."
- Given that organization converts to a paid subscription, When the conversion completes, Then my referral status updates to "Converted" and my reward (1 month free or merchandise threshold progress) is automatically applied.

**MKT-002**
As a clinic Owner wanting to connect a preferred diagnostic lab partner,
I want to review exactly what data access the integration requires before enabling it,
So that I make an informed decision about third-party data sharing.

*Acceptance Criteria*
- Given I browse the marketplace and select a diagnostic lab integration, When I view its details before enabling, Then I see a clear, specific list of data scopes requested (e.g., "create lab orders," "receive lab results") rather than a vague blanket permission statement.
- Given I enable the integration, When it begins operating, Then its actions are visible in the organization's audit log, attributed to the integration's identity, consistent with how any other system actor's actions are logged.

**MKT-003**
As a clinic Owner who decides to stop using a marketplace integration,
I want to revoke its access immediately,
So that it can no longer interact with my organization's data.

*Acceptance Criteria*
- Given I revoke an integration, When the action completes, Then any subsequent API calls from that integration are rejected within seconds, consistent with the platform's general permission cache invalidation speed.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| Referred organization signs up via a referral link but later transfers ownership to a different person (per `ORG-RULE-09`/ownership transfer) | Referral attribution remains with the original referring organization regardless of subsequent ownership changes at the referred organization, per MKT-RULE-05's lock-at-creation rule. |
| A marketplace integration is revoked mid-transaction (e.g., a lab order was being created via the integration's API call when access was revoked) | The in-flight transaction is allowed to complete if already authorized at initiation (consistent with `MEM-RULE-07`'s mid-session permission change handling), but no subsequent calls are authorized. |
| Two organizations both claim the same referral attribution due to a tracking error (e.g., link shared and forwarded multiple times) | Attribution is determined by the actual referral link/code used at sign-up, recorded immutably at that moment — any dispute is resolved by this recorded data, not by competing claims. |
| A third-party integration partner's own service is compromised, posing a risk to connected organizations | Docco maintains the ability to platform-wide disable a specific integration partner's access across all connected organizations as an emergency security measure, with affected organizations notified immediately. |

### 14. Permissions

| Action | Owner | Admin | Others |
|---|---|---|---|
| Enable a marketplace integration | Yes | Yes | No |
| Revoke a marketplace integration | Yes | Yes | No |
| View referral dashboard/status | Yes | Yes | No |
| Generate/share referral link | Yes | Yes | No |
| Publish a custom role template to the marketplace | Yes | Yes | No |

### 15. Validation

| Field | Validation rule |
|---|---|
| Integration API key/credential | Generated and managed per standard OAuth 2.0 / API key security practices, never exposed in plaintext after initial generation |
| Referral link code | Unique per organization, generated at organization creation, immutable |

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Referral converts to paid | Email + in-app | Referring organization's Owner |
| Referral reward earned (merchandise threshold) | Email | Referring organization's Owner |
| Marketplace integration enabled/revoked | In-app | Owner, Admins |
| Integration partner security incident (emergency disable) | Email + in-app (urgent) | Affected organizations' Owners |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `marketplace.referral_link_shared` | — | Referral program engagement |
| `marketplace.referral_converted` | days_to_conversion | Referral program effectiveness |
| `marketplace.integration_enabled` | integration_id | Marketplace adoption |
| `marketplace.integration_revoked` | integration_id, tenure_days | Integration satisfaction/churn signal |
| `marketplace.template_published` | template_type | Community contribution tracking |

### 18. Success metrics

| Metric | Target |
|---|---|
| Referral program participation rate (organizations sharing at least one link) | ≥ 15% of active organizations by FY2027 |
| Referral conversion rate (trial started via referral → paid) | ≥ 40% (expected higher than baseline organic conversion due to warm introduction) |
| Marketplace integrations enabled per organization (among those with 1+) | Tracked, no specific target in Phase 3 launch year |

### 19. Failure states

| Failure | System response |
|---|---|
| A marketplace integration's webhook endpoint becomes unresponsive | Consistent with the Architecture Spec's general webhook delivery behavior (retries with exponential backoff, dead-letter queue after exhaustion, alert to the connecting organization's admin). |

### 20. Future considerations

- Paid marketplace listings / revenue-share model for premium third-party integrations (significant commercial design work required, not yet scoped).
- Public template marketplace beyond custom roles (e.g., shareable EMR specialty templates, per `08_EMR.md`'s template system).
- Partner certification program for diagnostic/insurance integration partners.

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| What is the exact reward structure and fulfillment mechanism for the "Dost Doctor" program (free months vs. merchandise vs. cash equivalent)? | Growth/Marketing | Open — commercial design, tracked separately, this PRD defines only the structural/tracking requirements |

### 22. Out of scope

- Specific named third-party integrations — see `22_Integrations.md`
- Commercial/reward economics design — Growth/Marketing deliverable, not specified in this document

---

*Module PRD 18 of 22. Cross-references: `01_Authentication.md`, `02_Organization.md`, `05_RBAC.md`, `21_APIs.md`, `22_Integrations.md`.*
