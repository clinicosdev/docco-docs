# Docco — Product Requirements Document
## 06. Patients

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Clinical Team
**Requirement ID prefix:** `PAT`

---

### 1. Purpose

The Patients module governs patient identity, registration, demographics, medical background, family linking, and document management. A patient record is the master anchor to which every clinical, operational, and financial record attaches. Correctness here is a patient safety requirement, not just a data quality concern.

### 2. Problem

Indian clinic staff register patients under practical chaos: patients rarely carry ID, family members share one phone number, names transliterate inconsistently (Mohammad / Mohammed / Muhammed), patients appear at different branches of the same chain and get registered twice. A patient module that demands clean data at registration will fail in the field.

### 3. Business value

A clean, deduplicated patient master is the primary asset a clinic builds on Docco. Clinics with high patient record quality have measurably higher retention because their data becomes too valuable to migrate away from. It is also the prerequisite for ABDM compliance (ABHA linking) required to access government health scheme integrations in Phase 3.

### 4. User value

A receptionist can register a new patient in under 60 seconds using minimum viable information. Search tolerates spelling variation and partial matches. The doctor pulls up one complete, unified history — not fragmented duplicates.

### 5. Goals

- New patient registration in under 60 seconds with minimum mandatory fields only.
- Fuzzy-match search tolerating spelling variation, partial phone, and transliteration differences.
- Duplicate detection with staff-guided merge (never silent auto-merge).
- Organization-wide patient master visible across all branches.
- ABHA ID linking and ABDM-verified identity storage.
- Family group linking for multi-member household management.
- Soft-delete only — no permanent user-facing deletion.

### 6. Non-goals

- Clinical encounter data (prescriptions, diagnoses) — owned by `08_EMR.md`.
- Appointment booking — owned by `07_Appointments.md`.
- Patient-facing self-service portal — covered in separate consumer PRD.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Reception staff | Registration speed and search reliability |
| Doctors/Nurses | Patient history completeness and accuracy |
| Compliance | ABHA linking, data retention, right-to-erasure |
| Engineering | Patient_id is the most-referenced FK across the entire schema |

### 8. Primary users

Receptionists registering patients. Doctors reviewing patient profiles and history during consultation.

### 9. Secondary users

Nurses entering vitals pre-consultation. Accountants viewing patient-linked billing. Platform Admin for data quality and erasure workflows.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `02_Organization.md` | Patient records are org-scoped |
| `03_Workspace.md` | Patient is org-wide; visit history is branch-scoped |
| `05_RBAC.md` | `patients:view:own` vs `patients:view` scope distinction |

| Depended on by | Reason |
|---|---|
| `07_Appointments.md` | Every appointment references a patient_id |
| `08_EMR.md` | Every prescription and clinical note references a patient_id |
| `09_Billing.md` | Every receipt references a patient_id |
| `11_Lab.md` | Every lab order references a patient_id |
| `12_WhatsApp.md` | All patient communications use patient contact data |

### 11. Business rules

- **PAT-RULE-01:** Minimum viable patient record requires: full name AND at least one of (verified phone, date of birth, ABHA ID). All three cannot be simultaneously absent.
- **PAT-RULE-02:** Phone number is NOT a unique patient identifier. Multiple patients may share a phone number. Phone is a contact channel, never a primary key.
- **PAT-RULE-03:** When a registration attempt produces a name fuzzy-match above 85% AND a phone number match simultaneously, the system must surface a duplicate warning and require explicit staff confirmation before creating a new record. The system never silently merges.
- **PAT-RULE-04:** On confirmed merge, the losing record's `patient_id` is permanently aliased to the surviving record's `patient_id`. All historical records (appointments, prescriptions, billing) transparently resolve through the alias. The alias is stored, never deleted, for URL/reference stability.
- **PAT-RULE-05:** Patient records are never hard-deleted through any user-facing action. Archive (soft-delete) only. Physical deletion only via the DPDP right-to-erasure pipeline in `17_Admin.md`, with mandatory export and audit steps.
- **PAT-RULE-06:** ABHA ID must be verified via ABDM OTP before storing as `verified`. An unverified ABHA ID is stored as `abha_id_unverified` and cannot trigger ABDM record sync.
- **PAT-RULE-07:** Patient records are organization-scoped. The same physical person presenting at two different Docco organizations is two separate records. Cross-organization patient identity sharing does not exist in Phase 1.
- **PAT-RULE-08:** Patient demographic background (allergies, past medical history, family history) is clinic-maintained contextual data, not a clinical record. It is editable by authorized staff; changes are version-logged in the audit trail but not append-only in the clinical sense.
- **PAT-RULE-09:** Family group linking is a logical grouping only. It does not merge records, share clinical notes, or grant access to family members' records beyond a summary view to the treating doctor.
- **PAT-RULE-10:** Age is always computed from `date_of_birth` at display time. A stored `age_years` integer is only accepted as fallback when DOB is unknown, and is clearly flagged in the UI as "approximate."
- **PAT-RULE-11:** A patient record with the `deceased` flag set must not receive any outgoing communications (WhatsApp, SMS, reminders). This flag is read by `15_Notifications.md` before every send.

### 12. User stories

**PAT-001**
As a receptionist registering a walk-in patient,
I want to create a record with just a name and phone number,
So that the doctor can begin the consultation without administrative delay.

*Acceptance Criteria*
- Given I enter name and phone with no duplicate match detected, When I submit, Then the record is created and the patient appears in the active queue within 1 second.
- Given I submit without DOB or email (optional fields), When the record saves, Then no validation errors block creation for missing optional fields.
- Given creation succeeds, When redirected, Then I land on the appointment/queue creation screen for that patient — not a blank state.

**PAT-002**
As a receptionist searching for a returning patient,
I want to find them by partial name or phone even with spelling variation,
So that I don't accidentally create a duplicate record.

*Acceptance Criteria*
- Given I search "Mohd Sharma" when the record stores "Mohammad Sharma," When results are returned, Then the correct patient appears in the top 3.
- Given I type the last 5 digits of a phone number, When I search, Then all patients whose full number ends in those digits are returned.
- Given search returns zero results, When the empty state displays, Then a prominent "Register as new patient" CTA pre-fills the search term as the name field in the registration form.

**PAT-003**
As a receptionist encountering a potential duplicate,
I want a clear warning before I create a record,
So that I can decide whether to link to existing or confirm as a new person.

*Acceptance Criteria*
- Given the entered phone matches an existing patient, When the phone field is filled (inline check, not on submit), Then a suggestion card surfaces showing name, age, and last visit date of the potential match.
- Given I dismiss the warning and create a new record anyway, When the record is created, Then an audit log entry notes "created despite duplicate warning, acknowledged by [user]."
- Given I select the matched patient from the suggestion, When I confirm, Then I am routed to their existing record — no new record is created.

**PAT-004**
As a doctor in a family medicine practice,
I want to see a patient's family members on their profile,
So that I can consider familial health context during the consultation.

*Acceptance Criteria*
- Given a patient belongs to a family group, When I view their profile, Then a "Family" card shows each linked member's name, age, and last visit date.
- Given I click a family member's name, When navigating, Then I land on that family member's patient profile page.

**PAT-005**
As a clinic Admin,
I want to link a patient's ABHA ID so their records sync to the national PHR,
So that the clinic meets ABDM compliance requirements.

*Acceptance Criteria*
- Given I enter an ABHA ID and initiate verification, When the ABDM bridge is called, Then an OTP is sent to the patient's Aadhaar-linked mobile within 30 seconds.
- Given the correct OTP is entered within 5 minutes, When verified, Then the ABHA ID is stored as `verified` and ABDM sync is enabled for future prescription finalizations.
- Given ABDM service is unavailable during linking attempt, When the timeout occurs, Then the registration is not blocked — ABHA linking can be completed at any future visit.

**PAT-006**
As a receptionist,
I want to upload a referral letter or old prescription scan to a patient's record,
So that the doctor can review it without the patient needing to carry physical paper.

*Acceptance Criteria*
- Given I upload a PDF or image file under 25MB, When the upload completes, Then it appears in the patient's Documents tab within the same session.
- Given I upload a file type not in the accepted list (e.g., .docx), When the file is selected, Then a specific error names the accepted formats — no upload attempt is made.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| Two unrelated patients: identical name, identical phone (coincidence) | Duplicate warning is shown. Receptionist confirms both are different people. Both records are created. A note is logged. No silent auto-resolution. |
| Patient's phone number changes (new SIM) | Old phone stored in contact history. New phone replaces as primary. Old number remains searchable for 90 days, then drops from active search index. |
| Patient marked deceased; staff tries to book a future appointment | Booking is blocked with message "This patient has been marked as deceased. Please contact an Admin if this is incorrect." |
| Merge requested when one of the two patients has active future appointments | Merge proceeds; all future appointments are re-linked to the surviving patient_id. Staff see a pre-merge summary: "3 future appointments will be transferred." |
| Patient requests DPDP erasure mid-active-appointment-course | Erasure pipeline is initiated but not completed until the appointment course is concluded; Legal review required. Tracked in `17_Admin.md`. |
| Staff uploads a file larger than 25MB | Upload is rejected before transfer completes (client-side validation first, server-side enforced). Error message states file size limit clearly. |
| Registration form submitted with a future date of birth (data entry error) | Server-side rejection with specific error: "Date of birth cannot be in the future." |
| ABHA OTP expires mid-verification flow (patient was slow to respond) | Expired state shown with a "Resend OTP" option. No partial ABHA record stored. |
| Bulk import of 5,000 patients from a CSV file | Not supported in Phase 1. A clear in-product message explains this and offers to connect with Customer Success for assisted migration. (Phase 2 feature.) |
| Mononym patient (single name, no surname — common in South India) | Fully supported. Name is a single unstructured text field. No first/last name split is enforced at the data layer. |

### 14. Permissions

| Action | Owner | Admin | Doctor | Receptionist | Nurse | Pharmacist | Accountant | Viewer |
|---|---|---|---|---|---|---|---|---|
| Create patient | Yes | Yes | Yes | Yes | No | No | No | No |
| View demographics | Yes | Yes | Yes | Yes | Yes | Prescription context | Billing context | If granted |
| Edit demographics | Yes | Yes | Yes | Yes | Yes | No | No | No |
| Archive patient | Yes | Yes | No | No | No | No | No | No |
| Restore archived patient | Yes | Yes | No | No | No | No | No | No |
| Merge duplicate patients | Yes | Yes | No | No | No | No | No | No |
| Upload document | Yes | Yes | Yes | Yes | Yes | No | No | No |
| Delete document | Yes | Yes | No | No | No | No | No | No |
| Link/verify ABHA ID | Yes | Yes | Yes | Yes | No | No | No | No |
| Manage family group | Yes | Yes | Yes | Yes | No | No | No | No |
| Export patient data | Yes | Yes | No | No | No | No | No | No |

### 15. Validation

| Field | Rule |
|---|---|
| Name | 2–150 chars, Unicode (Indian scripts supported), not purely numeric |
| Phone | E.164 format; not unique; not mandatory if DOB or ABHA provided |
| Date of birth | Not in future; not implying age > 150 years |
| Gender | Enum: Male, Female, Other, Prefer not to say |
| Blood group | Enum: A+, A−, B+, B−, AB+, AB−, O+, O−, Unknown |
| ABHA ID | 14-digit numeric string; format-validated before ABDM call |
| Document upload | PDF, JPG, PNG, HEIC; max 25MB per file; HEIC server-converted to JPEG |
| Allergies | Free text; max 2,000 chars |
| Preferred language | Must match platform supported language enum |

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| New patient registered | In-app (queue auto-opens) | Registering staff member |
| ABHA verification OTP | SMS via ABDM to patient's Aadhaar-linked number | Patient |
| Duplicate warning acknowledged and new record created | Audit log only | — |

### 17. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `patient.registered` | has_phone, has_dob, has_abha, time_seconds | Registration funnel, completeness |
| `patient.duplicate_warning_shown` | — | Deduplication effectiveness |
| `patient.duplicate_dismissed_new_created` | — | Potential duplicate rate |
| `patient.merged` | records_merged | Data quality improvement |
| `patient.archived` | — | Lifecycle signal |
| `patient.abha_linked` | verified (bool) | ABDM adoption |
| `patient.searched` | result_count | Search quality |

### 18. Success metrics

| Metric | Target |
|---|---|
| Median registration time (start → saved) | ≤ 60 seconds |
| Correct patient in top 3 search results | ≥ 95% of searches |
| Duplicate patient record rate | ≤ 3% of total records |
| % of patient records with verified ABHA | ≥ 20% by end FY2027 |

### 19. Failure states

| Failure | System response |
|---|---|
| Duplicate detection times out | Registration proceeds; async background check flags potential duplicates in the Admin quality dashboard within 5 minutes. |
| Document upload fails mid-transfer | No partial file stored. Clear retry error shown. |
| ABDM unavailable during ABHA linking | Registration not blocked. ABHA linking deferred, retryable at any time. |
| Patient search index (Elasticsearch) unavailable | Fallback to PostgreSQL full-text search. User sees degraded-search banner, not an error screen. |

### 20. Future considerations

- Bulk CSV import with deduplication logic at import time (Phase 2).
- AI-assisted structured allergy parsing from free text into drug-database-linked structured records (Phase 3, `13_AI.md`).
- Cross-organization patient identity federation for hospital groups via ABHA-based matching (Phase 3, new "Group" entity).

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| Should a "Deceased" patient be suppressed from search results or remain searchable with a deceased badge? | Product + Clinical Advisory | Open — recommend: searchable with clear badge; removed from all queues and communication workflows |
| DPDP erasure of clinical records within mandatory retention period — anonymize or retain with flag? | Legal/Compliance | Open — pending legal review; default recommendation is anonymize identifiers, retain clinical record structure |

### 22. Out of scope

- Clinical encounter data — `08_EMR.md`
- Appointment booking — `07_Appointments.md`
- Patient-facing self-registration — consumer PRD (separate)

---
*Module PRD 06 of 22. Next: `07_Appointments.md`.*
