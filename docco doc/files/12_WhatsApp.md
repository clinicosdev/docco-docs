# Docco — Product Requirements Document
## 12. WhatsApp

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Communications Team
**Requirement ID prefix:** `WA`

---

### 1. Purpose

This module governs the WhatsApp Business Platform integration that serves as Docco's primary patient communication channel: automated transactional messages, the two-way conversational bot, broadcast/marketing messaging, and the per-clinic branded bot identity. WhatsApp is treated as a first-class platform surface, not a notification add-on.

### 2. Problem

Indian patients overwhelmingly prefer WhatsApp over app installation for any interaction with a clinic. Existing clinic software either lacks WhatsApp integration entirely or charges per-message for routine communication, creating a perverse incentive for clinics to under-communicate with patients (skip reminders to save cost), directly harming both patient outcomes and clinic revenue (missed follow-ups, no-shows).

### 3. Business value

Free, reliable WhatsApp communication is Docco's primary differentiated value proposition against incumbents and the core driver of the "Dost Doctor" referral mechanic (per `18_Marketplace.md` and growth strategy). Message deliverability and bot reliability directly determine whether a clinic perceives Docco as trustworthy infrastructure.

### 4. User value

A patient receives appointment confirmations, prescriptions, and reminders on the app they already use daily, in their preferred language, without installing anything new. A clinic communicates at scale without per-message anxiety, and patients can book, pay, and ask questions conversationally rather than navigating a separate portal.

### 5. Goals

- Deliver all routine transactional patient communication (confirmations, reminders, prescription delivery) via WhatsApp at zero marginal cost to the clinic.
- Provide a two-way conversational bot capable of intent classification for booking, payment, and common queries.
- Support clinic-level branding of the bot identity (name, not Docco's).
- Support broadcast messaging with audience filtering, as a distinct, metered capability from transactional messaging.

### 6. Non-goals

- This module does not define the AI intent classification model internals — see `13_AI.md`.
- This module does not define the content of any specific transactional message template beyond its trigger and purpose — message copy is a Design/Content deliverable referencing this PRD's event list.
- This module does not implement WhatsApp Business API account setup/verification tooling for clinics without an existing WhatsApp Business presence — tracked as an onboarding dependency, detailed separately.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Marketing/Growth | WhatsApp is the core viral and retention mechanic (review funnel, referrals) |
| Customer Success | WhatsApp delivery reliability is a top driver of perceived product quality |
| Compliance | Patient consent and opt-out handling must meet TRAI (Telecom Regulatory Authority of India) and Meta Business Platform policies |
| Engineering | Highest-volume, most latency-sensitive integration in the platform |

### 8. Primary users

All patients of any Docco-powered clinic, who receive and can respond to WhatsApp messages. Clinic staff who configure bot branding and review conversation logs.

### 9. Secondary users

Clinic Owners/Admins who configure broadcast campaigns and review messaging analytics.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `02_Organization.md` | Bot branding (name, identity) is an organization setting |
| `06_Patients.md` | Patient contact data is required for message delivery |
| `07_Appointments.md` | Appointment lifecycle events trigger messages |
| `08_EMR.md` | Prescription finalization triggers Rx delivery |
| `09_Billing.md` | Receipt/estimate generation triggers delivery and payment links |

| Depended on by | Reason |
|---|---|
| `13_AI.md` | The Gatekeeper Bot's intent classification is an AI engine capability surfaced through this module |
| `14_Analytics.md` | Messaging delivery/engagement metrics feed analytics reporting |

### 11. Business rules

- **WA-RULE-01:** All transactional messages directly resulting from a patient's own clinic interaction (appointment confirmation, prescription delivery, lab result notification, billing receipt, follow-up/medicine/vaccine reminders tied to their own care) are delivered at zero marginal cost to the organization, regardless of subscription plan tier.
- **WA-RULE-02:** Broadcast messages (campaigns, announcements not tied to an individual patient's specific care event) are a distinct message category, metered and billed separately per the organization's plan.
- **WA-RULE-03:** Every outbound message respects the patient's explicit opt-out status; a patient who has opted out receives zero further messages of any category except those legally/safety-mandated (e.g., a critical lab value alert may use an alternate channel, never silently ignored).
- **WA-RULE-04:** The bot identity (display name, profile image) is fully clinic-branded by default; "Docco" appears only in a minimal footer line on select message types (per Brand Guidelines), never as the primary sender identity.
- **WA-RULE-05:** Inbound messages are classified by intent (booking, payment, prescription request, lab results, general query, unclassified) before routing; unclassified messages are queued for staff response rather than receiving an automated reply that risks being clinically inappropriate.
- **WA-RULE-06:** A patient message containing or suggesting urgent/emergency medical need is never fully automated through to resolution — the bot's response for any plausibly urgent intent includes clear guidance to call the clinic directly or seek emergency care, in addition to any automated information provided.
- **WA-RULE-07:** Message delivery status (sent, delivered, read where available) is tracked and surfaced to staff for any message that requires a confirmed read (e.g., critical lab result delivery) to inform whether a fallback channel or phone call follow-up is warranted.
- **WA-RULE-08:** Rate limiting per clinic WhatsApp Business number complies with Meta's tier-based messaging limits; the platform manages this transparently — clinics are never exposed to raw Meta API errors.

### 12. User stories

**WA-001**
As a patient who just booked an appointment,
I want to receive an immediate WhatsApp confirmation with the clinic's location,
So that I know my booking succeeded and how to get there.

*Acceptance Criteria*
- Given an appointment is successfully created, When the confirmation is triggered, Then I receive a WhatsApp message within 10 seconds containing date, time, doctor name, clinic name, and a Google Maps link, branded with the clinic's bot identity.

**WA-002**
As a clinic Owner,
I want my WhatsApp bot to have my clinic's name, not "Docco",
So that my patients experience a cohesive, clinic-branded relationship.

*Acceptance Criteria*
- Given I configure a custom bot display name in organization settings, When the next message is sent to any patient, Then it appears from that configured name, not a generic or Docco-branded identity.

**WA-003**
As a patient wanting to book a follow-up appointment,
I want to message the clinic's WhatsApp number and have the bot understand my intent,
So that I can book without calling or installing an app.

*Acceptance Criteria*
- Given I send a message like "I need to see the doctor again next week," When the bot processes it, Then it correctly classifies booking intent and responds with available slot options.
- Given my message is ambiguous or the bot's confidence is below the classification threshold, When it cannot confidently classify intent, Then it is queued for staff response with a polite "checking with the clinic, someone will respond shortly" acknowledgment, rather than guessing.

**WA-004**
As a clinic Admin running a vaccination camp announcement,
I want to send a broadcast message to patients who visited in the last 6 months,
So that I reach a relevant, recent patient base without messaging everyone in our history.

*Acceptance Criteria*
- Given I compose a broadcast with a time-period filter (e.g., "last 6 months"), When I review the audience size before sending, Then I see an accurate count and can adjust the filter before confirming send.
- Given I send the broadcast, When delivery completes, Then I see delivery/read statistics and the message is correctly billed as a broadcast (metered), not transactional.

**WA-005**
As a patient who no longer wants to receive messages,
I want to opt out easily,
So that my preference is respected immediately.

*Acceptance Criteria*
- Given I reply "STOP" or use the WhatsApp-native opt-out mechanism, When my opt-out is processed, Then I receive zero further messages of any non-mandatory category, confirmed within the same conversation.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| Patient's WhatsApp number is also registered as a separate patient's family contact number (shared family phone) | Messages are addressed by patient name within the message body to reduce confusion, but delivery itself occurs to the shared number for both patients' relevant events — this is an accepted real-world constraint, not a system error. |
| Bot receives a message in a regional language not yet supported for intent classification | Falls back to a "we've received your message, someone will respond shortly" acknowledgment in the detected language if possible, queued for staff, rather than misclassifying. |
| Patient sends a message containing what appears to be a medical emergency description | Per WA-RULE-06, bot response always includes emergency guidance language regardless of classified intent confidence, and the message is simultaneously escalated to staff with high visibility, never solely automated. |
| Clinic's WhatsApp Business number messaging tier limit is reached due to unexpectedly high broadcast volume | Platform manages queueing transparently; remaining messages are sent as the tier window resets, with the clinic shown an accurate "X messages queued for delivery in next Y hours" status, not a silent failure. |
| Patient blocks the clinic's WhatsApp number directly within WhatsApp (not via the in-conversation opt-out) | Detected via delivery failure signals from the Meta API; patient's record is flagged as "unreachable via WhatsApp," prompting staff to confirm alternate contact preference (SMS fallback) rather than continuing to attempt silently-failing sends. |
| Two staff members are simultaneously responding to the same unclassified patient conversation | Conversation is locked to the first staff member who opens it for reply, shown to the second staff member as "currently being handled by [name]" to prevent duplicate or conflicting responses. |

### 14. Permissions

| Action | Owner/Admin | Doctor | Receptionist | Others |
|---|---|---|---|---|
| Configure bot branding | Yes | No | No | No |
| Send broadcast message | Yes | No | No (unless granted) | No |
| Respond to unclassified patient conversation | Yes | Yes | Yes | No |
| View conversation logs | Yes | Yes (own patients) | Yes | No |
| Configure message template content (where customizable) | Yes | No | No | No |

### 15. Validation

| Field | Validation rule |
|---|---|
| Bot display name | 2–25 characters (Meta Business Platform constraint), no special characters beyond standard punctuation |
| Broadcast audience filter | Valid time-period range, organization-scoped patient set only |
| Inbound message | No validation applied to patient input itself; classification confidence threshold is a configurable system parameter, not a patient-facing validation |

### 16. Notifications

This module *is* the notification delivery mechanism for most other modules; its own internal notifications to staff are:

| Event | Channel | Recipient |
|---|---|---|
| Unclassified conversation awaiting response | In-app | Staff with response permission |
| Broadcast delivery complete | In-app | The staff member who sent it |
| WhatsApp number messaging tier limit approaching | In-app | Owner, Admin |
| Patient opted out | In-app (logged, low-priority) | Owner, Admin |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `whatsapp.message_sent` | category (transactional/broadcast), message_type | Volume and cost tracking |
| `whatsapp.message_delivered` | latency_seconds | Delivery reliability monitoring |
| `whatsapp.message_read` | time_to_read_minutes | Engagement tracking |
| `whatsapp.inbound_classified` | intent, confidence_score | Bot effectiveness tuning |
| `whatsapp.inbound_unclassified` | — | Bot coverage gap identification |
| `whatsapp.opt_out` | category at time of opt-out | Compliance and reach tracking |
| `whatsapp.broadcast_sent` | audience_size, filter_criteria | Marketing feature usage |

### 18. Success metrics

| Metric | Target |
|---|---|
| Transactional message delivery rate | ≥ 98% |
| Median delivery latency (event trigger to message sent) | ≤ 10 seconds |
| Bot intent classification accuracy (booking/payment/query) | ≥ 85% |
| Unclassified-to-staff-response median time | ≤ 15 minutes during clinic operating hours |
| Patient opt-out rate | ≤ 2% of total reachable patients |
| % of clinics actively using broadcast within 90 days | ≥ 30% |

### 19. Failure states

| Failure | System response |
|---|---|
| Meta WhatsApp Business API outage (platform-wide) | Automatic fallback to SMS for transactional messages classified as time-sensitive (appointment reminders, critical results); broadcast messages are queued, not sent via fallback, given cost and consent-scope differences. |
| Bot intent classification service (AI engine) unavailable | All inbound messages are routed to the unclassified staff queue rather than blocked or dropped; patient-facing experience degrades gracefully to "a person will respond" rather than failing silently. |

### 20. Future considerations

- Multi-language bot conversation support beyond the initial language set (Hindi, English, plus top regional languages by clinic geography).
- Rich interactive message types (WhatsApp Flows) for structured booking/intake forms within the conversation itself.
- Voice note transcription for patients who prefer speaking over typing.

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| What is the exact intent classification confidence threshold below which a message is routed to staff rather than auto-responded? | Product + AI/ML | Open — requires tuning period with real conversation data post-launch |
| Should broadcast messaging have a hard monthly cap even on paid tiers to prevent clinics from being perceived as spammy by patients (protecting the clinic's own WhatsApp number reputation)? | Product + Compliance | Open — recommend a soft warning at high volume, not a hard cap, with clear guidance on best practices |

### 22. Out of scope

- WhatsApp Business API account setup/verification process for clinics — operational onboarding concern, not a product requirement in this document
- SMS-specific message content and delivery mechanics beyond the stated fallback role — see `15_Notifications.md`

---

*Module PRD 12 of 22. Cross-references: `02_Organization.md`, `06_Patients.md`, `07_Appointments.md`, `08_EMR.md`, `09_Billing.md`, `13_AI.md`, `15_Notifications.md`.*
