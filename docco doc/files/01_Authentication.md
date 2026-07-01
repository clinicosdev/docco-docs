# Docco — Product Requirements Document
## 01. Authentication

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Platform Team
**Requirement ID prefix:** `AUTH`

---

### 1. Purpose

Authentication establishes a verified, durable, global identity for every person who uses Docco, independent of which organization(s) they belong to. It is the entry point to the platform and the foundation every other module depends on.

### 2. Problem

Doctors and staff in Indian clinics have inconsistent digital identity habits: some use Gmail, some have no email at all and operate entirely by phone number, some share devices with other staff. Existing clinic software in this market (Eka Care, Practo) over-indexes on OTP-only login, which is reliable but creates friction for users who want password-based or social login. A rigid single-method authentication system will exclude a meaningful share of the target market.

### 3. Business value

Authentication is the highest-leverage point of trust in the product. A breach or impersonation here compromises every downstream module — patient records, prescriptions, billing. Getting this right is a precondition for HIPAA/DPDP compliance claims that enterprise customers require before signing.

### 4. User value

A user can sign up and log in using whichever method is least friction for them (phone OTP for a receptionist with a feature phone email, Google for a doctor who already uses Gmail for everything), and once authenticated, move between every clinic they work at without re-entering credentials.

### 5. Goals

- Support email/password, Google OAuth, Apple Sign-In, and phone OTP as day-one authentication methods.
- Provide a single global identity per human, independent of organization membership.
- Support MFA for privileged roles.
- Architecturally support future enterprise SSO (SAML 2.0 / OIDC) without redesigning the identity model.

### 6. Non-goals

- This module does not define authorization (role/permission checks) — see `05_RBAC.md`.
- This module does not define organization creation flow — see `02_Organization.md`.
- This module does not implement biometric device-level authentication (e.g., fingerprint unlock of the Docco app) in Phase 1 — see Future Considerations.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Engineering (Platform team) | Implementation, token security, session management |
| Security/Compliance | DPDP/HIPAA alignment, audit requirements |
| Customer Success | Reduced support tickets for login failures |
| Sales (Enterprise) | SSO availability as a deal-closing requirement |

### 8. Primary users

All Docco users without exception — every doctor, receptionist, nurse, pharmacist, lab technician, accountant, and admin authenticates through this module before reaching any other part of the product.

### 9. Secondary users

Patients authenticate through a separate, simplified flow (phone OTP only, no password option) when accessing the Patient PHR portal — specified in this document as a distinct flow because the identity model is shared but the UX and risk profile differ.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| None (foundational module) | Authentication is the first module in the dependency chain |

| Depended on by | Reason |
|---|---|
| `02_Organization.md` | Org creation requires an authenticated user |
| `04_Membership.md` | Membership links a user_id from this module to an org |
| `05_RBAC.md` | Permission checks operate on the authenticated session |
| All other modules | Every API request requires a valid session from this module |

### 11. Business rules

- **AUTH-RULE-01:** A user is uniquely identified by either a verified email address or a verified phone number. At least one verified identifier is mandatory at all times; a user cannot remove their only verified identifier.
- **AUTH-RULE-02:** A single email address or phone number can be associated with only one user account. Attempting to register a duplicate identifier triggers the existing-account flow, not a new account.
- **AUTH-RULE-03:** Passwords must be minimum 10 characters, must not match the user's email/phone/name, and are checked against a breached-password list (Have I Been Pwned API or equivalent) at creation time.
- **AUTH-RULE-04:** An access token is valid for exactly 15 minutes from issuance. It cannot be extended; a new token must be issued via refresh.
- **AUTH-RULE-05:** A refresh token is valid for 30 days from last use (rolling expiry) and is invalidated immediately upon logout, password change, or detected compromise.
- **AUTH-RULE-06:** MFA is mandatory for any user holding the Owner or Super Admin role in any organization. MFA is optional, organization-configurable for all other roles.
- **AUTH-RULE-07:** A failed login attempt is rate-limited: 5 failed attempts within 15 minutes locks the account for 15 minutes and triggers a notification to the user's verified contact method.
- **AUTH-RULE-08:** A password reset invalidates all existing refresh tokens for that user, forcing re-login on all devices.
- **AUTH-RULE-09:** Phone OTP codes are 6 digits, valid for 5 minutes, single-use, and rate-limited to 3 requests per phone number per 10 minutes.
- **AUTH-RULE-10:** A user account that has zero organization memberships (never joined or removed from all) remains a valid identity but cannot access any clinical or business data — it can only access account settings and the join/create-organization flow.

### 12. User stories

**AUTH-001**
As a doctor setting up Docco for the first time,
I want to sign up using my Google account,
So that I don't need to remember another password.

*Acceptance Criteria*
- Given I am on the sign-up screen, When I select "Continue with Google" and complete the Google OAuth consent flow, Then a Docco account is created using my Google-verified email and I am redirected to the organization creation flow.
- Given my Google email already matches an existing Docco account, When I complete Google OAuth, Then I am logged into the existing account rather than a duplicate being created.

**AUTH-002**
As a receptionist without a smartphone email account,
I want to log in using my phone number and an OTP,
So that I can access the system without needing an email address.

*Acceptance Criteria*
- Given I enter a valid 10-digit Indian mobile number, When I request an OTP, Then a 6-digit code is sent via SMS within 30 seconds.
- Given I enter the correct OTP within 5 minutes, When I submit it, Then I am authenticated and issued access and refresh tokens.
- Given I enter an incorrect OTP 3 times, When I attempt a 4th time, Then I am blocked from further attempts for 10 minutes.

**AUTH-003**
As an Owner of a clinic organization,
I want to be required to set up MFA,
So that my account — which has full administrative and billing control — is protected against compromise.

*Acceptance Criteria*
- Given I am assigned the Owner role for the first time, When I next log in, Then I am blocked from accessing any data until MFA setup is completed.
- Given I scan the TOTP QR code and enter a valid 6-digit code, When I submit it, Then MFA is activated and I receive 10 single-use recovery codes.

**AUTH-004**
As a user who has forgotten my password,
I want to reset it via a secure link sent to my email,
So that I can regain access without contacting support.

*Acceptance Criteria*
- Given I submit my email on the "Forgot Password" screen, When the email matches a registered account, Then a reset link valid for 1 hour is sent.
- Given the email does not match any account, When I submit it, Then the system shows the same generic confirmation message (no account enumeration) and no email is sent.
- Given I complete the reset with a new valid password, When I submit it, Then all existing sessions across all devices are invalidated and I must log in again.

**AUTH-005**
As a user who belongs to two different clinics,
I want to switch between them without logging out and back in,
So that my workflow is not interrupted.

*Acceptance Criteria*
- Given I am logged in and a member of 2+ organizations, When I open the organization switcher, Then I see all organizations I belong to with my role in each.
- Given I select a different organization, When the switch completes, Then a new access token is issued scoped to the new organization and the UI reloads to that organization's context within 2 seconds.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| User attempts to sign up with an email that exists but was created via Google OAuth (no password set) | System detects existing account, prompts "This email is registered via Google. Continue with Google?" — does not create a duplicate or silently set a password. |
| User's phone number is reassigned by telecom carrier to a new person (common in India) | Not solvable purely at auth layer; mitigated by requiring email as secondary verified identifier for any Owner/Admin role. Flagged as a known risk, see Open Questions. |
| Refresh token is used after the user's account is suspended by platform admin | Refresh request is rejected with `ACCOUNT_SUSPENDED`; all sessions for that user are invalidated server-side immediately upon suspension, not lazily on next refresh. |
| User loses access to their MFA device | Recovery codes used; if recovery codes also lost, manual identity verification via Support required (defined in `17_Admin.md`). |
| Two devices request OTP for the same phone number within the rate limit window | Both share the same rate-limit counter; the third request within 10 minutes is rejected regardless of originating device. |
| User changes their email address | New email must be verified before becoming the primary identifier; old email remains valid for login until verification of new email completes. |
| Concurrent login on 6+ devices | No hard device limit in Phase 1; each device gets an independent refresh token. Session list and remote logout capability ships in Phase 2 (see Future Considerations). |
| User's organization is deleted while they have an active session | Access token remains valid until natural 15-minute expiry showing stale org data; refresh attempt after that returns `ORG_NOT_FOUND` for that tenant context, prompting org switcher. |
| Apple Sign-In user chooses "Hide My Email" (Apple relay address) | Relay email is accepted as the verified identifier; outbound transactional email is sent through the relay; user is warned during signup that some email-based recovery flows may be slower. |

### 14. Permissions

Authentication itself has no role-based permission gating — it is a precondition for permission checks, not subject to them. The following actions are scoped to the account owner only (no admin can perform these on behalf of another user without their explicit consent flow):

| Action | Who can perform |
|---|---|
| Change own password | Account owner only |
| Enable/disable own MFA | Account owner only (Owner/Super Admin roles cannot disable their own mandatory MFA) |
| View own active sessions | Account owner only |
| Revoke own session remotely | Account owner only |
| Force-logout a user (all sessions) | Platform Admin only, via `17_Admin.md`, with mandatory audit log entry |
| Suspend a user account | Platform Admin only |

### 15. Validation

| Field | Validation rule |
|---|---|
| Email | RFC 5322 format; MX record existence check at submission; max 254 characters |
| Phone | E.164 format; India-only (+91) in Phase 1; future international support tracked in Open Questions |
| Password | Min 10 chars, not in breached password list, not equal to email/phone/name (case-insensitive substring check) |
| OTP | Exactly 6 numeric digits |
| TOTP code | Exactly 6 numeric digits, validated against a 30-second rolling window with ±1 step tolerance for clock drift |

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| New device login | Email + push (if app installed) | Account owner |
| Password changed | Email | Account owner |
| MFA enabled/disabled | Email | Account owner |
| Failed login lockout triggered | SMS or email (whichever is verified) | Account owner |
| Password reset requested | Email (the reset link itself) | Account owner |
| Account suspended by platform admin | Email + SMS | Account owner |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `auth.signup_started` | method (email/google/apple/phone) | Funnel entry tracking |
| `auth.signup_completed` | method, time_to_complete_seconds | Conversion measurement |
| `auth.login_succeeded` | method, is_new_device | Usage and security monitoring |
| `auth.login_failed` | method, failure_reason | Security monitoring, support diagnosis |
| `auth.mfa_enabled` | method (totp/recovery) | Security posture tracking |
| `auth.mfa_challenge_failed` | attempt_count | Security monitoring |
| `auth.password_reset_requested` | — | Support load forecasting |
| `auth.session_revoked` | reason (user_initiated/admin/security) | Security monitoring |
| `auth.account_locked` | trigger (failed_attempts/admin_suspend) | Security monitoring |

### 18. Success metrics

| Metric | Target |
|---|---|
| Sign-up completion rate (started → completed) | ≥ 85% |
| Login success rate (excluding intentional failed-password tests) | ≥ 98% |
| Median time to complete OTP login | ≤ 20 seconds |
| MFA adoption among Owner/Super Admin (mandatory) | 100% |
| MFA adoption among other roles (optional) | ≥ 15% by FY2027 |
| Account takeover incidents | 0 per quarter |
| Password reset support tickets | ≤ 2% of monthly active users |

### 19. Failure states

| Failure | System response |
|---|---|
| SMS provider (Kaleyra/AWS SNS) outage | Fallback to secondary SMS provider within 30 seconds; if both fail, surface clear error directing user to email/Google login alternative. |
| Google OAuth service unavailable | Other login methods remain available; error message specifically names Google as unavailable rather than a generic failure. |
| Database unavailable during login | Return `503 Service Unavailable` with retry guidance; do not return ambiguous errors that could be mistaken for invalid credentials. |
| Token signing key rotation in progress | Both old and new keys accepted for validation during a 24-hour overlap window to avoid mass logout. |

### 20. Future considerations

- SAML 2.0 / OIDC SSO for enterprise hospital chains (Phase 3) — identity model already supports linking external IdP identities to internal `user_id` without redesign.
- Biometric unlock (Face ID / fingerprint) as a local device convenience layer on top of an already-valid refresh token — not a replacement for server-side authentication.
- Session management UI showing all active devices/sessions with remote logout (Phase 2).
- International phone number support beyond +91 (tracked for hospital chains with NRI patient bases).
- Risk-based authentication (step-up MFA triggered by anomalous login location/device) — Phase 3, pending fraud volume data to justify investment.

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| Should phone number reassignment risk (Indian telecom recycling of inactive numbers) require periodic re-verification of phone-only accounts? | Security | Open — recommend 12-month re-verification cadence pending legal review |
| Should Apple Sign-In be deprioritized given near-zero iOS share among target segment (doctors in Tier 2/3 India)? | Product | Open — keep in Phase 1 for App Store compliance requirement, deprioritize marketing emphasis |
| What is the support escalation path when a user loses both their MFA device and recovery codes? | Customer Success | Open — needs identity verification SOP, see `17_Admin.md` |

### 22. Out of scope

- Organization-level SSO enforcement policy configuration (specified in `02_Organization.md` and `16_Settings.md`)
- Role assignment after authentication (specified in `05_RBAC.md`)
- Patient-facing authentication UX details beyond the OTP-only constraint stated above (specified in `19_Mobile.md` and the Patient PHR-specific PRD, tracked separately under the consumer app workstream)

---

*Module PRD 01 of 22. Cross-references: `02_Organization.md`, `04_Membership.md`, `05_RBAC.md`, `17_Admin.md`.*
