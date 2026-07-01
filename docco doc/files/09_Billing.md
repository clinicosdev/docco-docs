# Docco — Product Requirements Document
## 09. Billing

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Finance Team
**Requirement ID prefix:** `BIL`

---

### 1. Purpose

The Billing module governs the creation, management, and lifecycle of all financial transactions within a clinic: receipts, GST-compliant invoices, cost estimates, payment tracking, patient dues, and the financial audit trail. It is the revenue accountability layer of the Docco platform.

### 2. Problem

Most Indian clinics operate with zero financial record integrity: paper receipt books, Tally entries made weekly if at all, no patient due tracking, no service-level revenue visibility, and no protection against staff manipulating or deleting receipts. When a doctor asks "how much did we collect this month from cardiology vs general OPD?", the answer is a best guess. This is not a small inconvenience — it is a material business risk.

### 3. Business value

Billing is the second most-used module daily (after Appointments). It is also a direct upsell lever: a clinic that trusts Docco with their billing is substantially more retained than one using a parallel system. GST compliance is a deal-qualifier for corporate and enterprise clinics.

### 4. User value

A receptionist can generate a GST-compliant receipt in under 30 seconds at patient checkout. The doctor or owner can see a real-time revenue breakdown by service, doctor, or branch at any time. Outstanding dues are tracked automatically with patient-facing reminders sent via WhatsApp.

### 5. Goals

- GST-compliant receipt generation (CGST + SGST or IGST) in under 30 seconds.
- Service-level revenue tracking with real-time dashboard (no Excel exports required for day-end).
- Cost estimate workflow: create, share, redeem to receipt.
- Patient dues tracking with automated WhatsApp reminders.
- Append-only receipts — cancellation creates a credit note, never modifies the original.
- Audit trail on every billing action with actor, timestamp, and before/after state.
- Payment mode tracking: cash, UPI, card, insurance, credit (due).

### 6. Non-goals

- Docco's own subscription billing of the organization (separate commercial system).
- Pharmacy-specific billing (handled in `10_Inventory.md` as pharmacy sales receipts, which are a subtype of BIL receipt).
- Lab-specific billing (handled in `11_Lab.md`, similarly a subtype of BIL receipt).
- Payroll, expense tracking, and full clinic P&L (these are Phase 2 Finance module enhancements, tracked in `14_Analytics.md` and Future Considerations).

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Receptionists/Billing staff | Speed, accuracy, receipt format quality |
| Clinic owners | Revenue visibility, anti-fraud controls |
| Accountants | GST reports, daily/monthly summaries, audit readiness |
| Finance (Docco) | Billing module adoption correlates with retention |

### 8. Primary users

Receptionists and billing staff generating receipts at patient checkout. Accountants reviewing daily and monthly reports. Clinic owners reviewing revenue dashboards.

### 9. Secondary users

Doctors viewing patient-specific billing history for clinical context. Patients receiving receipt PDFs via WhatsApp.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `06_Patients.md` | Every receipt is linked to a patient_id |
| `07_Appointments.md` | Most receipts are linked to an appointment_id |
| `03_Workspace.md` | Receipts are branch-scoped for multi-location revenue split |
| `05_RBAC.md` | Billing access is role-gated; void/cancel requires elevated permissions |
| `12_WhatsApp.md` | Receipt PDF delivery to patient |
| `16_Settings.md` | GST configuration, service catalog, receipt template settings |

| Depended on by | Reason |
|---|---|
| `14_Analytics.md` | Billing data is the source for all financial analytics |
| `10_Inventory.md` | Pharmacy dispense generates a BIL receipt |
| `11_Lab.md` | Lab test billing generates a BIL receipt |

### 11. Business rules

- **BIL-RULE-01:** A receipt is append-only once finalized. Modifications are not permitted. The only permitted post-finalization action is cancellation, which generates a Credit Note (a new record referencing the original) rather than modifying the original receipt.
- **BIL-RULE-02:** Every receipt has a system-generated, sequential, unique receipt number within the organization. The format is configurable (e.g., `RCPT-2026-0001`) but the number itself is immutable once assigned.
- **BIL-RULE-03:** GST calculation is automatic based on the organization's configured GSTIN and the service's configured GST rate. Intra-state transactions apply CGST + SGST; inter-state apply IGST. The GST calculation is never manually overridable on an individual receipt — only the service-level GST rate configuration can be changed.
- **BIL-RULE-04:** A receipt can record multiple payment modes (e.g., ₹300 cash + ₹200 UPI) summing to the total amount. Partial payment creates a patient due for the balance automatically.
- **BIL-RULE-05:** A patient due is created whenever the sum of payments recorded on a receipt is less than the receipt total. The due is tracked as an outstanding balance on the patient's account, visible to staff at every subsequent visit.
- **BIL-RULE-06:** A cost estimate has its own lifecycle: `draft → sent → accepted → redeemed | expired | cancelled`. Only `accepted` estimates can be redeemed. Redeeming an estimate creates a receipt and marks the estimate as `redeemed` — a single estimate can only be redeemed once.
- **BIL-RULE-07:** Cancelling a receipt voids the financial transaction for accounting purposes. The cancellation, along with its reason, is stored immutably. A cancellation reason is mandatory for any receipt cancellation.
- **BIL-RULE-08:** The daily collection report is auto-generated at midnight for the previous calendar day and is accessible to Owner and Admin roles. It shows receipts by service category, payment mode, and staff member who created the receipt.
- **BIL-RULE-09:** Receipts cannot be backdated to a date earlier than the associated appointment date. They can be created for the same day as the appointment or any subsequent day (e.g., a patient paying their balance the next day).

### 12. User stories

**BIL-001**
As a receptionist checking out a patient,
I want to generate a GST receipt in under 30 seconds,
So that patient checkout is never a bottleneck at the end of a consultation.

*Acceptance Criteria*
- Given I open the billing screen for a completed appointment, When the patient's service charges are pre-populated from the configured service catalog, Then I need only verify amounts and select payment mode before generating the receipt.
- Given I select UPI as payment mode and enter the UPI reference number, When I finalize the receipt, Then the receipt is created, the patient's due is computed (if any balance), and the receipt PDF is sent to the patient's WhatsApp within 60 seconds.
- Given the receipt is for a GST-registered organization, When the receipt is generated, Then it includes GSTIN, HSN/SAC code per service, CGST and SGST amounts broken out correctly.

**BIL-002**
As a clinic accountant reviewing end-of-day collections,
I want to see a service-wise revenue summary without downloading an Excel file,
So that I can close the day's accounts in under 5 minutes.

*Acceptance Criteria*
- Given I access the billing dashboard, When I select "Today's Summary," Then I see total collection broken down by service, payment mode, and doctor/receptionist who generated the receipt.
- Given I select a date range (e.g., this month), When results load, Then the same breakdown is available for the entire period without export.

**BIL-003**
As a doctor presenting a treatment plan to a patient,
I want to create a cost estimate showing the expected charges,
So that the patient has transparent financial information before committing to treatment.

*Acceptance Criteria*
- Given I create an estimate with services listed and amounts, When I share it, Then the patient receives a formatted PDF via WhatsApp showing itemized charges and an "Accept" option (for online acceptance — Phase 2; in Phase 1, acceptance is marked by staff on the patient's behalf).
- Given the patient accepts the estimate, When I redeem it against a receipt, Then the receipt is pre-populated with the estimate's line items, reducing re-entry effort.

**BIL-004**
As a clinic Owner,
I want to be notified when a receipt is cancelled, especially for large amounts,
So that I can detect potential fraud or errors early.

*Acceptance Criteria*
- Given any receipt is cancelled, When the cancellation is saved, Then an audit log entry is created showing the cancelling staff member, the original receipt amount, and the cancellation reason.
- Given a cancellation involves an amount above a configurable threshold (e.g., ₹5,000), When it occurs, Then the Owner and all Admins receive an in-app notification immediately.

**BIL-005**
As a receptionist at a patient's follow-up visit,
I want to see immediately that this patient has an outstanding balance from their last visit,
So that I can collect the due without needing to search for it.

*Acceptance Criteria*
- Given a patient has an outstanding due, When any staff member opens that patient's profile or appointment screen, Then a clearly visible "Outstanding due: ₹[amount]" banner is shown in the patient context.
- Given I record payment of the outstanding due, When I save, Then the due is marked cleared and the banner disappears for subsequent visits.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| Receipt created, WhatsApp delivery fails, then patient asks for receipt during same session | Fallback: receipt PDF can be printed or downloaded as a standalone PDF from the receipt detail screen. WhatsApp failure never removes the ability to give the patient their receipt. |
| Duplicate payment attempt (receptionist submits twice due to slow connection) | Idempotency key on receipt creation endpoint prevents duplicate receipts. Second submission returns the already-created receipt, not a new one. |
| GST rate for a service is changed after receipts have already been generated at the old rate | Existing receipts are immutable — they retain the GST rate at the time of generation. Only new receipts use the updated rate. Historical reports clearly show the rate applied on each receipt. |
| Patient pays an old due via cash but the original receipt's appointment doctor has since left the organization | The payment is recorded against the patient's account and the original receipt. Attribution to the departed doctor's name on the original is preserved; the payment record attributes to the staff member who collected it today. |
| Estimate is redeemed against a receipt but the patient's appointment was for less than the estimate total (e.g., one procedure not performed) | Estimate redemption is partial — line items can be deselected at redemption time. The unredeemed portion of the estimate can either be left as is (no second redemption) or the estimate is cancelled and a new one created for the remaining items. |
| Organization's GSTIN is not configured when staff tries to generate a receipt | Non-GST receipts are supported (plain receipt without GST breakdown). A persistent Settings reminder is shown to the Owner/Admin to configure GSTIN if GST billing is required. Billing is never blocked. |
| Cancellation of a receipt that was already used to redeem a patient's estimate | The credit note is created normally. The linked estimate moves back from `redeemed` to `accepted` status, making it available for re-redemption. |
| Daily report auto-generation fails (midnight job failure) | The report is generated on next successful job run; it is not lost. Staff see "Report generation delayed" message in the billing dashboard with the next expected generation time. |
| Receipt generated for an amount of ₹0 (e.g., free follow-up visit) | Zero-rupee receipts are valid. They document that a clinical encounter occurred with zero financial transaction — important for accurate patient visit tracking. |

### 14. Permissions

| Action | Owner | Admin | Doctor | Receptionist | Accountant | Viewer |
|---|---|---|---|---|---|---|
| Create receipt | Yes | Yes | No | Yes | Yes | No |
| View receipt | Yes | Yes | Yes (own patients) | Yes | Yes | If granted |
| Cancel receipt | Yes | Yes | No | No (see below) | Yes (with approval) | No |
| Cancel receipt > threshold | Yes | Yes (with audit) | No | No | No | No |
| Create cost estimate | Yes | Yes | Yes | Yes | No | No |
| Edit draft estimate | Yes | Yes | Yes | Yes | No | No |
| Mark estimate accepted | Yes | Yes | No | Yes | No | No |
| Redeem estimate to receipt | Yes | Yes | No | Yes | Yes | No |
| View daily/monthly reports | Yes | Yes | No | No | Yes | No |
| Configure service catalog | Yes | Yes | No | No | No | No |
| Configure GST settings | Yes | Yes | No | No | No | No |
| Export billing data | Yes | Yes | No | No | Yes | No |
| Record due payment | Yes | Yes | No | Yes | Yes | No |

*Note: Receptionist cannot cancel receipts to prevent unauthorized revenue manipulation. This is a deliberate separation of duties.*

### 15. Validation

| Field | Rule |
|---|---|
| Receipt amount | Must equal sum of line items + GST; cannot be zero except for explicitly zero-value receipts |
| Payment amount(s) | Sum of all payment mode amounts must equal receipt total; partial sum creates a due automatically |
| UPI reference number | Free text; not validated against actual UPI system (out of scope); stored as-is |
| GST rate per service | Must match valid Indian GST rate enum: 0%, 5%, 12%, 18%, 28% |
| GSTIN | 15-character alphanumeric; validated against GSTIN format regex |
| Cancellation reason | Required; minimum 10 characters |
| Estimate validity period | Cannot be zero days; cannot exceed 365 days |

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Receipt finalized | WhatsApp PDF to patient; in-app to billing staff | Patient, Staff |
| Receipt cancelled (above threshold) | In-app | Owner, all Admins |
| Cost estimate shared | WhatsApp PDF | Patient |
| Patient due created | In-app banner at next patient interaction | Reception/billing staff |
| Outstanding due reminder | WhatsApp to patient (configurable frequency) | Patient |
| Daily collection report ready | In-app + email | Owner, Admin, Accountant |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `billing.receipt_created` | total_amount, payment_modes[], has_gst, service_count | Revenue tracking |
| `billing.receipt_cancelled` | amount, reason_category | Fraud/error monitoring |
| `billing.due_created` | amount, due_type | Accounts receivable tracking |
| `billing.due_cleared` | days_to_clear | Collection efficiency |
| `billing.estimate_created` | item_count, total_amount | Estimate workflow adoption |
| `billing.estimate_redeemed` | days_to_redemption | Estimate conversion rate |
| `billing.payment_mode_used` | mode (cash/upi/card/insurance) | Payment preference tracking |

### 18. Success metrics

| Metric | Target |
|---|---|
| Median receipt creation time (opening billing screen → receipt finalized) | ≤ 30 seconds |
| Receipt PDF WhatsApp delivery success rate | ≥ 97% |
| % of receipts with correct GST breakdown (for GST-registered orgs) | 100% |
| Outstanding due collection rate within 30 days | ≥ 70% |
| Cancellation rate (cancelled receipts / total receipts) | Track as fraud signal — alert if > 5% for any individual staff member |

### 19. Failure states

| Failure | System response |
|---|---|
| WhatsApp delivery of receipt PDF fails | Print/download fallback always available; no receipt is lost due to delivery failure. |
| Receipt number sequence conflict (concurrent creation) | Database-level sequence constraint prevents duplicates; the losing concurrent request is retried with the next sequence number automatically. |
| Daily report job fails at midnight | Retry within 1 hour; report still generated for the day; no permanent loss. |

### 20. Future considerations

- Full clinic P&L: salary input, utility expense tracking, net profitability per month — Phase 2.
- DoccoPay integration: embedded patient lending/BNPL — patient pays in EMI, clinic receives full amount — Phase 2.
- Insurance claim management: pre-authorization, claim submission, settlement tracking — Phase 3.
- Multi-currency support for NRI patients and international hospital chains — Phase 3.
- GST return filing integration (GSTR-1 export directly from Docco) — Phase 2.

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| Should receptionists be able to request a receipt cancellation that requires an Admin to approve (two-person authorization for large cancellations)? | Product + Finance | Open — recommend for Phase 2 as configurable workflow |
| Should patient dues automatically trigger WhatsApp reminders, or should clinics manually trigger due reminders? | Product | Open — recommend: auto-reminders at day 3, 7, and 14 post-due-creation, configurable off by clinic |

### 22. Out of scope

- Pharmacy sales receipts — generated by `10_Inventory.md` as a BIL receipt subtype
- Lab billing — generated by `11_Lab.md` as a BIL receipt subtype
- Docco platform subscription billing — separate commercial system

---
*Module PRD 09 of 22. Next: `10_Inventory.md`.*
