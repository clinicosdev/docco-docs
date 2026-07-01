# Docco — Product Requirements Document
## 15. Notifications

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Communications Team
**Requirement ID prefix:** `NOT`

---

### 1. Purpose

This module governs the cross-cutting notification infrastructure that every other module relies on to reach users: channel selection and priority (WhatsApp, SMS, email, push, in-app), delivery tracking, user notification preferences, and template management. While `12_WhatsApp.md` defines the patient-facing WhatsApp channel specifically, this module defines the orchestration layer that decides which channel to use for which message and manages staff-facing notifications across all channels.

### 2. Problem

Different message types have different urgency and channel-appropriateness: a critical lab value needs immediate, confirmed-delivery notification; a monthly digest does not. Without a unified notification orchestration layer, every module would need to independently implement channel selection, retry logic, and delivery tracking — leading to inconsistent behavior and duplicated engineering effort.

### 3. Business value

Reliable notification delivery directly affects patient safety (critical results), revenue (payment reminders, appointment confirmations reducing no-shows), and staff operational efficiency (stock alerts, task notifications). A unified system is also the only way to enforce the "routine communication is free" product principle consistently.

### 4. User value

Staff receive the right alert through the right channel without being overwhelmed by redundant notifications across email, push, and in-app for the same event. Patients receive clinic communication reliably, with appropriate fallback if their preferred channel fails.

### 5. Goals

- Provide a single internal notification API that all modules call, abstracting channel selection logic away from individual feature implementations.
- Support channel priority configuration (e.g., WhatsApp → SMS → email → push, in that fallback order) per message category.
- Track delivery status (sent, delivered, read where the channel supports it) for accountability on critical messages.
- Enforce per-recipient rate limiting to prevent notification fatigue.

### 6. Non-goals

- This module does not define the content/copy of specific message templates — that is a Design/Content deliverable referencing each triggering module's event list.
- This module does not define the WhatsApp-specific bot conversational behavior — see `12_WhatsApp.md`.
- This module does not implement push notification infrastructure for the mobile app's native OS-level permissions UX — see `19_Mobile.md`.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Every other module owner | All modules depend on this infrastructure to reach users |
| Compliance | Critical notification delivery (e.g., lab results) has patient safety implications requiring auditable tracking |
| Engineering | Centralizing this logic avoids fragmented, inconsistent implementations across modules |

### 8. Primary users

This module has no direct end-user-facing UI of its own in most cases — it is consumed by other modules. Its "primary users" are the staff and patients who receive notifications it orchestrates, and the Owner/Admin who configures organization-level notification preferences.

### 9. Secondary users

Docco internal teams (Customer Success, Compliance) who review delivery logs for support and audit purposes.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `12_WhatsApp.md` | WhatsApp is a primary delivery channel this module orchestrates to |
| `06_Patients.md` | Patient contact information and preferences are required for delivery routing |
| `04_Membership.md` | Staff contact information is required for staff-facing notifications |

| Depended on by | Reason |
|---|---|
| Every module with a "Notifications" section (06–14, 16–18) | All rely on this module's delivery infrastructure |

### 11. Business rules

- **NOT-RULE-01:** Every notification has a defined category (transactional-patient, transactional-staff, broadcast, system-alert) that determines its default channel priority and cost treatment, consistent with the categorization established in `WA-RULE-01` and `WA-RULE-02`.
- **NOT-RULE-02:** Channel fallback occurs automatically and transparently when the primary channel fails to confirm delivery within a defined timeout (e.g., WhatsApp delivery not confirmed within 2 minutes for a time-sensitive message triggers automatic SMS fallback) — the triggering module does not need to implement this logic itself.
- **NOT-RULE-03:** A notification classified as patient-safety-critical (e.g., critical lab value, per `LAB-RULE-07`) requires confirmed delivery tracking and escalates through all available channels until delivery is confirmed or a defined maximum attempt window is exhausted, at which point staff are alerted to manually follow up.
- **NOT-RULE-04:** Per-recipient rate limiting caps the volume of non-critical notifications a single recipient receives within a rolling window (default: 3 patient-facing messages/day excluding direct conversational replies), to prevent notification fatigue from degrading the patient relationship.
- **NOT-RULE-05:** In-app notifications are retained and visible in a notification center for a minimum of 30 days, regardless of whether the user has already seen/dismissed the original alert, to support after-the-fact review.
- **NOT-RULE-06:** Staff notification preferences (which categories trigger push vs. email vs. in-app only) are individually configurable per staff member, except for patient-safety-critical categories, which cannot be fully disabled by an individual user — only the specific channel preference within that category can be adjusted.

### 12. User stories

**NOT-001**
As a doctor,
I want critical lab results to reach me even if I've missed an in-app notification,
So that I never miss a time-sensitive finding due to a notification I didn't see.

*Acceptance Criteria*
- Given a critical lab result notification is triggered, When in-app delivery is not acknowledged within a defined window, Then the system automatically escalates to push notification, then SMS, until acknowledged or all channels are exhausted.
- Given all channels are exhausted without acknowledgment, When the escalation window closes, Then a flag is raised for front-desk/admin staff to manually reach the doctor.

**NOT-002**
As a staff member who finds push notifications disruptive,
I want to customize which event categories send me a push notification versus only an in-app badge,
So that I control my own notification experience without losing visibility on what matters to my role.

*Acceptance Criteria*
- Given I am not in a role for which a category is safety-critical, When I disable push for that category in my preferences, Then future events in that category appear only in-app, not as a push notification, while still being logged and retrievable.

**NOT-003**
As a Customer Success team member investigating a patient complaint about a missed appointment reminder,
I want to see the full delivery trace for that specific notification,
So that I can determine whether it was a system failure or a patient-side issue.

*Acceptance Criteria*
- Given I look up a specific notification event, When I review its trace, Then I see every channel attempted, timestamp of each attempt, and the delivery/failure status reported by each channel provider.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| Patient has no verified contact method on file at all (rare, per `PAT-RULE-01` allowing walk-in-ID-only registration) | Notification is logged as "undeliverable, no contact method," surfaced to staff in-app rather than silently failing with no record; this is expected for some legitimate patients and not treated as a system error. |
| A message is rate-limited (per NOT-RULE-04) but is itself patient-safety-critical | Safety-critical categories are explicitly exempt from the rate limit cap — NOT-RULE-04's cap applies only to non-critical categories. |
| Staff member disables all non-critical push notifications, then later complains about missing a non-critical but important event (e.g., low stock alert) | This is an accepted trade-off of giving staff configuration control; the event remains fully visible in-app and in the notification center per NOT-RULE-05, satisfying the "not silently lost" requirement even if not actively pushed. |
| Multiple fallback channels for the same message all fail simultaneously (e.g., patient has no internet for WhatsApp delivery confirmation and their phone is switched off for SMS) | After exhausting configured fallback channels, the notification is marked "delivery failed, all channels exhausted" and surfaced to staff for manual follow-up via phone call, rather than the system endlessly retrying. |

### 14. Permissions

| Action | Owner/Admin | Individual staff member | Others |
|---|---|---|---|
| Configure organization-level default channel priority | Yes | No | No |
| Configure own personal notification preferences | Yes (for self) | Yes (for self) | Yes (for self) |
| View delivery trace/logs for any notification | Yes | No (own-triggered only, if granted) | No |
| Override/disable a safety-critical notification category | No (architecturally disallowed per NOT-RULE-06) | No | No |

### 15. Validation

| Field | Validation rule |
|---|---|
| Notification category | Must be a platform-recognized category; modules cannot invent ad-hoc categories outside the defined taxonomy |
| Recipient contact | Validated per the contact data rules already defined in `01_Authentication.md` (staff) and `06_Patients.md` (patients) |

### 16. Notifications

(This module's own meta-notifications, i.e., notifications about the notification system itself.)

| Event | Channel | Recipient |
|---|---|---|
| Delivery channel provider outage detected | In-app system banner | Owner, Admin |
| Patient-safety-critical notification exhausted all channels unacknowledged | In-app (high priority) | Owner, Admin, relevant clinical staff |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `notification.dispatched` | category, channel, module_source | Volume and routing tracking |
| `notification.delivered` | channel, latency_ms | Reliability monitoring |
| `notification.failed` | channel, failure_reason | Reliability and provider performance monitoring |
| `notification.fallback_triggered` | from_channel, to_channel | Fallback logic effectiveness |
| `notification.preference_changed` | category, channel | User configuration behavior |

### 18. Success metrics

| Metric | Target |
|---|---|
| Overall notification delivery success rate (across all channels, final attempt) | ≥ 99% |
| Patient-safety-critical notification acknowledgment rate within defined window | ≥ 98% |
| Median fallback resolution time when primary channel fails | ≤ 2 minutes |
| Staff-reported notification fatigue (via periodic survey) | Tracked qualitatively, no numeric target in Phase 1 |

### 19. Failure states

| Failure | System response |
|---|---|
| The notification orchestration service itself is degraded/unavailable | All triggering modules queue notification requests locally (via the event bus, per Architecture Spec Section 11) for replay once the service recovers — events are never dropped due to orchestrator downtime, only delayed. |

### 20. Future considerations

- Granular per-patient communication channel preference (some patients may prefer SMS over WhatsApp) — currently channel selection is organization/category-driven, not patient-preference-driven, in Phase 1.
- Quiet hours configuration (no non-critical notifications sent to patients between certain hours).
- Digest bundling for staff (combining multiple low-priority events into a single periodic summary rather than individual real-time alerts).

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| Should patients be able to set their own channel preference (e.g., "always SMS me, not WhatsApp") via a self-service mechanism? | Product | Open — likely yes in Phase 2, requires a patient-facing settings surface not yet scoped |

### 22. Out of scope

- WhatsApp-specific bot behavior — see `12_WhatsApp.md`
- Mobile push notification OS-permission handling — see `19_Mobile.md`
- Message template content/copy — Design/Content deliverable

---

*Module PRD 15 of 22. Cross-references: `12_WhatsApp.md`, `06_Patients.md`, `04_Membership.md`, `11_Lab.md`, `19_Mobile.md`.*
