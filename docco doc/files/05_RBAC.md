# Docco — Product Requirements Document
## 05. Roles & Permissions (RBAC)

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Platform Team
**Requirement ID prefix:** `RBAC`

---

### 1. Purpose

This module defines what each role can and cannot do within an organization. It governs the built-in role catalog, custom role creation, permission inheritance, resource-level scoping, and the evaluation logic that determines whether any given action is allowed.

### 2. Problem

A clinic has fundamentally different trust levels among its staff: a doctor needs full clinical access; a receptionist needs scheduling and basic registration access but must never see clinical notes; an accountant needs billing visibility but must never write a prescription. Coarse, role-as-a-flag systems (e.g., "is_admin: true/false") cannot represent this nuance, and as clinics grow, the cost of getting this wrong is a HIPAA/DPDP compliance violation, not just a UX annoyance.

### 3. Business value

Enterprise hospital chains will not sign a contract without granular, auditable access control. RBAC is also a primary driver of perceived professionalism in sales demos — a prospective customer judges product maturity heavily on whether role separation feels real or cosmetic.

### 4. User value

Every staff member sees exactly the tools and data relevant to their job, with no decision fatigue from irrelevant features, and every clinic Owner can configure access with confidence that a receptionist cannot accidentally (or maliciously) view or alter clinical records.

### 5. Goals

- Ship 10 built-in roles covering the common staffing patterns of Indian clinics on day one.
- Support custom roles composed from a granular permission catalog for organizations with non-standard staffing structures.
- Resolve every permission check in under 50ms via a cached evaluation path.
- Architecturally support future ABAC (attribute-based rules, e.g., "doctor can only view their own assigned patients") without requiring a rebuild of the core permission model.

### 6. Non-goals

- This module does not define UI/UX for permission configuration screens — that is a Design deliverable referencing this PRD's data model.
- This module does not define audit log storage/retrieval mechanics — see `17_Admin.md`.
- This module does not implement the OPA policy engine for ABAC in Phase 1 — that is a Future Consideration.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Security/Compliance | RBAC correctness is the primary control for HIPAA/DPDP access requirements |
| Enterprise Sales | Granular permissions are a stated requirement in most hospital chain RFPs |
| Engineering | Permission evaluation is on the hot path of nearly every API request — performance-critical |
| Customer Success | Misconfigured permissions are a top-3 support escalation category for any access-controlled SaaS |

### 8. Primary users

Clinic Owners and Admins who assign roles and configure custom roles. Every staff member operates under the permission boundaries this module enforces, whether or not they ever directly interact with RBAC configuration screens.

### 9. Secondary users

None directly — but every module in this PRD set is a secondary stakeholder, since every module's permission table (each module PRD has one) is enforced by this module's evaluation engine.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `04_Membership.md` | Permission checks resolve against a member's assigned role |
| `03_Workspace.md` | Resource-level scope checks reference branch/department assignment |

| Depended on by | Reason |
|---|---|
| Every other module (06–18) | Every resource action in every module is gated by this module's permission check |

### 11. Business rules

- **RBAC-RULE-01:** The 10 built-in roles (Owner, Super Admin, Admin, Doctor, Receptionist, Nurse, Lab Technician, Pharmacist, Accountant, Viewer) cannot be deleted or have their core permission set reduced below a platform-defined minimum, though organizations may *extend* a built-in role's permissions via individual-level overrides on specific members.
- **RBAC-RULE-02:** Permission checks resolve in a fixed precedence order: Owner bypass → explicit member-level deny → explicit member-level allow → role-level permission → branch/department scope check → default deny. This order is immutable and applies identically across every module.
- **RBAC-RULE-03:** A permission is named using the convention `{resource}:{action}` or `{resource}:{action}:{scope}` (e.g., `patients:view`, `patients:view:own`). The `:own` scope qualifier restricts the grant to resources where the member is the assigned owner/creator (e.g., a Doctor's `:own` patients are those where they are the assigned treating doctor).
- **RBAC-RULE-04:** Custom roles must be composed entirely from the existing platform permission catalog — an organization cannot invent a new permission string that the platform does not recognize and enforce.
- **RBAC-RULE-05:** A custom role's permission set can be edited after creation; changes take effect for all members holding that role within seconds (cache invalidation), not requiring re-invitation or re-login.
- **RBAC-RULE-06:** Deleting a custom role that is currently assigned to one or more members is blocked until those members are reassigned to a different role.
- **RBAC-RULE-07:** Resource-level scoping (branch/department) is evaluated as an AND condition with role permission — a Doctor role with `patients:view` granted, scoped to Branch A only, can view patients only in the context of Branch A, never organization-wide, regardless of the role's nominal permission.
- **RBAC-RULE-08:** The default state for any permission not explicitly granted is deny. There is no implicit grant by omission anywhere in the system.

### 12. Built-in role reference

| Role | Summary of access | Typical user |
|---|---|---|
| Owner | All permissions, all scopes, unconditionally. Cannot be scope-restricted. | Clinic founder |
| Super Admin | All permissions except organization deletion and billing/subscription management | Delegated full administrator |
| Admin | Manage members, roles, settings; full access to all operational modules | Practice manager |
| Doctor | Full EMR/prescription access (own patients by default, organization-wide if explicitly granted); appointment management | Treating physician |
| Receptionist | Appointment booking, patient registration (demographics only, no clinical access), queue management | Front desk staff |
| Nurse | Vitals entry, nursing notes, IPD observations; no prescription-write access | Clinical support staff |
| Lab Technician | Lab order management, result entry; no EMR or billing access outside lab context | Lab staff |
| Pharmacist | Inventory management, drug dispense, pharmacy billing; read-only prescription access for dispense verification | Pharmacy staff |
| Accountant | Billing, receipts, financial reports; explicitly no clinical data access of any kind | Finance staff |
| Viewer | Read-only access across explicitly assigned modules; cannot create, update, or delete anything | Auditor, consultant, trainee |

### 13. User stories

**RBAC-001**
As a clinic Owner,
I want to assign the built-in "Receptionist" role to a new front-desk hire,
So that they can manage appointments without any ability to view clinical notes.

*Acceptance Criteria*
- Given I assign the Receptionist role, When that staff member logs in, Then they see the Appointments and Patient Registration modules but the EMR/Prescriptions module is entirely absent from their navigation, not merely greyed out.
- Given the Receptionist attempts to access a prescription via direct URL/API, When the request is evaluated, Then it is denied with `403 Forbidden`.

**RBAC-002**
As a hospital Admin with a non-standard staffing structure,
I want to create a custom "Senior Nurse" role with elevated permissions beyond the standard Nurse role,
So that it matches our actual internal hierarchy.

*Acceptance Criteria*
- Given I create a custom role and select permissions from the platform catalog (e.g., Nurse's base set plus `lab_orders:create`), When I save it, Then it appears in the role list as a distinct, assignable role.
- Given I assign this custom role to a staff member, When they log in, Then their available actions reflect exactly the selected permission set, no more, no less.

**RBAC-003**
As a clinic Owner,
I want a Doctor's default access to be limited to their own assigned patients, not the entire clinic's patient base,
So that in a multi-doctor clinic, doctors maintain appropriate clinical boundaries by default.

*Acceptance Criteria*
- Given a Doctor role has `patients:view:own` (the default), When that doctor views the patient list, Then they see only patients where they are the assigned treating doctor.
- Given the Owner explicitly upgrades a specific Doctor's permission to `patients:view` (organization-wide), When that doctor views the patient list, Then they see all patients in the organization.

**RBAC-004**
As a Security/Compliance stakeholder,
I want every permission check to be deterministic and independently testable,
So that I can certify the access control system for HIPAA/DPDP audit purposes.

*Acceptance Criteria*
- Given identical role, scope, and resource state inputs, When the permission check is run any number of times, Then it returns an identical result every time (no randomness, no race-dependent outcome).
- Given an auditor requests a permission-decision trace for a specific historical action, When the audit log is queried, Then it shows the exact rule (owner-bypass / explicit-deny / explicit-allow / role-grant / scope-check / default-deny) that determined the outcome.

### 14. Edge cases

| Edge case | Expected behavior |
|---|---|
| A member holds a custom role that references a permission string later deprecated by a platform update | Deprecated permissions are never silently removed from existing custom roles; they become inert (no-op, granting nothing) and are flagged in the role editor UI for the Admin to clean up. |
| Two custom roles with overlapping but not identical permission sets both assigned to different members trying to perform the same action | Each member's check evaluates independently against their own assigned role; no cross-role interaction occurs. |
| Owner attempts to scope-restrict themselves to a single branch | Disallowed — per RBAC-RULE-07's note, Owner role cannot be scope-restricted, by design, since Owner must always retain full organizational oversight. |
| A member is simultaneously granted an explicit individual-level allow AND an explicit individual-level deny for the exact same permission string | Deny always wins — RBAC-RULE-02's precedence order resolves deny before allow at the same precedence tier; this is the single most security-conservative resolution and is intentional. |
| Permission cache (Redis) is unavailable | System fails closed, not open — if the permission cache cannot be read, the request is treated as denied and a fresh evaluation is attempted directly against the database as fallback, never silently granting access due to cache absence. |
| A custom role is deleted while a member holding it has an active, unexpired access token | Per MEM-RULE-07, the permission cache is invalidated immediately; the member's next request re-evaluates and, finding no valid role, is denied — they are not retroactively granted Owner/default access. |

### 15. Permissions

This module is, itself, the permissions system — its own meta-permissions govern who can configure RBAC:

| Action | Owner | Admin | Other roles |
|---|---|---|---|
| Assign built-in role to a member | Yes | Yes (cannot assign Owner; cannot assign Admin without being Owner — see `04_Membership.md` Open Questions) | No |
| Create custom role | Yes | Yes | No |
| Edit custom role permission set | Yes | Yes | No |
| Delete custom role | Yes | Yes (only if unassigned) | No |
| Grant individual-level permission override | Yes | Yes | No |
| View permission audit trace | Yes | Yes | No |

### 16. Validation

| Field | Validation rule |
|---|---|
| Custom role name | 2–50 characters, unique within the organization |
| Permission strings in custom role | Must exactly match an entry in the platform's published permission catalog; unrecognized strings are rejected at save time |
| Individual override target | Must be an active membership within the organization; cannot create overrides for invited-but-not-yet-active members |

### 17. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Role assigned/changed | In-app | The affected member |
| Custom role deleted (forcing reassignment) | In-app | Admins, affected members prompted to confirm new role |
| Individual permission override granted | In-app (subtle, not alarming) | The affected member |

### 18. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `rbac.role_assigned` | role_slug, is_custom | Role distribution tracking |
| `rbac.custom_role_created` | permission_count | Customization adoption |
| `rbac.permission_denied` | resource, action, role | Security monitoring, UX friction signal |
| `rbac.override_granted` | permission, granted_by_role | Privilege escalation auditing |

### 19. Success metrics

| Metric | Target |
|---|---|
| Permission check P99 latency | ≤ 50ms |
| % of organizations using only built-in roles (no custom roles needed) | Track as a usability signal — high % indicates built-in roles cover most cases well, not a target to maximize or minimize |
| `permission_denied` events resulting in a support ticket | ≤ 0.5% of all denial events |
| RBAC-related security incidents | 0 per quarter |

### 20. Failure states

| Failure | System response |
|---|---|
| Permission evaluation service times out | Request fails closed (denied), with a generic `503` rather than exposing internal evaluation logic in the error response. |

### 21. Future considerations

- ABAC via Open Policy Agent (OPA) for attribute-based rules beyond static role/scope (e.g., "Doctor can view patient only if patient has an appointment with this doctor within the last 90 days") — the permission check interface (`can(user, action, resource)`) is designed to remain stable while the implementation evolves to consult OPA policies in Phase 3.
- Time-bound permission grants (e.g., temporary elevated access for a 1-day audit).
- Permission templates marketplace — organizations sharing/importing custom role configurations (linked to `18_Marketplace.md`).

### 22. Open questions

| Question | Owner | Status |
|---|---|---|
| Should Viewer role have a per-module toggle (e.g., "Viewer for Billing only" vs "Viewer for everything"), or should that always require a custom role? | Product | Open — recommend per-module Viewer toggle ships as a built-in role configuration option, not requiring full custom role creation |

### 23. Out of scope

- The audit log storage and query interface itself — see `17_Admin.md`
- UI/UX design for the role configuration screens

---

*Module PRD 05 of 22. Cross-references: `03_Workspace.md`, `04_Membership.md`, `17_Admin.md`, and the permissions section of every module PRD 06–18.*
