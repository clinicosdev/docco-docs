# Docco — Product Requirements Document
## 16. Settings

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Platform Team
**Requirement ID prefix:** `SET`

---

### 1. Purpose

This module governs the organization-level configuration surface: branding, specialty presets, working hours, service catalog, notification defaults, SSO configuration, and other settings that are referenced throughout the other module PRDs but consolidated here as a single coherent settings experience and data model.

### 2. Problem

Configuration scattered across many disconnected screens (one for billing settings, another for branding, another for working hours) creates a confusing setup experience precisely when a new clinic is forming their first impression of the product during onboarding. A unified settings architecture, even if surfaced as logically separated sections in the UI, must share a consistent data model and permission pattern.

### 3. Business value

Settings completeness correlates strongly with activation — an organization that has configured branding, working hours, and service catalog is meaningfully more committed and more likely to convert from trial to paid than one that has not touched settings beyond the bare minimum required at sign-up.

### 4. User value

A clinic Owner or Admin can find and adjust any organization-level configuration in one predictable place, with sensible defaults reducing the number of settings that must be touched before the clinic is fully operational.

### 5. Goals

- Provide a single, organized settings home covering: General (name, branding, contact), Branches/Departments (links to `03_Workspace.md`), Working Hours, Service Catalog (referenced by `07_Appointments.md` and `09_Billing.md`), Notification Preferences (organization defaults, referenced by `15_Notifications.md`), Security (MFA enforcement, SSO config, referenced by `01_Authentication.md`), and Billing/Subscription (referenced by `02_Organization.md`).
- Ensure every setting has a sensible, documented default so an organization is fully functional without ever opening the Settings area.
- Provide a setting change audit trail consistent with the platform's general audit logging requirements.

### 6. Non-goals

- This module does not redefine the underlying data/business rules already specified by the modules that own each setting category (e.g., branch creation logic remains owned by `03_Workspace.md`) — this module defines the unified access pattern and surfaces those settings coherently.
- This module does not define individual user-level preferences (notification channel preference, language preference) — those are specified within the relevant module (`15_Notifications.md` for notification preferences).

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Customer Success | Settings completeness is a leading activation indicator used in onboarding playbooks |
| Design | Settings is a high-traffic surface requiring careful information architecture across many module-owned configuration areas |
| Engineering | Must ensure settings changes correctly propagate (cache invalidation) to the modules that consume them |

### 8. Primary users

Clinic Owners and Admins.

### 9. Secondary users

None — settings is an administrative surface, not patient or general-staff-facing.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `02_Organization.md` | Organization-level settings are scoped to the organization entity |
| `05_RBAC.md` | Settings access is permission-gated |

| Depended on by | Reason |
|---|---|
| `03_Workspace.md`, `07_Appointments.md`, `09_Billing.md`, `12_WhatsApp.md`, `15_Notifications.md`, `01_Authentication.md` | Each of these modules reads organization-level configuration values that this module's UI/API surfaces |

### 11. Business rules

- **SET-RULE-01:** Every setting has a platform-defined default value applied at organization creation; no setting is ever in a null/unconfigured state that causes undefined behavior in a consuming module.
- **SET-RULE-02:** Settings changes take effect immediately upon save — there is no separate "publish" or "deploy" step, consistent with the platform's general principle of immediate, predictable state changes.
- **SET-RULE-03:** Every settings change is recorded in the organization's audit log with the prior value, new value, changing user, and timestamp, consistent with the platform's general audit requirements (per Architecture Spec Section 13).
- **SET-RULE-04:** Settings that have legal/compliance implications (e.g., GST registration details, SSO enforcement) are restricted to Owner-only modification, distinct from the broader Owner+Admin access pattern that applies to most settings.
- **SET-RULE-05:** The service catalog (used by Appointments and Billing) supports per-branch override of a globally-defined service's price, allowing an organization with branches in different cities to reflect local pricing without duplicating the entire catalog per branch.

### 12. User stories

**SET-001**
As a new clinic Owner during onboarding,
I want sensible defaults applied automatically so I don't have to configure dozens of settings before I can use the product,
So that I can start seeing patients on day one.

*Acceptance Criteria*
- Given I complete organization creation (per `02_Organization.md`), When I land on the dashboard, Then the organization is fully functional for booking appointments and writing prescriptions without visiting the Settings area at all.

**SET-002**
As a clinic Admin,
I want to configure my service catalog with prices and GST rates,
So that billing and appointment booking correctly reflect what we charge.

*Acceptance Criteria*
- Given I add a new service (e.g., "Consultation - General") with a price and GST rate, When it is saved, Then it becomes immediately available for selection in both appointment booking and billing.
- Given I have multiple branches, When I set a branch-specific price override for a service, Then billing at that branch uses the override while other branches continue using the global price.

**SET-003**
As a Compliance stakeholder reviewing a clinic's configuration history,
I want to see exactly what settings changed, when, and by whom,
So that I can investigate any configuration-related incident.

*Acceptance Criteria*
- Given a setting was changed last month, When I query the audit log for that organization, Then I see the prior value, new value, the changing user's identity, and timestamp.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| Admin attempts to modify a setting restricted to Owner-only (e.g., SSO enforcement) | Blocked with a clear `403` and explanatory message, not a generic permission error, since the distinction between "no access" and "Owner-only" is meaningful for the Admin to understand. |
| A service is deleted from the catalog but has historical appointments/receipts referencing it | The service record is soft-deleted (deactivated, not removed) so historical references remain valid and display correctly; it simply becomes unavailable for new selection. |
| Working hours are configured with a close time before the open time (data entry error) | Rejected at validation with a clear error, not silently accepted as an overnight shift unless an explicit "overnight" toggle is used for genuine 24-hour/overnight clinic configurations. |

### 14. Permissions

| Action | Owner | Admin | Others |
|---|---|---|---|
| View settings | Yes | Yes | No |
| Modify general settings (branding, contact, working hours, service catalog) | Yes | Yes | No |
| Modify Owner-restricted settings (SSO, GST registration, subscription) | Yes | No | No |
| View settings audit log | Yes | Yes | No |

### 15. Validation

Validation rules for each setting category are defined within their owning module's PRD (e.g., branding validation in `02_Organization.md`, GST rate validation in `09_Billing.md`); this module enforces no additional validation beyond ensuring the correct owning module's rules are applied consistently regardless of which settings entry point the user accessed.

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Owner-restricted setting changed | Email | All Owners (security-relevant, always notified regardless of who has notification preferences configured otherwise) |
| Service catalog updated | In-app | Staff who use appointment booking/billing (informational, low priority) |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `settings.viewed` | section | Understanding which settings areas get attention |
| `settings.changed` | section, field | Configuration behavior and activation tracking |
| `settings.service_catalog_item_added` | — | Catalog completeness as an activation signal |

### 18. Success metrics

| Metric | Target |
|---|---|
| % of organizations with a configured service catalog by day 7 of trial | ≥ 70% |
| % of organizations with branding configured (logo, bot name) by day 14 | ≥ 50% |
| Settings-related support tickets | ≤ 2% of monthly active organizations |

### 19. Failure states

| Failure | System response |
|---|---|
| A settings change fails to propagate to a consuming module's cache (e.g., updated service price not reflected immediately in billing) | Settings changes invalidate relevant caches synchronously as part of the save transaction, per the platform's general cache invalidation rules (Architecture Spec Section 14); any failure to invalidate is treated as a save failure requiring retry, not a silent partial success. |

### 20. Future considerations

- Settings templates/presets shareable across an organization's multiple branches or even across organizations within a future "Group" entity (per `03_Workspace.md` Future Considerations).
- Settings change approval workflow for high-governance enterprise organizations (a proposed change requires a second Admin's sign-off before taking effect).

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| Should there be a "settings completeness" onboarding checklist surfaced prominently during trial, given its correlation with conversion? | Product + Customer Success | Open — strong recommendation to build this, pending Design input on presentation |

### 22. Out of scope

- The detailed business rules of each individual setting category — owned by the relevant module PRD as cross-referenced throughout this document

---

*Module PRD 16 of 22. Cross-references: `02_Organization.md`, `03_Workspace.md`, `05_RBAC.md`, `07_Appointments.md`, `09_Billing.md`, `12_WhatsApp.md`, `15_Notifications.md`.*
