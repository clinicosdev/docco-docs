# Docco — Product Requirements Document
## 04. Membership

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Platform Team
**Requirement ID prefix:** `MEM`

---

### 1. Purpose

Membership is the relationship entity connecting a global User identity to an Organization. It carries the role, scope (branches/departments), status, and history of that relationship. This module governs how staff are invited, join, are scoped, and are eventually removed from an organization.

### 2. Problem

A user's relationship to a clinic changes over time — they join, their role changes, they may take leave, they may leave permanently, they may work at two clinics simultaneously. Storing a role directly on the user record cannot represent any of this. Membership must exist as its own entity so that identity (who someone is) and authorization context (what they can do, where) are cleanly separated and independently evolvable.

### 3. Business value

Per-seat billing (a likely future pricing lever) depends entirely on accurate membership counting. Membership status also drives the most common Customer Success workflow: onboarding a new clinic's full staff roster in the first week of trial, which is the strongest predictor of trial-to-paid conversion.

### 4. User value

A staff member can be invited to join a clinic, accept on their own time, and immediately know what they're being asked to do (their role) before they commit. A clinic Admin can see exactly who has access, in what capacity, and revoke that access instantly if needed.

### 5. Goals

- Provide an invitation flow via email or phone that does not require the inviter to know whether the invitee already has a Docco account.
- Support a single user holding independent memberships (different roles) across multiple organizations.
- Make membership status (invited, active, suspended, removed) the single source of truth for access — no parallel access-control mechanism.
- Provide full visibility to Admins of all current and historical memberships in their organization.

### 6. Non-goals

- This module does not define what a role actually grants — see `05_RBAC.md`.
- This module does not define organization creation — see `02_Organization.md`.
- This module does not define branch/department structure — see `03_Workspace.md`, though membership records reference that structure for scoping.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Customer Success | Staff onboarding completion is a leading indicator of successful clinic activation |
| Sales | Seat count informs plan recommendations and expansion conversations |
| Engineering | Membership is the central join table referenced by nearly every permission check |

### 8. Primary users

Clinic Owners and Admins who invite, manage, and remove staff. All staff members who accept invitations and operate under their assigned membership.

### 9. Secondary users

None directly, though patients are indirectly affected — e.g., a removed doctor's future appointments must be handled gracefully (see Edge Cases).

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `01_Authentication.md` | A membership links to a user_id established by Authentication |
| `02_Organization.md` | A membership always belongs to exactly one organization |
| `03_Workspace.md` | Membership scope references branches/departments |

| Depended on by | Reason |
|---|---|
| `05_RBAC.md` | Permission checks resolve against the active membership's role |
| `07_Appointments.md` | Doctor/staff assignment on appointments references membership |
| `14_Analytics.md` | Staff performance reporting is membership-scoped |

### 11. Business rules

- **MEM-RULE-01:** A membership is uniquely identified by the combination of `user_id` and `org_id` — a user cannot have two simultaneous active memberships in the same organization.
- **MEM-RULE-02:** A membership begins in `invited` status and transitions to `active` only when the invitee explicitly accepts. No membership is ever auto-activated without explicit user action.
- **MEM-RULE-03:** An invitation link expires 7 days after issuance. An expired, unaccepted invitation can be resent by an Admin, which generates a new token and resets the 7-day window — it does not extend the old token.
- **MEM-RULE-04:** Only one pending invitation can exist at a time for a given email/phone + organization combination. Sending a new invite to the same contact while one is pending replaces the prior invite rather than creating a duplicate.
- **MEM-RULE-05:** Removing a member (status → `removed`) immediately revokes all active sessions for that user within that organization's context. It does not delete the historical membership record — historical attribution (e.g., "Dr. Sharma created this prescription") must remain intact permanently.
- **MEM-RULE-06:** A member can voluntarily leave an organization themselves, except the Owner, who must transfer ownership first (per `ORG-RULE-01`).
- **MEM-RULE-07:** Changing a member's role takes effect immediately for new requests but does not retroactively invalidate an already-issued access token until its natural 15-minute expiry — the permission cache (Redis) is invalidated immediately, so even an unexpired token's *effective* permissions update within seconds via the cache layer, not the full 15-minute window.
- **MEM-RULE-08:** A suspended membership (temporary, distinct from removed) blocks login to that specific organization while preserving the membership record and historical scope for straightforward reactivation.
- **MEM-RULE-09:** An organization can have at most one Owner membership at any time; assigning a new Owner via ownership transfer atomically demotes the previous Owner to Admin in the same transaction.

### 12. User stories

**MEM-001**
As a clinic Admin onboarding a new receptionist,
I want to invite them by phone number,
So that they can join even if they don't have an email address.

*Acceptance Criteria*
- Given I enter a phone number and select a role, When I send the invitation, Then a WhatsApp/SMS message with a join link is sent to that number within 1 minute.
- Given the invitee does not yet have a Docco account, When they click the link, Then they are guided through account creation and the invitation is auto-accepted upon completion.
- Given the invitee already has a Docco account under that phone number, When they click the link, Then they are prompted to log in (if not already) and the invitation is accepted to their existing account.

**MEM-002**
As a clinic Owner,
I want to see a list of all current staff with their roles and status,
So that I can audit who has access to my clinic.

*Acceptance Criteria*
- Given I am an Owner or Admin, When I view the Members page, Then I see all memberships (active, invited, suspended) with name, role, branch/department scope, and last active date.
- Given an invitation is pending for more than 7 days without acceptance, When I view the list, Then it is visually flagged as "Expired" with a one-click resend action.

**MEM-003**
As a clinic Admin,
I want to immediately remove a staff member who has left the clinic,
So that they can no longer access any patient data.

*Acceptance Criteria*
- Given I remove a member, When the action completes, Then all of that member's active sessions in this organization are invalidated within 5 seconds.
- Given the removed member attempts to log in again, When they authenticate, Then their organization switcher no longer lists this organization.
- Given the removed member created prescriptions while active, When those prescriptions are viewed later, Then they still correctly display the original author's name (historical attribution is preserved).

**MEM-004**
As a doctor who works at two different clinics,
I want my role and access at each clinic to be completely independent,
So that being a Receptionist's colleague at one clinic doesn't imply any access at the other.

*Acceptance Criteria*
- Given I am Doctor at Organization A and have no membership at Organization B, When I attempt to access Organization B's data via any means, Then access is denied — there is no implicit relationship between my memberships.
- Given I am later invited to and join Organization B as a Receptionist, When I switch to that organization, Then my permissions reflect Receptionist, entirely independent of my Doctor role at Organization A.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| Invitee accepts an invitation, then the inviting Admin's own membership is removed before the invitee finishes onboarding | Invitation remains valid and is honored — invitation validity is tied to the invitation token, not the continued membership of the person who sent it. |
| Same person is invited twice by two different Admins simultaneously | Per MEM-RULE-04, the second invite replaces the first; both Admins see the same single pending invitation in the Members list to avoid confusion. |
| User accepts an invitation but their account is suspended at the platform level (per `01_Authentication.md`) before they can log in | Acceptance flow is blocked with an account-status error; the invitation token remains valid and unconsumed until the account issue is resolved. |
| Owner attempts to remove themselves | Blocked — see MEM-RULE-06, ownership transfer required first. |
| Last remaining Admin (no Owner distinction in a sub-edge case where Owner role itself was somehow vacated) attempts to leave | Blocked — an organization must always retain at least one Owner. |
| Invitation sent to an email/phone that is already an active member of the organization | Rejected at send-time with a clear error: "This person is already a member." |
| Member's role is changed while they are actively mid-session creating a prescription | The in-progress write completes under the permission set valid at the time the write was initiated; the *next* action is evaluated under the new role. This avoids data loss from yanking permissions mid-transaction. |
| Bulk invitation (CSV upload of 50 staff at once) contains duplicate rows | Duplicates within the same batch are deduplicated automatically before processing; the Admin sees a summary of "47 invited, 3 duplicates skipped." |

### 14. Permissions

| Action | Owner | Admin | Other roles |
|---|---|---|---|
| Invite new member | Yes | Yes | No |
| View member list | Yes | Yes | Yes (own profile only, unless granted `members:view` explicitly) |
| Change another member's role | Yes | Yes (cannot promote to Owner or Admin without Owner approval — see Open Questions) | No |
| Remove a member | Yes | Yes | No |
| Suspend a member | Yes | Yes | No |
| Transfer ownership | Yes | No | No |
| Resend/cancel pending invitation | Yes | Yes | No |
| Leave organization (self) | Yes, only after ownership transfer | Yes | Yes |

### 15. Validation

| Field | Validation rule |
|---|---|
| Invitee email | Standard email validation per `01_Authentication.md` |
| Invitee phone | Standard phone validation per `01_Authentication.md` |
| Role at invitation | Must be a valid role within the organization (built-in or custom, see `05_RBAC.md`); cannot directly invite someone as Owner — ownership is only transferable, never granted at invitation |
| Branch/department scope at invitation | Must reference existing, active branches/departments within the organization |

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Invitation sent | WhatsApp/SMS/Email (per invitee's provided contact) | Invitee |
| Invitation accepted | In-app + email | Inviting Admin, all Owners |
| Member role changed | In-app | The affected member |
| Member removed | Email | The removed member (confirmation of removal, not a punitive tone) |
| Member suspended | In-app | The affected member, Owners |
| Invitation expiring in 24 hours | Email | Invitee (if email provided) |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `membership.invite_sent` | role, channel (email/phone) | Onboarding funnel |
| `membership.invite_accepted` | time_to_accept_hours | Onboarding funnel conversion |
| `membership.invite_expired` | — | Onboarding friction signal |
| `membership.role_changed` | old_role, new_role | Org structure evolution tracking |
| `membership.removed` | tenure_days, reason (if captured) | Staff turnover signal |
| `membership.bulk_invite_used` | invite_count | Feature adoption |

### 18. Success metrics

| Metric | Target |
|---|---|
| Invitation acceptance rate | ≥ 70% |
| Median time from invite sent to accepted | ≤ 24 hours |
| % of organizations with 3+ active members by day 14 of trial | ≥ 40% (correlates strongly with conversion) |
| Invitation expiry rate (sent but never accepted within 7 days) | ≤ 20% |

### 19. Failure states

| Failure | System response |
|---|---|
| WhatsApp/SMS delivery fails for invitation | Automatic fallback to email if available; if no email on file, invitation remains pending with a visible "delivery failed" flag and manual resend option for the Admin. |
| Concurrent role-change requests for the same member from two Admins | Last-write-wins with optimistic locking (per Architecture Spec versioning strategy); the losing request receives a 409 and is prompted to refresh and retry. |

### 20. Future considerations

- Bulk CSV invitation upload (mentioned in edge cases as a planned capability, not yet built in Phase 1 — targeted for Phase 2).
- Time-bound memberships (e.g., locum doctor covering for 2 weeks with auto-expiry) — Phase 3.
- Membership approval workflows for organizations wanting two-person authorization before granting Admin role.

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| Should Admins be able to promote another member directly to Admin, or should that always require Owner approval? | Product | Open — current recommendation: Admins can promote to any role except Owner/Admin; only Owner can create new Admins, to prevent privilege escalation chains |
| Should there be a hard seat limit enforced at the membership layer tied to subscription plan, or is this purely a billing/commercial concern handled elsewhere? | Product + Finance | Open — recommend soft warning at UI layer, hard block only at billing renewal, to avoid mid-operations disruption |

### 22. Out of scope

- Role and permission definitions — see `05_RBAC.md`
- Staff performance analytics — see `14_Analytics.md`
- Shift scheduling — not yet scoped as a module

---

*Module PRD 04 of 22. Cross-references: `01_Authentication.md`, `02_Organization.md`, `03_Workspace.md`, `05_RBAC.md`.*
