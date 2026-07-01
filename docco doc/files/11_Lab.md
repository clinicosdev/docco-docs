# Docco — Product Requirements Document
## 11. Lab

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Clinical Team
**Requirement ID prefix:** `LAB`

---

### 1. Purpose

The Lab module governs the end-to-end workflow of laboratory testing within a clinic: in-house test execution, order management, result entry, report generation and delivery, partner lab integration, and DICOM radiology image handling. It links seamlessly to the EMR (orders originate from prescriptions) and Billing (lab tests are billable services).

### 2. Problem

Lab results are the most commonly lost document in Indian clinical practice. A doctor orders a CBC, the patient visits a third-party lab, the result comes back on paper or WhatsApp, the doctor never sees it unless the patient remembers to show it at the follow-up, and it is never attached to any structured clinical record. This is a clinical safety failure and a workflow inefficiency that Docco can eliminate by becoming the single place where all results — whether from an in-house lab or a partner lab — are received, stored, and surfaced.

### 3. Business value

Lab module adoption at clinics with in-house labs generates direct revenue (lab billing goes through Docco). Even for clinics without in-house labs, partner lab integration generates referral revenue potential and dramatically increases the clinical value of the patient's Docco record (driving retention).

### 4. Goals

- Lab order creation from a prescription with one click.
- In-house lab: result entry, report PDF generation, result delivery to patient's WhatsApp.
- Partner lab integration: order dispatch, result receipt via webhook, auto-link to patient record.
- DICOM support for radiology images (X-ray, MRI, CT): secure storage, viewer link, report attachment.
- Lab results surfaced in the prescription pad context when available.

### 5. Non-goals

- Lab equipment (analyzer) direct integration (HL7 feed from analyzers) — Phase 2.
- Full laboratory information system (LIS) for standalone diagnostic labs (Docco serves clinic-attached labs, not independent labs as the primary business model).

### 6. Dependencies

| Depends on | Reason |
|---|---|
| `06_Patients.md` | Every lab order references a patient_id |
| `07_Appointments.md` | Most lab orders are linked to an appointment |
| `08_EMR.md` | Orders originate from prescriptions; results surface in the pad |
| `09_Billing.md` | Lab tests are billable; lab receipt is a BIL subtype |
| `12_WhatsApp.md` | Results and reports delivered to patient |

| Depended on by | Reason |
|---|---|
| `08_EMR.md` | Prescription pad surfaces pending and received results |
| `14_Analytics.md` | Lab test volume and turnaround time analytics |

### 7. Business rules

- **LAB-RULE-01:** A lab order is always linked to a patient. It may optionally be linked to an appointment and/or a prescription. A standalone lab order (without an appointment) is supported for walk-in sample collection.
- **LAB-RULE-02:** Lab results, once entered and confirmed, are immutable. Corrections require a new result record flagged as "Amendment" referencing the original, identical to the prescription amendment pattern in `08_EMR.md`.
- **LAB-RULE-03:** A lab report PDF, once generated, is stored immutably in the file system. Amendments generate a new PDF; the original PDF is retained.
- **LAB-RULE-04:** Lab results are delivered to the patient's WhatsApp automatically when the result is confirmed, if the patient has a phone on record and WhatsApp delivery is enabled.
- **LAB-RULE-05:** DICOM files are stored in S3 with a time-limited signed viewer URL generated on access. DICOM files are never served via direct public URLs. Viewer URLs expire in 24 hours.
- **LAB-RULE-06:** A lab order for a partner lab triggers a notification to the patient with instructions for where to go for sample collection. This notification is templated and configurable per partner lab.
- **LAB-RULE-07:** A result received from a partner lab via webhook must be matched to an existing open lab order. If no open order is found (patient ID or order ID mismatch), the result is quarantined in an unmatched results queue visible to the Admin for manual matching.

### 8. User stories

**LAB-001**
As a doctor ordering lab tests from a prescription,
I want to add investigation orders with one click from the prescription pad,
So that the lab order is created and billed without re-entry.

*Acceptance Criteria*
- Given I type "CBC" in the investigations field of the prescription pad, When I select it from the dropdown, Then a lab order is simultaneously created and a lab billing receipt line is added — I do not need to visit a separate lab module screen.
- Given the order is created, When the lab technician opens the lab module, Then the order appears in their worklist with patient name, test name, and ordering doctor.

**LAB-002**
As a lab technician entering results for a blood test,
I want to enter values for each parameter with reference ranges shown,
So that I can flag abnormal values accurately.

*Acceptance Criteria*
- Given I open a pending CBC order, When I enter the Hemoglobin value of 8.5 g/dL, Then the system automatically flags it as "Low" based on the configured reference range (e.g., 12–16 g/dL for female) and highlights it in the report.
- Given all parameters are entered and I confirm the result, When I save, Then the report is generated as a PDF, delivered to the patient's WhatsApp within 60 seconds, and the result appears in the ordering doctor's notification feed.

**LAB-003**
As a doctor in the consultation,
I want to see a patient's pending and received lab results within the prescription pad,
So that I don't need to switch to a different screen mid-consultation.

*Acceptance Criteria*
- Given a patient has a pending CBC order from last week and a received Lipid Profile result, When I open their prescription pad, Then a "Lab Results" panel shows both: the pending order (status: awaiting result) and the received result (with abnormal flags highlighted).
- Given I click the received result, When the detail view opens, Then I see the full results with reference ranges and the report PDF download option — without leaving the prescription pad context.

**LAB-004**
As a clinic Admin,
I want to configure a partner lab integration so that orders dispatched to that lab trigger patient notification,
So that patients know where to go for sample collection without staff having to call each patient.

*Acceptance Criteria*
- Given I configure "Metropolis Lab" as a partner lab with their branch address and contact, When a doctor orders a test and assigns it to Metropolis, Then the patient receives a WhatsApp message: "Your lab test has been ordered at Metropolis Lab, [address]. Please carry this token: [order ID]."

### 9. Edge cases

| Edge case | Expected behavior |
|---|---|
| Lab result received from partner lab but patient ID in the webhook doesn't match any patient | Result stored in unmatched queue. Admin notified. Admin can manually match to the correct patient or reject the result with a log note. |
| Radiology image (DICOM) upload exceeds 500MB (large CT scan) | Upload is supported via chunked/multipart upload. A progress indicator is shown. The viewer URL is available only after the full upload completes. |
| Doctor deletes an investigation from a prescription that already has a dispatched lab order | The lab order remains open — a prescription amendment does not auto-cancel a lab order. The lab technician or Admin must explicitly cancel the lab order, with a mandatory reason. |
| Result enters for a patient who has since been archived | Result is stored against the patient record (which remains in the database per PAT-RULE-05). The doctor is notified. The archived patient's record remains accessible for clinical review. |
| Two results submitted for the same lab order (e.g., technician submits twice) | Second submission is blocked with: "Result already entered for this order. Create an Amendment if a correction is needed." |

### 10. Permissions

| Action | Owner | Admin | Doctor | Lab Technician | Receptionist | Nurse |
|---|---|---|---|---|---|---|
| Create lab order | Yes | Yes | Yes | No | Yes (standalone only) | No |
| View lab order worklist | Yes | Yes | Yes | Yes | Yes | Yes |
| Enter/confirm lab result | Yes | Yes | No | Yes | No | No |
| Amend lab result | Yes | Yes | No | Yes (own, same day) | No | No |
| Upload DICOM | Yes | Yes | No | Yes | No | No |
| View lab results | Yes | Yes | Yes | Yes | Yes | Yes |
| Configure partner labs | Yes | Yes | No | No | No | No |
| Configure test catalog | Yes | Yes | No | Yes | No | No |

### 11. Validation

| Field | Rule |
|---|---|
| Lab test name | Must match test catalog or free-text with "not in catalog" flag |
| Result values | Numeric or text per test parameter type; reference ranges configured per test |
| DICOM upload | DICOM file format validation; max 2GB per file; chunked upload required above 100MB |
| Partner lab webhook signature | HMAC-SHA256 signature validated before processing any inbound result |

### 12. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Lab order created | In-app (lab worklist) | Lab technician |
| Lab result received (in-house) | WhatsApp PDF; in-app to doctor | Patient, Ordering doctor |
| Lab result received (partner) | WhatsApp to patient; in-app to doctor | Patient, Ordering doctor |
| Unmatched result from partner | In-app | Admin |
| Lab order pending > 48 hours | In-app | Ordering doctor, Admin |

### 13. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `lab.order_created` | source (prescription/standalone), test_type, partner (bool) | Order volume tracking |
| `lab.result_entered` | turnaround_hours, has_abnormal_flags | Quality and speed metrics |
| `lab.result_delivered_whatsapp` | — | Patient communication reach |
| `lab.unmatched_result_received` | partner_lab_name | Integration reliability |

### 14. Success metrics

| Metric | Target |
|---|---|
| Lab result WhatsApp delivery success rate | ≥ 97% |
| Unmatched result rate (partner lab) | ≤ 1% of all partner results received |
| Median in-house lab turnaround (order created → result confirmed) | Tracked as a clinic operational metric; no Docco target |
| DICOM viewer load time (after signed URL generation) | ≤ 3 seconds for standard X-ray; ≤ 10 seconds for CT/MRI |

### 15. Future considerations

- HL7 ORU message feed from lab analyzers (direct result import without manual entry) — Phase 2.
- AI-assisted lab report summarization ("Hemoglobin 8.5 — likely iron deficiency anemia — suggest ferritin and iron studies") — Phase 3, `13_AI.md`.
- Home sample collection booking workflow (Phlebotomist dispatch) — Phase 2.

### 16. Open questions

| Question | Owner | Status |
|---|---|---|
| Should abnormal flag severity (critical vs borderline) trigger different notification urgency levels (e.g., critical lab value triggers a phone call, not just WhatsApp)? | Product + Clinical Advisory | Open |

### 17. Out of scope

- Standalone diagnostic lab LIS (Docco serves clinic-attached labs only in Phase 1)
- Lab equipment calibration records
- Quality control (QC) sample tracking

---
*Module PRD 11 of 22. Next: `12_WhatsApp.md`.*
