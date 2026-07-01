# Docco — Product Requirements Document
## 19. Mobile

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Mobile Platform Team
**Requirement ID prefix:** `MOB`

---

### 1. Purpose

This module governs the native mobile application (iOS and Android) experience for clinic staff, with explicit feature-parity requirements against the web application, and defines the distinct, simplified patient-facing PHR mobile experience. It does not redefine any module's business logic — it defines the mobile-specific UX, platform constraints, and parity requirements.

### 2. Problem

Existing clinic software in this market treats mobile as a secondary, feature-limited companion app, forcing doctors to return to a desktop for core tasks like writing prescriptions or reviewing private notes — directly contradicting how Indian doctors actually work, frequently on the move between rooms, branches, or even between clinics.

### 3. Business value

Mobile parity is explicitly named in the Product Vision as a non-negotiable principle (P3, offline-first, implicitly requiring mobile capability) and is a primary competitive differentiator against incumbents whose mobile apps are demonstrably weaker than their web products (a top-10 documented complaint against Eka Care).

### 4. User value

A doctor can do everything on their phone that they can do on a desktop — write a prescription, check a lab result, review a private note — with no asterisk, no "log in on web to do this."

### 5. Goals

- Achieve and maintain 100% feature parity between the web application and the native mobile application for all staff-facing workflows.
- Support full offline functionality on mobile, consistent with `20_Offline.md`'s requirements.
- Provide a simplified, distinct patient-facing PHR mobile experience optimized for the patient's much lower-frequency, lower-complexity usage pattern.
- Support tablet-optimized layouts (not just a stretched phone UI) given tablets are a common device form factor in Indian clinics.

### 6. Non-goals

- This module does not define the underlying business logic of any feature — that is owned by each respective module PRD; this module defines only the mobile-specific presentation and platform requirements.
- This module does not define the offline sync mechanics in technical detail — see `20_Offline.md`.
- This module does not implement biometric device unlock beyond the convenience-layer scope already noted in `01_Authentication.md`.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Doctors and clinical staff | Primary daily users for whom mobile is frequently the primary, not secondary, device |
| Design | Owns the mobile-specific interaction patterns and tablet-optimized layouts |
| Engineering (Mobile Platform team) | Owns React Native implementation and feature-parity tracking against web |
| Customer Success | Mobile experience quality directly affects onboarding success for staff who are mobile-first |

### 8. Primary users

All clinic staff roles (Doctor, Receptionist, Nurse, Pharmacist, Lab Technician, Accountant, Owner, Admin) using the native mobile app as their primary or secondary device.

### 9. Secondary users

Patients, using the distinct, simplified PHR mobile app or the web-based patient portal.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `01_Authentication.md` | Mobile app authentication uses the same identity model, with mobile-specific session handling considerations |
| `20_Offline.md` | Mobile's offline capability is built on the platform's general offline-first architecture |
| Every staff-facing module (06–18) | Feature parity requires every module's functionality to be available on mobile |

| Depended on by | Reason |
|---|---|
| None — this is a presentation-layer module, not a data/business-logic dependency for other modules |

### 11. Business rules

- **MOB-RULE-01:** No staff-facing feature may launch on web without a tracked, committed mobile parity timeline — features are not permitted to remain web-only indefinitely as an accepted product state. A feature may launch on web first with mobile parity following within a defined window (target: same release cycle, maximum acceptable gap defined per release planning), but mobile parity is never explicitly descoped.
- **MOB-RULE-02:** The mobile app's offline behavior is functionally identical to the web app's offline behavior (per `20_Offline.md`) — mobile is not held to a lesser offline standard despite potentially more variable network conditions in the field.
- **MOB-RULE-03:** Tablet layouts are a distinct breakpoint/layout consideration, not merely a scaled phone layout — any screen with significant data density (patient list, appointment queue, prescription pad) must have a purpose-designed tablet layout that uses the additional screen real estate effectively (e.g., split-pane views).
- **MOB-RULE-04:** The patient-facing PHR mobile app is architecturally and functionally distinct from the staff app — a patient cannot access staff functionality even if they happen to also be a staff member at a different organization (the two app experiences, while sharing the same underlying identity system per `01_Authentication.md`, present entirely separate UX appropriate to each role).
- **MOB-RULE-05:** Push notification permissions are requested contextually (at the point a relevant feature is first used) rather than immediately upon app install, to maximize opt-in acceptance rates per standard mobile UX best practice.

### 12. User stories

**MOB-001**
As a doctor doing hospital rounds away from my desktop,
I want to write and finalize a prescription entirely from my phone,
So that I'm not forced to remember details and re-enter them later at a desktop.

*Acceptance Criteria*
- Given I am on the mobile app, When I access a patient's record and write a prescription, Then every capability available on web (templates, drug interaction checking, AI scribe per `13_AI.md`) is available identically on mobile.
- Given I am offline during rounds, When I write and finalize a prescription, Then it is saved locally and syncs automatically upon reconnection, per `20_Offline.md`.

**MOB-002**
As a clinic using iPads at the front desk for patient check-in,
I want a tablet-optimized layout that shows the queue and patient details side by side,
So that staff can work efficiently on the larger screen rather than a cramped phone-style layout.

*Acceptance Criteria*
- Given I access the app on a tablet-class device, When I view the appointment queue, Then the layout uses a split-pane design showing the queue list and selected patient detail simultaneously, distinct from the single-column phone layout.

**MOB-003**
As a patient,
I want a simple mobile app to view my prescriptions and book follow-up appointments,
So that I have an alternative to WhatsApp if I prefer a dedicated app experience.

*Acceptance Criteria*
- Given I am a patient with the PHR app installed, When I log in via phone OTP, Then I see my own health records, upcoming appointments, and can book a follow-up — but have no access to any clinic staff functionality regardless of any other role I may hold elsewhere.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| A staff member is also a registered patient at a different clinic (e.g., a doctor who is also a patient elsewhere) | Their staff app session and any patient-facing access are entirely separate authentication contexts; per MOB-RULE-04, there is no blended experience even though both ultimately reference the same underlying global user identity. |
| Mobile app is force-updated due to a critical security patch while a doctor has unsynced offline data pending | Per the general offline architecture, local unsynced data is never lost or discarded during an app update — the update process preserves the local sync queue and completes the sync immediately upon the updated app's next launch with connectivity. |
| Tablet device rotates between portrait and landscape mid-session (e.g., during a consultation) | Layout adapts responsively without losing in-progress form state (e.g., a partially-written prescription is preserved across the rotation event). |
| Push notification permission is denied by the user | The app functions fully without push; in-app and other fallback channels (per `15_Notifications.md`) remain fully effective, consistent with the platform's general principle that no single channel is a hard dependency for any critical workflow. |

### 14. Permissions

Mobile app permissions mirror the web application's RBAC model exactly (per `05_RBAC.md`) — there is no mobile-specific permission tier or restriction beyond what applies identically on web. The only mobile-specific permission consideration is OS-level device permissions (camera, microphone for AI scribe, push notifications), which are distinct from and do not substitute for the platform's RBAC permissions.

### 15. Validation

Mobile-specific input validation (e.g., touch target sizing for accessibility, camera capture quality thresholds for document scanning) follows platform-standard mobile UX guidelines; no mobile-specific business-rule validation exists beyond what each owning module already defines.

### 16. Notifications

Mobile-specific notification handling (push notification delivery, badge counts, in-app notification center) implements the channel orchestration defined in `15_Notifications.md`; this module adds no additional notification business rules beyond platform/OS-level permission handling.

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `mobile.app_opened` | platform (ios/android), is_tablet | Usage and device distribution tracking |
| `mobile.feature_parity_gap_encountered` | feature_name | Internal tracking to surface any unintended web-only feature usage attempts on mobile |
| `mobile.offline_session_used` | duration_minutes | Offline capability usage validation |
| `mobile.push_permission_granted` | context_at_request | Permission UX effectiveness |

### 18. Success metrics

| Metric | Target |
|---|---|
| Feature parity gap count (web features without mobile equivalent) | 0, continuously enforced per MOB-RULE-01 |
| % of doctors using mobile as primary device (≥50% of sessions) | Tracked as a usage pattern indicator, not a target to maximize or minimize |
| Mobile app crash-free session rate | ≥ 99.5% |
| Push notification opt-in rate | ≥ 60% |
| Tablet-specific layout usage (organizations with tablets, layout engagement) | Tracked for tablet investment prioritization |

### 19. Failure states

| Failure | System response |
|---|---|
| Mobile app crashes during an in-progress, unsaved clinical action | Per the offline-first local-write-first architecture, in-progress form state for clinical actions is persisted to local storage continuously (not only on explicit save), minimizing data loss risk on unexpected crash; app recovery on next launch restores the in-progress state where technically feasible. |

### 20. Future considerations

- Apple Watch / WearOS companion app for quick queue glance and critical alert delivery (low priority, speculative).
- Offline map caching for branch location/directions when patients are navigating to the clinic with poor connectivity.
- Tablet-specific kiosk mode for unattended patient self-check-in.

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| What is the maximum acceptable gap (in release cycles) between a web feature launch and mobile parity, given MOB-RULE-01's "never permanently web-only" requirement but practical engineering capacity constraints? | Product + Engineering | Open — recommend defining as part of release planning process, not a fixed universal SLA, since complexity varies significantly by feature |

### 22. Out of scope

- The underlying business logic of any feature — owned by the respective module PRD
- Offline sync technical mechanics — see `20_Offline.md`

---

*Module PRD 19 of 22. Cross-references: `01_Authentication.md`, `05_RBAC.md`, `15_Notifications.md`, `20_Offline.md`.*
