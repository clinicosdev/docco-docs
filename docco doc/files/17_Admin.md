# Docco — Product Requirements Document
## 17. Admin

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Platform Team
**Requirement ID prefix:** `ADM`

---

### 1. Purpose

This module governs Docco's internal Platform Admin capabilities: organization lifecycle actions (suspend, restore, archive), user account support actions (force-logout, suspension, identity verification for account recovery), platform-wide audit log review, and compliance/legal data request handling (e.g., DPDP right-to-erasure). This is the internal tool surface used by Docco's own team, not by clinic staff.

### 2. Problem

Every SaaS platform requires an internal operational layer for support, security incident response, and compliance obligations that cannot be delegated to customer-facing self-service tools. Without a defined, permission-controlled internal admin surface, these necessary actions either don't happen reliably or happen through direct, unaudited database access — both unacceptable for a healthcare platform.

### 3. Business value

A well-built internal admin tool directly reduces support resolution time and is a precondition for any compliance certification (every audit framework requires demonstrable, controlled internal access procedures, not "an engineer ran a database query").

### 4. User value

For Docco's internal teams: the ability to resolve customer issues (locked-out Owner, billing dispute requiring temporary suspension reversal) quickly and safely. For clinics: confidence that any internal Docco access to their data is itself audited, permissioned, and never arbitrary.

### 5. Goals

- Provide Platform Admin tooling for organization lifecycle management (suspend, restore, archive) consistent with the rules defined in `02_Organization.md`.
- Provide user account support tooling (force-logout, account suspension, identity-verified recovery) consistent with `01_Authentication.md`.
- Provide a platform-wide, cross-organization audit log review capability strictly for compliance/security investigation purposes.
- Ensure every internal admin action is itself logged with the same rigor applied to customer-facing actions — internal access has no audit exemption.

### 6. Non-goals

- This module does not define organization-level admin capabilities available to clinic Owners/Admins themselves — that is `16_Settings.md` and the relevant owning module (e.g., `04_Membership.md` for member management).
- This module does not implement a general-purpose internal BI/reporting tool — see `14_Analytics.md`'s internal-equivalent system (referenced but not specified in this document set, owned separately by Docco's Data team).

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Customer Success / Support | Primary daily users for resolving customer-reported issues |
| Security/Compliance | Owns the audit review capability and incident response workflows |
| Engineering | Internal admin tooling must be built with the same access-control rigor as customer-facing product, not as an unguarded backdoor |
| Legal | DPDP/compliance data requests are processed through this module's tooling |

### 8. Primary users

Docco's internal Customer Success, Support, and Security/Compliance teams.

### 9. Secondary users

Docco's Engineering team, for incident response scenarios requiring elevated, time-boxed access (defined under a distinct break-glass procedure, see Future Considerations).

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `01_Authentication.md` | User account support actions act on entities defined there |
| `02_Organization.md` | Organization lifecycle actions act on entities defined there |
| `05_RBAC.md` | Internal admin actions are themselves permission-gated by an internal-only role system, separate from but architecturally consistent with the customer-facing RBAC model |

| Depended on by | Reason |
|---|---|
| All customer-facing modules, indirectly | Support escalations from any module ultimately resolve through this module's tooling |

### 11. Business rules

- **ADM-RULE-01:** Every Platform Admin action that modifies customer data (organization status change, user suspension, force-logout) requires the acting internal employee to provide a reason/ticket reference before the action can be submitted — this is mandatory, not optional metadata.
- **ADM-RULE-02:** Platform Admins do not have standing, unrestricted access to read clinical patient data (prescriptions, lab results, clinical notes) as a default capability. Access to clinical content for support purposes requires a distinct, higher-privilege "Clinical Data Support" permission, granted to a minimal subset of trained personnel, and every such access is logged with the same rigor as a write action.
- **ADM-RULE-03:** Organization suspension/restoration actions performed by a Platform Admin must reference the underlying business reason (per `ORG-RULE-05` through `ORG-RULE-08`'s defined lifecycle) and cannot arbitrarily override the documented lifecycle rules without an explicit, separately-logged "manual override" justification reviewed by a second team member (four-eyes principle for any lifecycle rule deviation).
- **ADM-RULE-04:** Right-to-erasure (DPDP) requests are processed through a dedicated workflow that evaluates legal retention requirements (per `PAT-RULE-04` and related legal retention questions flagged across module PRDs) before any data is purged — this module provides the workflow tooling; the underlying legal determination is made by Legal/Compliance, not automated.
- **ADM-RULE-05:** All Platform Admin actions are recorded in a dedicated internal audit log, separate from but cross-referenceable with the customer-facing audit log defined in the Architecture Spec, and this internal audit log is itself append-only and immutable.

### 12. User stories

**ADM-001**
As a Support team member,
I want to force-logout a user whose account is suspected of being compromised,
So that I can immediately stop unauthorized access while investigation continues.

*Acceptance Criteria*
- Given I have the appropriate internal permission, When I force-logout a user with a documented reason, Then all of that user's active sessions across all organizations are invalidated within 5 seconds, consistent with `01_Authentication.md`'s session revocation behavior.
- Given the action completes, When I view the internal audit log, Then it shows my identity, the action, the reason provided, and the timestamp.

**ADM-002**
As a Security/Compliance team member investigating an access anomaly,
I want to review the audit trail across organizations for a specific time window,
So that I can identify the scope of a potential incident.

*Acceptance Criteria*
- Given I have audit review permission, When I query the platform-wide audit log by time range and action type, Then I see matching entries across organizations without needing per-organization access grants for this read-only investigative purpose.

**ADM-003**
As a Customer Success team member helping a clinic Owner who lost access to their MFA device and recovery codes,
I want a documented, identity-verified account recovery process,
So that I can restore their access without compromising security.

*Acceptance Criteria*
- Given the Owner completes an out-of-band identity verification (per the Standard Operating Procedure referenced in `01_Authentication.md` Open Questions), When I process the recovery, Then MFA is reset for that account and the action is logged with the verification method used.

**ADM-004**
As a Legal/Compliance team member processing a patient's right-to-erasure request,
I want a structured workflow that checks legal retention requirements before allowing any purge,
So that we never delete data we are legally required to retain.

*Acceptance Criteria*
- Given an erasure request is submitted, When the workflow evaluates the patient's record types, Then it surfaces the applicable retention period for each record category and blocks purge of any record still within its mandatory retention window, while allowing purge of records outside retention requirements.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| A Platform Admin action is needed urgently outside the four-eyes review window (e.g., active security incident requiring immediate organization suspension) | A defined "emergency action" path exists that allows immediate action by a single authorized Security team member, with mandatory retroactive second-reviewer sign-off within 24 hours — urgency is not a justification for skipping audit, only for sequencing the review after the action. |
| Right-to-erasure request conflicts with an active legal hold (e.g., ongoing litigation related to that patient's care) | Erasure is blocked entirely regardless of standard retention period expiry, with the legal hold reason recorded; this overrides the normal retention-based workflow. |
| Internal admin tool itself becomes unavailable during a customer-impacting incident | A documented break-glass procedure (direct, heavily audited database access by a senior engineer, requiring dual sign-off and full session recording) exists as a last resort, explicitly separate from and more restrictive than normal admin tooling. |

### 14. Permissions

This module's permission model is internal-only, separate from the customer-facing RBAC system, though architecturally consistent with it:

| Action | Support Tier 1 | Support Tier 2 | Security/Compliance | Engineering (break-glass only) |
|---|---|---|---|---|
| Force-logout a user | Yes | Yes | Yes | Yes |
| Suspend/restore an organization | No | Yes | Yes | No (use Tier 2 path) |
| Access clinical patient data | No | No | Yes (Clinical Data Support grant only) | No |
| Review platform-wide audit log | No | Limited (own-handled tickets) | Yes (full) | No |
| Process right-to-erasure request | No | No | Yes | No |

### 15. Validation

| Field | Validation rule |
|---|---|
| Action reason/ticket reference | Mandatory, minimum 10 characters, ideally a structured ticket ID format validated against the internal support ticketing system |
| Emergency action override justification | Mandatory, minimum 50 characters, requires retroactive second-reviewer approval within 24 hours |

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Organization suspended/restored by Platform Admin | Email (to the affected organization, per `02_Organization.md`) | Organization Owner |
| Emergency action taken | Internal Slack/PagerDuty | Security/Compliance leadership |
| Right-to-erasure request processed | Internal + email confirmation to requester | Legal/Compliance, the requesting patient (confirmation only, not detail) |

### 17. Analytics events

(Internal operational metrics, not customer-facing product analytics.)

| Event | Properties | Purpose |
|---|---|---|
| `admin.action_taken` | action_type, tier | Internal tooling usage and support workload tracking |
| `admin.emergency_action_used` | — | Security incident frequency tracking |
| `admin.erasure_request_processed` | outcome (purged/partial/blocked) | Compliance workflow tracking |

### 18. Success metrics

| Metric | Target |
|---|---|
| Median time to resolve a standard account recovery request | ≤ 4 business hours |
| Emergency action retroactive review completion within 24 hours | 100% |
| Right-to-erasure requests processed within legally required timeframe | 100% |
| Unauthorized/anomalous internal admin access incidents | 0 per quarter |

### 19. Failure states

| Failure | System response |
|---|---|
| Internal audit logging itself fails during an admin action | The admin action is blocked from completing if its audit log entry cannot be written — consistent with the platform-wide principle that an unauditable action is treated as a failed action, not a silent success. |

### 20. Future considerations

- Formal break-glass procedure tooling (currently described as a manual SOP in edge cases; a dedicated, even-more-restricted tooling surface for this is a Phase 2 build).
- Self-service organization data export request portal reducing the need for Support-mediated requests.

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| What specific identity verification steps constitute the Standard Operating Procedure for MFA-and-recovery-code-loss account recovery? | Security + Customer Success | Open — referenced as a dependency in `01_Authentication.md`, needs to be formally documented as an SOP, not left implicit |

### 22. Out of scope

- Customer-facing organization administration (Settings, Members) — see `16_Settings.md` and `04_Membership.md`
- Internal BI/reporting infrastructure beyond audit log review — separate internal system

---

*Module PRD 17 of 22. Cross-references: `01_Authentication.md`, `02_Organization.md`, `05_RBAC.md`.*
