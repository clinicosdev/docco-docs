# Docco — Product Requirements Document
## 08. EMR / Prescriptions

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Clinical Team
**Requirement ID prefix:** `EMR`

---

### 1. Purpose

The EMR module is the clinical core of Docco. It governs the prescription pad, clinical notes, case summaries, specialty-specific examination templates, drug interaction checking, pediatric dosing calculations, vital sign recording, and ABDM health record sync. It is where a doctor spends most of their time during an active consultation.

### 2. Problem

Existing Indian clinic EMR tools force doctors to choose between speed (fast, but clinically shallow — just drug name and dose) and completeness (full SOAP notes, but so slow that doctors abandon it mid-consultation and fall back to paper). The fundamental design error is treating clinical documentation as a form-filling exercise rather than as a tool that should produce a complete, shareable, legally defensible record in the same or less time than writing on paper.

### 3. Business value

EMR depth (how many fields a doctor fills per consultation) is the strongest predictor of Docco platform stickiness — a doctor who has built 3 months of structured clinical history in Docco faces enormous switching cost. Every additional structured field captured is a unit of retention.

### 4. User value

A doctor can complete a consultation note and prescription in under 2 minutes for a routine visit. The drug interaction checker catches dangerous combinations before save. Pediatric dosing is auto-calculated. The case summary builds itself over time, giving any doctor picking up the case an instant narrative of the patient's journey.

### 5. Goals

- Specialty-specific pad configuration active within 30 seconds of onboarding (preset templates).
- Prescription creation (chief complaint, diagnosis with ICD-10/11 code, drugs with interaction check, investigations, advice) completable in under 2 minutes for a routine consultation.
- Append-only prescription records (corrections create amendments, not overwrites).
- Auto-calculated pediatric drug doses (weight-based, per pharmacy reference data).
- Drug-drug and drug-allergy interaction check on every prescription before finalization.
- AI-assisted SOAP note generation and case summary (via `13_AI.md`).
- WHO growth chart auto-printed on pediatric prescriptions.
- ABDM-compliant FHIR record sync on every finalized prescription where the patient has a verified ABHA ID.
- Offline prescription creation with guaranteed sync on reconnect.

### 6. Non-goals

- Drug dispensing and pharmacy inventory — `10_Inventory.md`.
- Lab order dispatch and result management — `11_Lab.md`.
- Billing and receipt generation — `09_Billing.md`.
- AI scribe architecture and voice processing — `13_AI.md` (this module specifies what the AI produces; `13_AI.md` specifies how).

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Doctors | Speed, completeness, drug safety, specialty fit |
| Compliance/Legal | Append-only records, ICD coding, ABDM sync |
| Patients (indirect) | Prescription PDF quality, WhatsApp delivery |
| Engineering (Clinical team) | Prescription is the most structurally complex entity in the schema |

### 8. Primary users

Doctors writing prescriptions and clinical notes. Nurses entering pre-consultation vitals and nursing notes.

### 9. Secondary users

Admins configuring EMR templates. Pharmacists viewing (read-only) prescriptions for dispense verification. Patients receiving the PDF via WhatsApp.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `06_Patients.md` | Every prescription is linked to a patient_id |
| `07_Appointments.md` | Every prescription is linked to an appointment_id |
| `05_RBAC.md` | Prescription creation is restricted to Doctor role and above |
| `13_AI.md` | Drug interaction check, SOAP generation, case summary, AI scribe |
| `12_WhatsApp.md` | Prescription PDF delivery to patient |
| `22_Integrations.md` | ABDM FHIR sync on finalization |

| Depended on by | Reason |
|---|---|
| `09_Billing.md` | Prescriptions trigger billing workflow |
| `11_Lab.md` | Lab orders within a prescription trigger the Lab module |
| `10_Inventory.md` | Prescription drugs trigger pharmacy dispense workflow |
| `14_Analytics.md` | Prescription data populates clinical analytics |

### 11. Business rules

- **EMR-RULE-01:** A prescription is always linked to exactly one appointment. A prescription cannot exist without an appointment. A standalone prescription (without a prior appointment) is not supported in Phase 1.
- **EMR-RULE-02:** Once a prescription is finalized, it is immutable. Corrections are handled by creating an Amendment — a new prescription record linked to the original via `supersedes_id`. The original record is never modified. Both the original and amendment are visible in the patient's clinical history, clearly labeled.
- **EMR-RULE-03:** A prescription cannot be finalized without at least one of: a diagnosis entered, a drug prescribed, an investigation ordered, or an advice/note written. A completely empty prescription cannot be saved or sent.
- **EMR-RULE-04:** Drug interaction checking is mandatory and runs synchronously before finalization. A `major` severity interaction blocks finalization until the doctor provides an explicit clinical override reason (stored in the prescription record). A `moderate` severity shows a warning but does not block. An `info` severity shows a passive notice only.
- **EMR-RULE-05:** Drug-allergy crosscheck runs simultaneously with drug interaction check. If a prescribed drug matches a documented patient allergy, it is treated as equivalent to a `major` interaction — same override requirement.
- **EMR-RULE-06:** A finalized prescription generates a PDF immediately and sends it to the patient's WhatsApp within 60 seconds of finalization, if the patient has a phone number on record and WhatsApp delivery is enabled for the organization.
- **EMR-RULE-07:** Specialty data (ophthalmology exam fields, dental chart, orthopedic examination findings) is stored in a `specialty_data JSONB` field on the prescription record, keyed by specialty slug. This allows unlimited specialty-specific field extension without schema changes.
- **EMR-RULE-08:** The prescription PDF is always rendered with the clinic's configured letterhead (doctor name, qualifications, MCI registration number, clinic name and address). The Docco watermark ("Powered by Docco") appears only in the footer, below the clinic's content.
- **EMR-RULE-09:** Pediatric dose calculation is non-binding — it computes a recommended dose from patient weight and the drug's dosing reference data, but the doctor always enters the final dose manually. The calculated suggestion is shown alongside the input, not auto-filled.
- **EMR-RULE-10:** A case summary is maintained at the patient level (not per-appointment). It is updated either manually by the doctor or auto-generated by AI at finalization. Each version of the case summary is version-controlled (previous versions are accessible in history). The active case summary is the most recent version.
- **EMR-RULE-11:** Nursing notes are a distinct record type (not a prescription field). They are written by Nurse role only, linked to the active IPD admission or OPD appointment. Nursing notes are not visible on the prescription PDF — they are clinical staff documentation only.
- **EMR-RULE-12:** Blank prescriptions (finalized with zero clinical content by accident or technical error) must be explicitly cancellable by the doctor or admin within the same calendar day of creation, with a mandatory cancellation reason. After that day, even blank prescriptions are immutable per EMR-RULE-02.

### 12. User stories

**EMR-001**
As a doctor beginning a consultation,
I want my specialty's specific examination fields to be pre-loaded without any setup on my end,
So that I can focus on the patient, not configuring software.

*Acceptance Criteria*
- Given my organization was set up with specialty "Pediatrics," When I open the prescription pad for a new appointment, Then I see pediatric-specific fields: chief complaint, growth/weight-for-age indicator, immunization status, and feeding history — not generic fields I have to navigate around.
- Given I am a doctor at a multi-specialty clinic without a preset, When I open the pad, Then I can select a specialty context per-consultation from a dropdown that reconfigures the visible examination fields within 1 second.

**EMR-002**
As a pediatric doctor prescribing Amoxicillin,
I want the system to calculate the weight-based dose automatically,
So that I don't have to manually do the math for a busy day of 60 patients.

*Acceptance Criteria*
- Given the patient's weight is recorded in their vitals and I select Amoxicillin, When I focus the dose field, Then a dose calculation suggestion appears: "Recommended: 50mg/kg/day = [calculated dose] mg/day. Suggestion: 250mg TDS" based on pharmacy reference data.
- Given the calculated suggestion is shown, When I enter a different dose manually, Then the suggestion is dismissed and my manually entered dose is used. The system never auto-fills the dose without my explicit action.

**EMR-003**
As a doctor prescribing a patient who is on Warfarin,
I want the system to warn me immediately if I add a drug that interacts with Warfarin,
So that I catch dangerous interactions before finalizing.

*Acceptance Criteria*
- Given the patient has Warfarin in their active medication history or on the current prescription, When I add Aspirin (a major interaction), Then the interaction check fires immediately (not on submit — inline as the drug is added) and shows a major severity alert with the clinical description.
- Given the alert is shown, When I try to finalize the prescription without addressing it, Then finalization is blocked with message "Major drug interaction detected. Enter a clinical override reason to proceed."
- Given I enter an override reason and confirm, When the prescription is finalized, Then the override reason is stored on the prescription record and visible in the audit trail.

**EMR-004**
As a doctor finishing a consultation,
I want the prescription PDF to be automatically sent to the patient's WhatsApp,
So that the patient always has their prescription without needing to carry paper.

*Acceptance Criteria*
- Given I finalize a prescription and the patient has a phone number on record, When finalization completes, Then the PDF is generated and sent via WhatsApp within 60 seconds.
- Given WhatsApp delivery fails, When the failure is detected, Then in-app alert to the doctor: "Prescription sent to WhatsApp — delivery failed. [Print option shown]."
- Given the patient has no phone number, When I attempt to finalize, Then a warning is shown: "No phone number on file — prescription will not be delivered automatically." I can still finalize.

**EMR-005**
As a doctor seeing a patient for the third month of their cancer chemotherapy course,
I want to see a running case summary at the top of the prescription pad,
So that I can quickly orient myself to the clinical journey before the consultation begins.

*Acceptance Criteria*
- Given the patient has previous finalized prescriptions with AI-generated or manually edited case summaries, When I open the prescription pad for a new appointment, Then the most recent case summary is displayed in a collapsible panel at the top of the pad.
- Given I finish the consultation and finalize, When finalization completes, Then I am offered the option to update the case summary (auto-generate new version from this prescription, or edit manually). Declining does not block finalization.

**EMR-006**
As a doctor who made an error in a finalized prescription,
I want to create an amendment,
So that the correction is visible in the clinical record while the original is preserved for legal integrity.

*Acceptance Criteria*
- Given I view a finalized prescription, When I select "Amend," Then a new prescription form is pre-populated with the original's content, clearly labeled "Amendment to Prescription #[ID]."
- Given I correct the dosage and finalize the amendment, When it is saved, Then the original prescription is marked as "Superseded by Amendment #[ID]" in the clinical history. The original content is unchanged and fully visible.
- Given a patient views their prescription history, When they look at the original, Then they see a clear banner: "This prescription was amended. View amended version →"

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| Doctor's internet drops mid-prescription (offline scenario) | Draft is saved locally in IndexedDB via offline module (`20_Offline.md`). Doctor can continue writing. On reconnection, prescription syncs and finalizes. Drafts are never lost. |
| Prescription is being written and the patient's allergy list is updated simultaneously by a nurse in another tab | Drug-allergy check re-runs on finalization against the allergy state at finalization time, not the state when the pad was opened. Final check is what matters for safety. |
| Doctor tries to finalize a prescription for an appointment that has been marked `cancelled` | Blocked. A prescription cannot be finalized for a cancelled appointment. The appointment must first be restored to `in_consultation` status, requiring Admin action with audit log. |
| Prescription PDF generation fails (temporary rendering service error) | Finalization is not blocked by PDF generation. The prescription record is saved first; PDF generation retries asynchronously up to 3 times. If all retries fail, in-app alert to doctor with manual PDF re-generate option. |
| Patient's weight is not recorded; doctor selects a pediatric drug needing weight-based dosing | Dose suggestion cannot be computed. A message appears in the dose calculation area: "Weight not recorded — enter manually. Add weight in vitals to enable calculation." No suggestion is shown. No finalization block. |
| Drug not found in the platform drug database (custom/proprietary drug) | Doctor can type any free-text drug name. If no database match is found, the drug is saved as typed. No interaction check is possible for unrecognized drugs — a notice "Drug not in database — interaction check unavailable" is shown. |
| ABDM FHIR sync fails after prescription finalization | Prescription is finalized and PDF is delivered regardless. FHIR sync failure is retried up to 3 times with exponential backoff; persistent failure is logged in the admin sync dashboard. Clinical workflow is never blocked by ABDM sync status. |
| Two doctors in the same multi-doctor clinic attempt to finalize prescriptions for the same patient simultaneously | Both prescriptions are for the same appointment (APT-RULE: each appointment is doctor-specific, so this scenario requires that both doctors are assigned to the same appointment, which is validated at booking — this edge case should not occur; if it does via a data integrity issue, both prescriptions are saved and flagged for admin review). |
| Doctor attempts to amend a prescription that is more than 12 months old | Amendment is not blocked by age. The system confirms: "You are amending a prescription from [date]. This will create a new amendment record. Continue?" Clinical judgment on whether an amendment is appropriate remains with the doctor. |

### 14. Permissions

| Action | Owner | Admin | Doctor | Nurse | Receptionist | Pharmacist | Accountant | Viewer |
|---|---|---|---|---|---|---|---|---|
| Create/write prescription | Yes | No | Yes | No | No | No | No | No |
| View prescription (clinical content) | Yes | Yes | Yes (own:default, all:if granted) | Yes (nursing context) | No | Yes (dispense context) | No | If granted |
| Amend prescription | Yes | No | Yes | No | No | No | No | No |
| Cancel blank prescription (same-day) | Yes | Yes | Yes | No | No | No | No | No |
| Enter nursing notes | Yes | No | No | Yes | No | No | No | No |
| Enter/edit vitals | Yes | No | Yes | Yes | Yes | No | No | No |
| Edit case summary | Yes | No | Yes | No | No | No | No | No |
| Configure EMR templates | Yes | Yes | No | No | No | No | No | No |
| Export prescription data | Yes | Yes | No | No | No | No | No | No |

### 15. Validation

| Field | Rule |
|---|---|
| Chief complaint | Free text; max 2,000 chars; required if prescription is otherwise empty (per EMR-RULE-03) |
| Diagnosis | Free text with optional ICD-10/11 code attachment; ICD codes validated against platform reference |
| Drug name | Must match drug database OR entered as free text with unrecognized-drug flag |
| Dose | Free text with unit (e.g., "500mg"); dose suggestion from calculation is non-binding |
| Frequency | Enum + free text: OD, BD, TDS, QID, SOS, custom |
| Duration | Numeric + unit (days/weeks/months/as directed) |
| Investigations | Free text or mapped to lab test catalog; no hard validation |
| Advice | Free text; max 5,000 chars |
| Drug override reason (interaction/allergy) | Required when overriding a major interaction; min 10 chars; max 500 chars |

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Prescription finalized | WhatsApp PDF delivery | Patient |
| WhatsApp delivery failed | In-app alert | Doctor |
| Drug interaction detected (major) | Inline in prescription pad | Doctor (in-session) |
| ABDM sync failed after retries | In-app, Admin sync dashboard | Admin |
| Case summary updated | In-app (subtle, non-blocking) | Doctor |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `emr.prescription_started` | specialty, has_existing_history | Pad adoption |
| `emr.prescription_finalized` | drug_count, has_icd_code, has_investigation, time_to_finalize_seconds | Clinical completeness |
| `emr.drug_interaction_detected` | severity, drug_pair | Safety monitoring |
| `emr.drug_interaction_overridden` | severity | Clinical override rate |
| `emr.peds_dose_calculated` | — | Pediatric feature adoption |
| `emr.prescription_amended` | days_since_original | Amendment rate |
| `emr.case_summary_generated` | method (ai/manual) | AI adoption |
| `emr.pdf_delivered_whatsapp` | — | Patient communication reach |
| `emr.abdm_sync_succeeded` | — | ABDM compliance rate |

### 18. Success metrics

| Metric | Target |
|---|---|
| Median prescription completion time (appointment opens → finalized) | ≤ 2 minutes for routine consultations |
| Prescription PDF WhatsApp delivery success rate | ≥ 97% |
| Drug interaction detection recall (known interactions in test dataset) | ≥ 99% |
| % of prescriptions with ICD code attached | ≥ 30% by end FY2027 (adoption metric) |
| Case summary adoption (% of active prescribers updating case summary) | ≥ 40% by end FY2027 |
| ABDM sync success rate (for patients with verified ABHA) | ≥ 98% |

### 19. Failure states

| Failure | System response |
|---|---|
| Drug interaction service unavailable | Prescription pad displays persistent warning banner: "Drug interaction checking is currently unavailable. Review drug combinations manually before finalizing." Finalization is NOT blocked — clinical workflow always continues. |
| PDF generation service down | Prescription finalized and stored. PDF generated asynchronously when service recovers. Doctor shown retry button. |
| WhatsApp API unavailable | Prescription finalized. WhatsApp delivery queued for retry. Doctor sees in-app alert with fallback print option. |

### 20. Future considerations

- AI scribe via voice (doctor speaks; prescription draft is generated) — the architectural hook is in `13_AI.md`; the EMR pad must have a defined slot for AI-drafted content that the doctor reviews before accepting.
- Structured drug allergy data linked to the drug database (Phase 3) — currently allergies are free-text; structured linking would enable automated allergy checking without manual mapping.
- Bidirectional ABDM health records pull — surfacing historical records from other providers via ABDM in the prescription pad context.
- ePrescription with digital signature support for controlled substances.

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| Should we support multi-doctor prescriptions (e.g., two specialists co-signing a treatment plan) in Phase 2? | Product + Clinical Advisory | Open |
| What is the minimum drug database size to cover 95% of drugs prescribed in Indian outpatient settings? | Clinical + Engineering | Open — preliminary estimate 50,000 drugs |

### 22. Out of scope

- Drug dispensing from pharmacy inventory — `10_Inventory.md`
- Lab order result tracking — `11_Lab.md`
- Voice processing / scribe AI model — `13_AI.md`

---
*Module PRD 08 of 22. Next: `09_Billing.md`.*
