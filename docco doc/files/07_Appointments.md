# Docco — Product Requirements Document
## 07. Appointments

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Clinical Team
**Requirement ID prefix:** `APT`

---

### 1. Purpose

The Appointments module governs the lifecycle of a clinical encounter from booking through completion: slot management, queue operations, status transitions, bulk scheduling actions, teleconsultation, and home visits. It is the operational heartbeat of a clinic — the most used feature every single day.

### 2. Problem

A high-volume OPD clinic sees 60–150 patients per day. Staff manage this with a physical token system or a WhatsApp-based call queue, with zero visibility into who is next, how long each consultation is running, or whether a booked appointment is likely to show up. The result is chaotic wait times, no-shows that waste slots, and follow-ups that fall through the cracks because there is no system tracking them.

### 3. Business value

Appointment management is the primary activation hook — the first thing a clinic does on Docco every single day. High daily active usage here drives retention more than any other module. It is also the trigger for the WhatsApp patient communication flow (confirmations, reminders) that directly reduces no-shows, which clinics measure as a financial metric.

### 4. User value

Receptionists see a real-time queue with patient names, wait times, and visit purpose. Doctors know exactly who is next. Patients receive automatic confirmations and reminders. Missed follow-ups are surfaced proactively.

### 5. Goals

- Support three appointment types: in-clinic, teleconsultation, home visit.
- Real-time queue management with clear status transitions.
- Bulk rescheduling for clinic closures (one action reschedules all appointments on a date).
- Multiple follow-up dates per appointment (critical for chronic care, vaccination, chemotherapy).
- Conflict-free doctor availability with configurable slot sizes and block dates.
- Walk-in registration without requiring a pre-booked slot.
- Online self-booking link for patients (bookable on the clinic's Docco subdomain).

### 6. Non-goals

- Video call infrastructure for teleconsultation — Docco provides a join link; the video call is conducted on the doctor's preferred platform (Zoom, Google Meet, Jitsi); Docco does not own the video layer in Phase 1.
- Automated diagnosis or triage — see `13_AI.md`.
- Staff scheduling / shift management — out of scope for Phase 1.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Reception staff | Queue clarity, booking speed, walk-in registration |
| Doctors | Knowing who is next; on-time flow control |
| Clinic owners | No-show rates, utilization, follow-up conversion |
| Patients (indirect) | Confirmation reliability, reminder accuracy |

### 8. Primary users

Receptionists (booking, queue management). Doctors (viewing their queue, updating consultation status). Patients (self-booking via the public booking link).

### 9. Secondary users

Admins (bulk reschedule, block dates, reporting). WhatsApp bot (patient self-booking via conversational interface, see `12_WhatsApp.md`).

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `06_Patients.md` | Every appointment requires a patient_id |
| `03_Workspace.md` | Appointments are branch-scoped; slot availability is branch and doctor-specific |
| `05_RBAC.md` | Booking, cancellation, and status change permissions |
| `12_WhatsApp.md` | Confirmation and reminder delivery |
| `15_Notifications.md` | Notification dispatch for appointment events |

| Depended on by | Reason |
|---|---|
| `08_EMR.md` | A prescription is always attached to an appointment |
| `09_Billing.md` | A receipt is linked to an appointment |
| `14_Analytics.md` | Appointment data is the primary source for clinic performance analytics |

### 11. Business rules

- **APT-RULE-01:** An appointment has exactly one of five statuses at any given time: `booked`, `checked_in`, `in_consultation`, `completed`, `cancelled`, `no_show`. Status transitions are strictly ordered and cannot skip forward more than one step or go backward, except `booked → cancelled` and `booked → no_show` which are direct (see transition table below).
- **APT-RULE-02:** A completed appointment cannot be deleted. It can only be viewed and referenced historically. Deletion is not a valid action for any status of appointment — cancellation is the only user-facing removal action.
- **APT-RULE-03:** A cancelled appointment slot is freed back to the availability pool immediately and can be rebooked.
- **APT-RULE-04:** A walk-in appointment does not require a pre-existing slot. Walk-ins are inserted into the queue at the current time and are assigned a position in the real-time queue independent of pre-booked slot structure.
- **APT-RULE-05:** Multiple follow-up dates can be attached to a single appointment at finalization time. Each follow-up date generates a separate future appointment record in `booked` status, linked to the originating appointment via `follow_up_of_appointment_id`.
- **APT-RULE-06:** Block dates (doctor leaves, clinic closures) prevent new appointment creation on the blocked date/doctor combination. Existing booked appointments on a date that is subsequently blocked are NOT automatically cancelled — they must be explicitly rescheduled or cancelled by staff.
- **APT-RULE-07:** Bulk rescheduling applies to all `booked` appointments on a selected date (or date range) for a selected doctor (or all doctors at a branch). The bulk reschedule action does not affect `completed`, `cancelled`, or `no_show` records.
- **APT-RULE-08:** An appointment's `visit_purpose` (New / Follow-up / Renewal / Procedure / Walk-in) is set at booking and displayed in the queue to allow the doctor to contextualize each patient before they enter.
- **APT-RULE-09:** A patient cannot have two `booked` or `checked_in` appointments with the same doctor on the same day. Attempting to create one surfaces a warning (not a hard block — there are legitimate clinical reasons to see the same doctor twice in a day, e.g., post-procedure check).
- **APT-RULE-10:** The "last paid visit date" is surfaced to the receptionist at booking time to allow free-follow-up-period enforcement (e.g., "follow-up free within 7 days of last paid visit"). Docco surfaces the date; the fee decision is made by staff, not automated.
- **APT-RULE-11:** Online self-booking by a patient is available only for future slots published by the clinic. Clinics can set a minimum advance booking window (default: no minimum) and a maximum advance booking window (default: 30 days). Same-day walk-in online booking is configurable per clinic.

**Status transition table:**

| From | Allowed next states |
|---|---|
| `booked` | `checked_in`, `cancelled`, `no_show` |
| `checked_in` | `in_consultation`, `cancelled` |
| `in_consultation` | `completed`, `cancelled` |
| `completed` | (terminal — no further transitions) |
| `cancelled` | (terminal — no further transitions) |
| `no_show` | (terminal — no further transitions) |

### 12. User stories

**APT-001**
As a receptionist booking a returning patient,
I want to find the patient, pick a doctor and time slot, and confirm booking in under 30 seconds,
So that the check-in desk is never a bottleneck.

*Acceptance Criteria*
- Given I search for a patient by name/phone, select them, choose a doctor, choose a date and available slot, When I confirm the booking, Then the appointment is created and the patient immediately appears in the queue for that date.
- Given the slot was taken by another booking between when I loaded the form and when I submitted, When the conflict is detected on save, Then I see a specific "Slot no longer available" error and the form re-renders with the next available slots highlighted — I do not lose the patient selection.

**APT-002**
As a receptionist processing walk-in patients,
I want to add a walk-in to today's queue without needing a pre-booked slot,
So that the clinic can always serve patients who arrive without an appointment.

*Acceptance Criteria*
- Given I select "Walk-in" on the queue screen, search for or register a patient, and select a doctor, When I confirm, Then the patient is added to the live queue immediately with status `checked_in` and a position based on current queue length.
- Given the walk-in is added, When the doctor views their queue, Then the walk-in patient is visually distinguished (e.g., "Walk-in" badge) from pre-booked appointments.

**APT-003**
As a doctor finishing a consultation,
I want to mark the appointment as completed and set one or more follow-up dates,
So that the patient receives automatic reminders and the follow-up appointments are pre-created.

*Acceptance Criteria*
- Given I mark an appointment as completed and enter two follow-up dates, When I confirm, Then two separate future appointments are created in `booked` status linked to the original, and the patient receives WhatsApp confirmation for both.
- Given I set a follow-up date that falls on a block date (clinic closed), When I enter it, Then I see a warning "Clinic is closed on this date" but I am not blocked — I can override if I choose.

**APT-004**
As a clinic Admin needing to close the clinic for a holiday,
I want to bulk reschedule all booked appointments on that day in one action,
So that I don't have to open and edit 80 individual appointments.

*Acceptance Criteria*
- Given I select a date and trigger bulk reschedule, When I confirm the target date (or "let patients self-reschedule"), Then all `booked` appointments on that date are updated, and each patient receives a WhatsApp/SMS message explaining the reschedule.
- Given some appointments have already been checked in or completed for that day, When bulk reschedule runs, Then only `booked` appointments are affected; `checked_in`, `in_consultation`, and `completed` records are untouched with a summary showing the count excluded.

**APT-005**
As a patient (via WhatsApp or the online booking link),
I want to book an appointment at my doctor's clinic without calling,
So that I can secure a slot at midnight when the clinic is closed.

*Acceptance Criteria*
- Given I access the clinic's online booking link, When I select a doctor, date, and available slot and confirm, Then a booking is created, I receive WhatsApp/SMS confirmation, and the slot is marked unavailable for other patients.
- Given I attempt to book a slot that was just taken by another patient (race condition), When the conflict is detected, Then I am shown the next available slots immediately — not a generic error.

**APT-006**
As a doctor doing teleconsultation,
I want to conduct the video call via my preferred platform and have the prescription and billing linked to the teleappointment normally,
So that teleconsultation is treated identically to in-clinic for clinical and financial record purposes.

*Acceptance Criteria*
- Given an appointment is booked as type `teleconsultation`, When the appointment moves to `in_consultation`, Then a "Join" button is visible showing the configured video link (Zoom/Meet/other) — Docco does not embed a video call, it surfaces the link.
- Given the teleconsultation completes, When the doctor marks it completed, Then the prescription and billing flow is identical to an in-clinic appointment.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| Appointment slot double-booked due to a race condition | Enforced by database-level slot lock (the slot record has a `booked_by` field updated atomically); second booking attempt returns `SLOT_TAKEN` with next available slots surfaced. |
| Doctor assigned to an appointment is removed from the organization | Appointment is flagged `doctor_unavailable`; Admin is alerted and must reassign before the appointment date. Historical appointments retain the removed doctor's attribution. |
| Patient cancels via WhatsApp within 1 hour of the appointment | Cancellation is processed normally per the standard cancellation flow; the freed slot is made available immediately; no penalty or policy enforcement (policy is a clinic business decision, not a Docco product rule). |
| Block date added after appointments were already booked on that date | Per APT-RULE-06: existing booked appointments are NOT auto-cancelled. Admin sees a warning: "X booked appointments exist on this date. Please reschedule or cancel them manually." |
| Follow-up date set for a date when the clinic has no available slots | Warning surfaced; not blocked. The follow-up appointment is created in `booked` status at the specified date/time even if the slot grid shows full, because the doctor or clinic may add capacity. |
| Appointment created for a patient who is archived (soft-deleted) | Blocked. A patient must be restored (unarchived) before new appointments can be created for them. |
| Bulk reschedule target date is also a block date | Warning shown: "Target date is a block date. Are you sure?" Staff must explicitly confirm. |
| `in_consultation` appointment; clinic's internet drops; doctor marks complete via offline app | Completion is written to local sync queue and replayed on reconnect. The appointment status resolves to `completed` on the server. If the doctor simultaneously wrote a prescription offline, it syncs as a package. |
| Patient no-show marked; patient then arrives 3 hours late | Staff can transition `no_show → checked_in` as a permitted one-time override (the only backward transition allowed) within the same calendar day only, with an audit note. After midnight, `no_show` is terminal. |

### 14. Permissions

| Action | Owner | Admin | Doctor | Receptionist | Nurse | Others |
|---|---|---|---|---|---|---|
| Book appointment | Yes | Yes | Yes (own schedule) | Yes | No | No |
| View appointment queue | Yes | Yes | Yes (own queue) | Yes | Yes (own dept) | No |
| Check in patient | Yes | Yes | No | Yes | Yes | No |
| Mark in_consultation | Yes | Yes | Yes | Yes | No | No |
| Mark completed | Yes | Yes | Yes | No | No | No |
| Cancel appointment | Yes | Yes | Yes (own) | Yes | No | No |
| Mark no_show | Yes | Yes | Yes | Yes | No | No |
| Set/edit follow-up dates | Yes | Yes | Yes | No | No | No |
| Bulk reschedule | Yes | Yes | No | No | No | No |
| Set block dates | Yes | Yes | No | No | No | No |
| Configure online booking settings | Yes | Yes | No | No | No | No |
| View appointment history | Yes | Yes | Yes | Yes | Yes (own dept) | No |

### 15. Validation

| Field | Rule |
|---|---|
| Appointment date | Cannot be in the past (for new bookings); no upper bound enforced |
| Appointment time | Must be within the branch's configured operating hours for that day; walk-ins exempt |
| Visit purpose | Enum: New, Follow-up, Renewal, Procedure, Walk-in |
| Follow-up dates | Cannot be same day or earlier than parent appointment completion |
| Doctor assignment | Must be an active member with Doctor (or higher) role at the booking branch |
| Teleconsultation link | Valid URL format; no verification that the link is active (Docco does not control the video platform) |

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Appointment booked | WhatsApp + SMS to patient; clinic address auto-included | Patient |
| Appointment reminder (24h before) | WhatsApp to patient | Patient |
| Appointment reminder (1h before) | WhatsApp to patient | Patient |
| Appointment cancelled | WhatsApp to patient; in-app to staff | Patient, Staff |
| Appointment rescheduled (bulk or individual) | WhatsApp + SMS to patient | Patient |
| Follow-up appointment created | WhatsApp to patient with follow-up date | Patient |
| Doctor no-show / appointment reassigned | In-app to receptionist | Receptionist |
| Walk-in added to queue | In-app to doctor (queue refresh) | Doctor |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `appointment.booked` | type, visit_purpose, booked_by (staff/patient/bot), advance_days | Booking channel mix |
| `appointment.checked_in` | wait_time_minutes | Queue efficiency |
| `appointment.completed` | consultation_duration_minutes | Doctor utilization |
| `appointment.cancelled` | cancellation_reason_category, hours_before_appointment | No-show/cancellation pattern |
| `appointment.no_show` | — | No-show rate |
| `appointment.bulk_rescheduled` | appointment_count | Operational disruption measurement |
| `appointment.follow_up_set` | follow_up_count | Follow-up adherence enablement |
| `appointment.online_booked` | — | Self-service adoption |

### 18. Success metrics

| Metric | Target |
|---|---|
| No-show rate for appointments with WhatsApp reminder sent | ≤ 10% |
| Median time from patient arrival to queue check-in | ≤ 45 seconds |
| Booking creation time (staff-assisted) | ≤ 30 seconds |
| Bulk reschedule completion time for 50 appointments | ≤ 10 seconds |
| Online self-booking adoption (% of total bookings) | ≥ 15% by end of FY2027 |

### 19. Failure states

| Failure | System response |
|---|---|
| WhatsApp delivery fails for appointment confirmation | Retry via SMS. If SMS also fails, in-app alert to receptionist: "Patient not notified — please call to confirm." No silent failure. |
| Slot locking fails (DB unavailable) during concurrent booking | Fail the booking attempt cleanly with a retryable error. No double-booked slots are ever created silently. |
| Bulk reschedule partially fails (some appointments error mid-batch) | Completed items are not rolled back; failed items are listed in a post-action error report for manual handling. Partial success is acceptable; silent partial failure is not. |

### 20. Future considerations

- Embedded video call via Docco's own WebRTC layer (replaces the "bring your own link" teleconsultation model) — Phase 3.
- AI-predicted no-show risk per appointment (show overbooking recommendations) — Phase 3, `13_AI.md`.
- Payment-before-appointment enforcement for teleconsultation (via WhatsApp bot payment flow, `12_WhatsApp.md`).
- Google Calendar / Apple Calendar sync for doctor personal schedule awareness.
- Automated appointment waitlist — if a cancelled slot becomes available, notify waitlisted patients.

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| Should the system enforce a configurable free-follow-up period automatically (block fee for follow-ups within 7 days), or always leave fee decisions to staff? | Product + Clinical Advisory | Open — recommend: surface last paid date prominently, let fee decision remain with staff in Phase 1; automated enforcement in Phase 2 |
| Should walk-in patients who arrive without any pre-registered record be able to self-register at a kiosk? | Product | Open — kiosk/tablet mode tracked as Phase 2 feature |

### 22. Out of scope

- Prescription and clinical note creation — `08_EMR.md`
- Billing and receipt generation — `09_Billing.md`
- Video infrastructure — not owned by Docco in Phase 1
- Staff shift scheduling

---
*Module PRD 07 of 22. Next: `08_EMR.md`.*
