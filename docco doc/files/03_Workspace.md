# Docco — Product Requirements Document
## 03. Workspace

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Platform Team
**Requirement ID prefix:** `WS`

---

### 1. Purpose

A Workspace in Docco refers to the operational structure within an Organization: its Branches (physical locations) and Departments (functional units within a branch, e.g., OPD, Pharmacy, Lab). This module governs how a single organization scales from one location to many, and how staff and resources are scoped within that structure.

### 2. Problem

Most clinic software is designed around a single physical location. The moment a clinic opens a second branch, or a hospital wants to separate OPD from IPD from Pharmacy as distinct operational units with different staff and queues, single-location software breaks down — typically requiring a second, disconnected account. Docco must support a polyclinic with five branches and a solo practitioner with one branch using the identical data model.

### 3. Business value

Workspace structure is the primary lever for expansion revenue — a clinic that starts with one branch and grows to three branches stays on Docco and increases their subscription tier, rather than churning to find multi-location software elsewhere.

### 4. User value

A clinic administrator can add a new physical branch in minutes, assign staff and doctors to one or more branches, and have appointments, queues, and inventory correctly scoped per location — without the patient master record, billing configuration, or organization identity splitting apart.

### 5. Goals

- Support unlimited branches per organization (commercially gated by subscription plan, not architecturally limited).
- Support department-level scoping within a branch for OPD, IPD, Lab, Pharmacy, and custom departments.
- Allow a single staff member to be scoped to one, several, or all branches/departments within their organization.
- Keep the patient master record and core billing configuration shared across all branches of one organization by default.

### 6. Non-goals

- This module does not define role/permission logic at the branch level in detail — that is `05_RBAC.md`'s responsibility; this module defines the scoping structure that RBAC operates on.
- This module does not define appointment scheduling logic — see `07_Appointments.md`.
- This module does not define inter-organization data sharing (e.g., a hospital chain spanning multiple legally distinct organizations) — tracked as a future consideration.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Customer Success | Branch setup correctness during onboarding for multi-location clinics |
| Sales | Branch count is a key qualifier for plan tier recommendation |
| Engineering | Workspace structure underlies queue, appointment, and inventory scoping logic |

### 8. Primary users

Clinic Owners and Admins who configure branches and departments. Doctors, nurses, receptionists, pharmacists, and lab technicians who are assigned to and operate within a specific branch/department scope.

### 9. Secondary users

None — workspace structure is an internal operational concern not directly visible to patients.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `02_Organization.md` | A branch always belongs to exactly one organization |
| `01_Authentication.md` | Branch configuration requires an authenticated, authorized user |

| Depended on by | Reason |
|---|---|
| `04_Membership.md` | Membership records carry branch/department scope assignments |
| `05_RBAC.md` | Permission checks evaluate branch/department scope |
| `07_Appointments.md` | Appointments and queues are scoped to a branch |
| `10_Inventory.md` | Stock levels are tracked per branch (pharmacy) |
| `11_Lab.md` | Lab orders and results are scoped to a branch/department |

### 11. Business rules

- **WS-RULE-01:** Every organization has exactly one branch at creation, automatically named "Main," which cannot be deleted (only renamed) unless additional branches exist, at which point any branch including the original can be deactivated.
- **WS-RULE-02:** A branch cannot be permanently deleted if it has any associated historical records (appointments, prescriptions, receipts). It can only be deactivated (soft-deleted), preserving historical data access.
- **WS-RULE-03:** Departments are organization-defined within a branch; the platform provides default department templates (OPD, IPD, Pharmacy, Lab, Radiology) which can be used as-is, renamed, or supplemented with custom departments.
- **WS-RULE-04:** A patient record is never scoped to a single branch — the patient master is organization-wide. A patient's *visit history* shows which branch each visit occurred at, but registering at one branch makes the patient immediately visible (per RBAC permissions) at all branches of that organization.
- **WS-RULE-05:** Inventory (pharmacy stock) is branch-scoped by default — Branch A's stock levels are independent of Branch B's. Cross-branch stock transfer is a deliberate, audited action, not automatic.
- **WS-RULE-06:** Deactivating a branch immediately blocks new appointment creation at that branch but does not cancel existing future appointments — those must be explicitly rescheduled or cancelled by staff as a separate action.
- **WS-RULE-07:** A staff member with no explicit branch assignment in their membership record defaults to "all branches" scope (i.e., empty branch list means unrestricted, not restricted-to-none). This is a deliberate default to avoid accidentally locking out staff during initial setup.

### 12. User stories

**WS-001**
As a clinic Owner opening a second physical location,
I want to add a new branch with its own address and operating hours,
So that I can manage appointments and staff separately for each location while keeping one unified patient base.

*Acceptance Criteria*
- Given I am an Owner or Admin, When I create a new branch with name, address, and operating hours, Then the branch is immediately available for staff assignment and appointment scheduling.
- Given I create a second branch, When I view the patient list, Then all existing patients remain visible and bookable at the new branch without re-registration.

**WS-002**
As a hospital administrator setting up a multi-department facility,
I want to define OPD, IPD, Lab, and Pharmacy as distinct departments within one branch,
So that staff and queues are correctly separated by function.

*Acceptance Criteria*
- Given I am within a branch's settings, When I add a department using a built-in template (e.g., "Lab"), Then the department is created with sensible default configuration (e.g., Lab gets lab-order-related permission defaults).
- Given I create a custom department not in the template list, When I name it and save, Then it behaves identically to a templated department for all scoping purposes.

**WS-003**
As an Admin assigning a new pharmacist,
I want to scope their access to only the Pharmacy department at one specific branch,
So that they cannot view or act on clinical or other-branch data outside their role.

*Acceptance Criteria*
- Given I am inviting or editing a member, When I assign branch="Branch A" and department="Pharmacy", Then that member's session and permission checks are restricted to Branch A's Pharmacy department only.
- Given that pharmacist attempts to access Branch B's inventory via direct API call, When the request is evaluated, Then it is denied with `403 Forbidden` regardless of their role-level permissions, because branch scope check fails.

**WS-004**
As a clinic Owner consolidating operations,
I want to deactivate a branch that is closing,
So that no new activity occurs there while historical records remain accessible for compliance and reference.

*Acceptance Criteria*
- Given I deactivate a branch, When staff attempt to create a new appointment at that branch, Then they receive a clear error directing them to an active branch.
- Given the branch is deactivated, When I view historical reports including that branch's data, Then all historical data remains fully accessible and unaffected.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| Last remaining active branch is deactivated | Blocked — an organization must always have at least one active branch. Action is rejected with a clear error. |
| Staff member assigned to a branch that is later deactivated | Their membership scope reference remains intact (not deleted) but grants no effective access since the branch itself is inactive; on reactivation, their original scope is restored automatically. |
| Patient registered at Branch A is checked in for an appointment at Branch B on the same day | Allowed — this is a valid real-world scenario (e.g., patient referred between departments/locations); the patient record and history remain unified. |
| Two branches in the same organization are given identical names | Allowed at the data layer (name is not unique) but the UI surfaces a non-blocking warning to reduce staff confusion, since identical names create operational risk. |
| Department template is updated by Docco platform (e.g., new default permission set for "Lab") after an organization has already customized their Lab department | Existing customized departments are never silently overwritten by template updates; template changes only affect newly created departments. |
| Inventory transfer requested between two branches that belong to different organizations (data entry error) | Hard-blocked at the data layer — branch IDs from different tenant schemas cannot reference each other; request fails validation before reaching business logic. |

### 14. Permissions

| Action | Owner | Admin | Other roles |
|---|---|---|---|
| Create branch | Yes | Yes | No |
| Edit branch details | Yes | Yes | No |
| Deactivate branch | Yes | Yes | No |
| Create/edit department | Yes | Yes | No |
| Assign staff to branch/department | Yes | Yes (within their own scope) | No |
| View branch list | Yes | Yes | Yes (read-only, scoped to assigned branches) |

### 15. Validation

| Field | Validation rule |
|---|---|
| Branch name | 2–100 characters, unique recommended but not enforced (see edge case above) |
| Branch address | Free text, max 500 characters; structured address fields (city, state, pincode) recommended in UI but not hard-required at data layer to avoid blocking quick setup |
| Operating hours | Per-day-of-week open/close time pairs; close time must be after open time; supports split shifts (e.g., 9am–1pm, 5pm–9pm) |
| Department name | 2–50 characters |

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Branch created | In-app | Owner, Admins |
| Branch deactivated | In-app + email | Owner, Admins, staff assigned to that branch |
| Staff branch assignment changed | In-app | The affected staff member |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `workspace.branch_created` | branch_count_after | Multi-location adoption tracking |
| `workspace.branch_deactivated` | branch_age_days | Churn/consolidation signal |
| `workspace.department_created` | template_used (boolean), department_type | Configuration depth tracking |
| `workspace.staff_scoped` | branch_count, department_count | Permission complexity tracking |

### 18. Success metrics

| Metric | Target |
|---|---|
| % of organizations with 2+ branches by month 12 | ≥ 8% (expansion indicator) |
| Median time to add a second branch | ≤ 5 minutes |
| Branch deactivation followed by reactivation within 30 days (indicates accidental deactivation) | ≤ 1% of deactivations |

### 19. Failure states

| Failure | System response |
|---|---|
| Branch creation succeeds but default department provisioning fails partway | Transaction rolled back entirely; branch and any partial departments are not left in an inconsistent state. |

### 20. Future considerations

- Cross-organization branch grouping for hospital chains where each location is a legally distinct entity (different GST registration) but needs unified patient search — this would require a new "Group" entity above Organization, not a Workspace redesign.
- Branch-level subscription add-ons (e.g., a branch can opt into Lab module independently of the organization default).
- Geofencing/location-based automatic branch suggestion for staff check-in.

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| Should patient master truly always be organization-wide, or should enterprise customers be able to opt into branch-isolated patient records (e.g., for legally separate diagnostic centers under one corporate umbrella)? | Product + Enterprise Sales | Open — current default is organization-wide; revisit if enterprise deals require isolation |

### 22. Out of scope

- Staff scheduling/shift management beyond branch operating hours (tracked as a future module, not yet scoped)
- Branch-level financial reporting detail — see `14_Analytics.md`

---

*Module PRD 03 of 22. Cross-references: `02_Organization.md`, `04_Membership.md`, `05_RBAC.md`, `07_Appointments.md`, `10_Inventory.md`, `11_Lab.md`.*
