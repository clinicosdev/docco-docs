# Docco — Product Requirements Document
## 20. Offline

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Platform Team
**Requirement ID prefix:** `OFF`

---

### 1. Purpose

This module defines the product requirements for offline functionality across web and mobile: which workflows must function with zero connectivity, how locally-created data is queued and synced, how conflicts are resolved from a product (not purely technical) perspective, and what the user experience is during degraded or absent connectivity. The underlying technical sync architecture is defined in the Architecture Specification (Section 5); this PRD defines the product behavior and acceptance criteria built on that architecture.

### 2. Problem

Indian clinics, particularly in Tier 2/3 cities and rural areas, experience frequent and sometimes extended internet outages. Software that becomes unusable during connectivity loss is not a minor inconvenience in this context — it is a direct interruption to patient care during precisely the moments (a busy OPD day, a power outage affecting the local ISP) when reliable software matters most.

### 3. Business value

Offline-first capability, per Product Principle P3, is treated as foundational infrastructure rather than a feature — it is a primary reason a Tier 2/3 city clinic would trust Docco over a cloud-only competitor. It directly expands Docco's addressable market to geographies with less reliable connectivity than metro areas.

### 4. User value

A doctor in a clinic experiencing an internet outage continues seeing patients, writing prescriptions, and managing the queue exactly as if nothing had changed — and trusts that everything will correctly and losslessly sync once connectivity returns, without manual intervention.

### 5. Goals

- Define the exact set of workflows that must function fully offline (per workflow criticality, not as an all-or-nothing platform property).
- Define clear, honest UX communication of connectivity state and sync status at all times — never silently degraded without the user's awareness.
- Define conflict resolution behavior from a clinical-safety-first product perspective (which data wins, and when human review is required rather than automated resolution).
- Ensure zero data loss across any offline session, regardless of duration.

### 6. Non-goals

- This module does not define the CRDT/sync engine technical implementation — see Architecture Spec Section 5.
- This module does not define which specific billing actions remain online-only (already specified as a deliberate exclusion in `09_Billing.md` and the Architecture Spec, for fraud-prevention reasons) — this module references and respects that existing constraint rather than redefining it.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Doctors and clinical staff in low-connectivity regions | Primary beneficiaries; offline reliability is core to their trust in the product |
| Engineering | Owns the sync architecture's correctness; this PRD defines the product acceptance bar that architecture must meet |
| Customer Success | Offline-related confusion/data-loss incidents are severe, high-priority support escalations |
| Compliance | Clinical data integrity during offline operation must meet the same audit/append-only standards as online operation |

### 8. Primary users

All clinic staff, in any role, operating the application during connectivity loss.

### 9. Secondary users

None directly — offline behavior is a platform-wide capability, not a role-specific feature.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| Architecture Spec Section 5 (Offline-first architecture) | The technical foundation this PRD's product requirements are built upon |
| `08_EMR.md` | Defines which EMR actions must support offline creation |
| `07_Appointments.md` | Defines which appointment/queue actions must support offline creation |
| `09_Billing.md` | Defines the explicit online-only exception for billing/receipt creation |

| Depended on by | Reason |
|---|---|
| `19_Mobile.md` | Mobile's offline requirements reference this module's defined standard |

### 11. Business rules

- **OFF-RULE-01:** The following workflows must function with zero connectivity, with full feature parity to the online experience: patient registration and lookup, appointment queue management, vitals entry, prescription writing (including template use and drug database lookup, using a locally cached drug library), and viewing of previously-synced patient history.
- **OFF-RULE-02:** The following workflows are explicitly online-only by deliberate design, not an offline gap to be closed: billing receipt finalization (per `09_Billing.md`'s fraud-prevention rationale), WhatsApp/SMS message sending, lab order dispatch to partner labs, and any action requiring real-time third-party API confirmation (e.g., payment processing).
- **OFF-RULE-03:** The application's connectivity state (online/offline/syncing) is always visibly and accurately indicated to the user — there is no silent degraded mode where the user is unaware their actions are being queued rather than immediately processed.
- **OFF-RULE-04:** Upon reconnection, sync occurs automatically without requiring any user action; the user is informed when sync begins and when it completes, with a clear indication if any item required conflict resolution.
- **OFF-RULE-05:** Conflict resolution for clinical fields (per Architecture Spec Section 5's CRDT rules) prioritizes data preservation over automatic overwrite — when a genuine conflict exists that cannot be confidently auto-resolved (rare, given field-level last-write-wins handles most cases), the affected record is flagged for explicit staff review rather than silently picking a "winner."
- **OFF-RULE-06:** No offline-queued action is ever silently dropped due to a sync failure — failed sync items remain visibly queued with a clear error state and retry mechanism, never disappearing from the user's awareness.
- **OFF-RULE-07:** Data created offline carries an accurate creation timestamp reflecting when it was actually created (device-local time at creation), not the time it was eventually synced to the server — this is essential for clinically and legally accurate record-keeping.

### 12. User stories

**OFF-001**
As a doctor in a clinic experiencing an internet outage,
I want to continue registering patients and writing prescriptions exactly as I would online,
So that patient care is not interrupted by a connectivity issue outside my control.

*Acceptance Criteria*
- Given I lose internet connectivity, When I continue using the application, Then a clear, persistent (but non-disruptive) indicator shows "Offline — changes will sync when reconnected," and all OFF-RULE-01-defined workflows function without any feature limitation.
- Given I write and finalize a prescription while offline, When I view it, Then it displays identically to an online-created prescription, with the correct original creation timestamp.

**OFF-002**
As a receptionist whose clinic regains connectivity after a multi-hour outage,
I want all the day's offline activity to sync automatically and correctly,
So that I don't need to manually re-enter anything or worry about data loss.

*Acceptance Criteria*
- Given connectivity is restored, When sync begins, Then I see a clear "Syncing X items..." indicator.
- Given sync completes successfully, When I check, Then every patient, appointment, and prescription created offline during the outage is now correctly present and synced, with no duplicates and no data loss.

**OFF-003**
As a clinic Owner concerned about data integrity during offline operation,
I want confidence that no patient safety-relevant data is ever silently lost or incorrectly merged,
So that I trust the system during connectivity issues that are common in my region.

*Acceptance Criteria*
- Given two staff members offline-edit related data that creates a genuine conflict upon sync (rare scenario), When the conflict is detected, Then it is flagged for explicit staff review with both versions visible, rather than one being silently discarded.
- Given a sync attempt fails for any reason, When I check the sync queue status, Then the failed item remains visibly queued with a clear retry option, never silently vanishing.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| Staff member closes the browser tab or force-quits the mobile app while offline data is queued but not yet synced | Locally persisted data (IndexedDB / mobile local storage) survives app/browser closure; upon next app open, queued items remain present and sync proceeds normally once connectivity is available — closing the app is never equivalent to discarding unsynced data. |
| Two different devices at the same clinic are both offline simultaneously and both register a new patient with very similar details (independently, not knowing about each other) | Both registrations sync as independent patient records upon reconnection; the standard duplicate-detection prompt (per `PAT-RULE-03`) surfaces to staff upon next relevant interaction, exactly as it would for two online registrations — offline operation does not bypass or weaken duplicate detection, only delays when it can run (since duplicate detection requires server-side comparison). |
| Device's local clock is significantly incorrect (e.g., user manually changed device time, or device clock drift) | Timestamp validation occurs at sync time; significantly anomalous local timestamps (e.g., a "creation time" in the future relative to server time at sync) are flagged for review rather than blindly trusted, balancing OFF-RULE-07's requirement for accurate offline timestamps against the risk of a misconfigured device corrupting record accuracy. |
| Storage quota on the local device is exceeded by a very long offline session generating substantial queued data | A clear warning is surfaced to the user well before the quota is reached, with guidance to sync as soon as any connectivity is available (even brief); the system does not silently fail to queue new actions once near capacity without warning. |
| A patient-safety-critical action (e.g., a major drug interaction override) occurs while offline | The drug interaction checker (per `13_AI.md`) operates against a locally cached rules database specifically to remain available offline (per Architecture Spec Section 6's rule-based, deterministic design choice), so this safety check is never skipped due to connectivity loss — this is a deliberate architectural decision validated by this product requirement. |

### 14. Permissions

Offline functionality respects the exact same RBAC permissions as online operation (per `05_RBAC.md`) — the permission cache is itself cached locally for offline evaluation, ensuring a staff member cannot gain elevated access simply by being offline. No permission check is bypassed or weakened in offline mode.

### 15. Validation

All field-level validation rules defined in each respective module PRD apply identically offline and online — offline mode is not a reduced-validation mode. The only distinction is that validations requiring server-side data (e.g., the duplicate patient fuzzy-match, which requires comparison against the full patient database) are deferred until sync rather than skipped.

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Connectivity lost | In-app (persistent, non-disruptive indicator) | Active user |
| Connectivity restored, sync starting | In-app | Active user |
| Sync completed successfully | In-app (brief confirmation) | Active user |
| Sync conflict requiring review | In-app (persistent until resolved) | Active user, escalating to Owner/Admin if unresolved beyond a defined window |
| Sync failure (item could not be synced after retries) | In-app (persistent) | Active user |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `offline.session_started` | — | Offline usage frequency tracking, informs regional reliability investment |
| `offline.session_duration` | duration_minutes, actions_queued | Understanding real-world offline usage patterns |
| `offline.sync_completed` | items_synced, duration_seconds | Sync performance monitoring |
| `offline.sync_conflict_detected` | record_type | Conflict frequency monitoring, informs CRDT rule tuning |
| `offline.sync_failed` | record_type, failure_reason | Reliability monitoring |

### 18. Success metrics

| Metric | Target |
|---|---|
| Data loss incidents during offline operation | 0 per quarter (non-negotiable) |
| Sync success rate (first attempt) | ≥ 98% |
| Median sync completion time for a typical offline session (50 queued actions) | ≤ 30 seconds upon reconnection |
| Conflict rate requiring manual review | ≤ 0.5% of synced records |
| Offline-related support tickets | ≤ 1% of monthly active organizations |

### 19. Failure states

| Failure | System response |
|---|---|
| Sync repeatedly fails for a specific queued item across multiple retry attempts | Per OFF-RULE-06, the item remains visibly queued with escalating visibility (eventually surfaced to Owner/Admin, not just the original creating user, if unresolved beyond a defined window, e.g., 24 hours), ensuring no silently-stuck data goes unnoticed indefinitely. |
| Local device storage becomes corrupted (rare, device-level failure) | This is a worst-case scenario acknowledged as a residual risk; mitigated by encouraging frequent reconnection/sync (minimizing the window of exposure) rather than claimed as fully solved — flagged honestly as a Future Consideration for additional mitigation (e.g., periodic background sync attempts even during "offline" if brief connectivity windows occur). |

### 20. Future considerations

- Peer-to-peer local sync between devices at the same clinic during a shared offline period (e.g., two staff devices syncing with each other directly over local WiFi before either reaches the internet) — would reduce the window of fragmented data across devices during extended outages.
- Background opportunistic sync attempts during brief connectivity flickers, even if the user-facing state still shows "offline" due to unstable connection quality.
- Configurable local storage quota warnings and management UX for very long offline sessions.

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| What is the maximum offline session duration the product should be explicitly tested and validated against (e.g., is a 7-day offline period a realistic and supported scenario, or is the practical ceiling much shorter)? | Product + Engineering | Open — needs real-world data from pilot clinics in low-connectivity regions to set a validated, honest ceiling rather than an assumed one |

### 22. Out of scope

- The technical sync engine implementation (CRDT merge logic, IndexedDB schema) — see Architecture Spec Section 5
- Billing/payment online-only exception rationale — already defined in `09_Billing.md`, referenced not redefined here

---

*Module PRD 20 of 22. Cross-references: `07_Appointments.md`, `08_EMR.md`, `09_Billing.md`, `13_AI.md`, `19_Mobile.md`.*
