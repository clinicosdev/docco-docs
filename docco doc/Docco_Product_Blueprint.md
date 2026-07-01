# Docco — Product Blueprint
**Version 1.0 | June 2026**

---

## Executive Summary

Docco is a full-stack clinic management platform built to be 10x easier to use and 100x more capable than Eka Care. It addresses every documented gap from Eka's doctor community (796+ upvoted requests, analyzed June 2026), ships with AI baked into every workflow, and makes WhatsApp the patient interface so patients never need to install anything.

**Core thesis:** Eka Care is a prescription pad with billing bolted on. Docco is an operating system for clinics — from the moment a patient books to the moment revenue hits the bank.

---

## Competitive Analysis: Eka Care Gaps

### Top 12 unsolved doctor complaints (by vote count)

| Pain | Votes | Docco solution |
|---|---|---|
| No pediatric auto-dose by weight | 18+ | Built into the EMR pad — weight entered → dose calculated |
| No offline mode | 9+ | Offline-first architecture, auto-syncs when online |
| Charges for WhatsApp/SMS | 16+ | Always free — built into base subscription |
| No in-house pharmacy/lab module | 36+ | Full native pharmacy + lab module |
| No ICD-10/ICD-11 | 11+ | ICD-10/11 built into diagnosis search |
| No drug interaction checker | 11+ | Runs silently before every Rx is saved |
| No multi-doctor polyclinic admin | 7+ | Full multi-doctor, multi-location admin panel |
| Mobile app is feature-limited | 5+ | 100% feature parity: web = mobile = tablet |
| No vaccination schedule management | 10+ | Auto-calculator from DOB, smart vaccine reminders |
| No bulk appointment reschedule | 8+ | 1-click bulk reschedule for any date |
| Template creation is primitive | 13+ | AI-generated templates, editable outside visits |
| No growth charts on prescription | 9+ | WHO growth charts auto-print on pediatric Rx |

### Structural gaps Eka hasn't addressed

- **No GST billing** — doctors losing patients over this (4+ votes calling it a deal-breaker)
- **No expense/payroll tracking** — clinics can't see real P&L
- **No patient dues management** — revenue leakage with no tracking
- **No internal clinic chat** — doctors calling receptionists for billing queries
- **No Google Reviews funnel** — clinics missing the biggest patient acquisition lever
- **Mobile app private notes missing** — doctors can't access notes on calls after hours
- **Allergy-prescription crosscheck missing** — patient safety gap
- **No home visit appointment type** — only in-clinic and tele available
- **No family accounts under one number** — problem for family physicians

---

## Docco Architecture: 9 Core Modules

---

### Module 1: Smart EMR — Prescription Pad

**Philosophy:** Configure to specialty in under 30 seconds. Works identically on every device. Works completely offline.

#### Specialty configuration
- 80+ specialty templates active in under 30 seconds at first login
- Custom examination formats per specialty (ophthalmology left/right tables, dental charts, surgical diagrams)
- Blank columns/rows never print in specialty tables (common ophthalmology complaint fixed)
- Pediatric mode: weight visible on screen while prescribing; dose auto-calculated per kg
- Insulin dose formatter with breakfast/lunch/dinner grid
- Surgical/dermatology: drawing canvas for clinical diagrams and anatomical sketches
- Custom Ayurveda, Homeopathy, and allied health formats

#### Drug and prescription features
- **Drug interaction checker** fires before every save — not a prompt, automatic
- **Allergy alert** if any prescribed drug matches patient's known allergy list
- Highlight / bold critical drugs on printed Rx
- Drug names capitalized per manufacturer standard (fixes the "Matilda Pger" problem)
- ICD-10 and ICD-11 diagnosis codes with smart search as you type
- Investigations section labeled correctly — not "lab tests" for everything (USG, MRI, endoscopy labeled properly)
- Custom drug library with clinic-specific items and dosing defaults

#### Template system (rebuilt from scratch)
- Create, edit, and delete templates from a dedicated section — no need to open a patient visit
- AI generates a specialty template from your first 5 prescriptions using learned patterns
- Disease-specific templates (diabetic, hypertensive, fever, renal diet)
- Diet chart templates with food group selection and nutritional tracking
- Advice templates saveable with 1 click during any visit
- Batch template editing — update dosing defaults across all templates at once

#### Platform parity (all devices)
- 100% feature parity: web = Android = iOS = tablet = iPad
- Full offline mode — complete functionality without internet; auto-syncs when reconnected
- Auto-rotate support on tablets and iPads
- Private notes accessible on mobile app
- Medical certificates and fitness certificates on mobile
- Snap a physical Rx → OCR digitizes it in seconds

#### Clinical growth tools and vitals
- WHO growth charts auto-print on pediatric prescriptions
- Vitals graph (BP over 6 months, glucose trends) printable on Rx PDF
- Staff can enter vitals without starting a visit
- Weight displayed on screen while prescribing in pediatric mode
- BP "/" auto-inserted during input (no more "120 80" typos)
- MDCalc-style calculators: ASCVD PREVENT, Wells, CKD-EPI, CHA2DS2, and 40+ more
- Vaccination schedule auto-calculator from date of birth
- Dog-bite PEP schedule auto-generator

#### Documents and certificates
- Medical, fitness, and leave certificates on web and mobile
- Customizable letterhead for all certificate types
- Consent forms attached to patient visit record
- Discharge summary for day-care and IPD
- Patient document upload (no limit, multiple categories)
- Prior prescriptions and reports stored in patient timeline

---

### Module 2: AI Engine — Clinical Intelligence

**Philosophy:** AI in every workflow, invisible until needed. Not a separate product. Not an extra download.

#### AI Scribe (built into the pad)
- Listens to the consultation and drafts the prescription in real-time
- Works on web, tablet, and mobile — no separate app or desktop install required
- Works alongside any teleconsult platform (Zoom, Google Meet, 100ms, custom)
- Accepts regional language voice input
- Doctor reviews and approves before anything is saved
- On approval, Rx auto-sent to patient's WhatsApp immediately

#### Gatekeeper Bot
- AI triage on WhatsApp — sorts urgent vs non-urgent queries
- "Consultation intent" detected → triggers payment link before the doctor sees the message
- Non-urgent queries queued for reception staff
- Auto-responses to common patient questions (clinic hours, location, fees)
- Clinic-branded bot identity (not "Docco Bot" — "City Clinic Assistant")
- OCR on uploaded prescriptions and reports, extract and structure data

#### Clinical decision support
- SOAP note generation from voice dictation or typed notes
- Case summary across all visits — longitudinal patient story
- Drug-drug interaction check before finalizing every prescription
- Allergy crosscheck with all prescribed drugs
- Pediatric weight-based dose auto-calculation — enter weight, get dose
- ICD-10/11 suggestion as you type the diagnosis
- Differential diagnosis suggestions (MCI-compliant, not replacing clinical judgment)
- Lab report AI summary: "Hemoglobin 8.2 g/dL — low. Suggests possible iron deficiency anemia."
- Clinical reference database accessible within the prescription pad

---

### Module 3: WhatsApp OS — The Clinic on WhatsApp

**Philosophy:** Patients never need to install an app. Everything they need — booking, Rx, reports, payments, reminders — happens on WhatsApp. And for the clinic, it is always free.

#### Automated patient communications (always free)
- Appointment confirmation sent immediately after booking
- Clinic address and Google Maps link auto-sent 30 minutes before appointment
- Follow-up reminders in the patient's regional language
- Vaccination reminders with the specific vaccine name (not just "you have a follow-up")
- Medicine reminders per the prescription schedule
- Clinic closure alerts and rescheduling notifications
- All automated messages: zero per-message charge — included in base subscription

#### Two-way WhatsApp bot
- Patient books appointment via WhatsApp conversation
- Patient views their prescription and reports via WhatsApp
- Patient pays via WhatsApp (UPI, card, or patient lending)
- Patient books partner lab tests via WhatsApp with home sample collection
- Clinic-branded bot name and personality
- Positive experience → redirect to Google Review link
- Negative experience → internal flag only, never goes public

#### Broadcast and marketing
- Bulk messaging with time-period filter (last 3 months, 6 months, 12 months — not "all patients")
- Custom message templates per clinic
- Messages in regional languages (Hindi, Tamil, Telugu, Bengali, Marathi, and more)
- Camp announcements, immunization drives, new service alerts
- World Health Day and awareness day message templates
- Staff restricted from broadcast access (role-based permission)
- Chargeable only for broadcast — routine reminders stay free

#### QR codes and digital presence
- QR code printed on every prescription → scans to open digital Rx + book next appointment
- UPI QR code for teleconsultation fee collection before the call starts
- Google Maps "Reserve with Google" integration
- GMB review link setup from the dashboard
- Clinic sub-domain: yourclinic.docco.com (or custom domain)

---

### Module 4: Clinic Operations

**Philosophy:** Scales from a solo doctor to a 50-doctor hospital. Every workflow maps to the real way clinics actually work.

#### Appointments
- In-clinic, teleconsult, and home visit appointment types
- 1-click bulk reschedule: select a date, select a new date, done — all patients notified
- Block holidays and leaves — follow-up dates auto-skip blocked days
- Multiple follow-up dates per patient (critical for vaccines, chemotherapy, preterm)
- Follow-up alert popup for pending investigations or dues on next visit
- Configurable pre-booking buffer time (e.g., no bookings within 2 hours)
- Smart duplicate patient detection on online booking (no new records for existing patients)
- Notification to doctor when patient self-books a follow-up
- Automatic clinic address sent to new patients before appointment

#### Queue and reception
- Patient visit purpose displayed in queue: New / Follow-up / Renewal / Procedure
- Last paid visit date shown while booking (frees-up policy tracking for free vs paid follow-ups)
- Day-end queue review sorted by time (not random order)
- Internal chat between doctor, reception, and pharmacy — no more phone calls for billing queries
- Patient sticker thermal print: name, DOB, file number, visit type
- Walk-in registration without mandatory mobile number (for elderly and rural patients)
- Alternate phone number search for patients
- Family account linking under one mobile number

#### Multi-location and IPD
- Polyclinic admin: add doctors, set working hours, configure fees per doctor and location
- Doctor visiting 2-3 hours/day across multiple clinics — fully supported
- Full IPD: admission, nursing notes (separate from doctor notes), treatment charts
- Multiple treatment plans per patient, tracked by status (ongoing/completed/expired/cancelled)
- Multiple sessions from one treatment plan mappable to a single appointment
- Discharge summary generation for day-care, observation, and full admission
- Cost estimates for IPD admissions

#### Roles and permissions
- Granular RBAC: doctor, nurse, receptionist, admin, pharmacy staff, lab technician
- Custom roles with specific access scopes
- Multi-level approval workflows for discounts, refunds, bill edits
- Teleconsult built into the platform — video, audio, or chat + Rx + lab orders on one screen
- Doctor photo in appointment WhatsApp: opt-in (not forced)
- License expiry alerts: pharmacy license, bio-waste authorization, fire safety, NABH

---

### Module 5: Finance and Accounting

**Philosophy:** Not just billing. A real clinic accounting system that tells you if the clinic is profitable.

#### Billing
- GST billing with full breakup on every receipt — compliant invoices
- Billing templates for common procedures (cataract surgery packages, delivery packages, etc.)
- Service-wise revenue chart (no Excel download needed — built-in bar chart by service, daily/monthly/custom)
- Pre-printed bill paper support
- Patient dues tracking with WhatsApp reminders for outstanding balance
- Cost estimates (OPD and IPD) with templates and from-scratch options
- Redeem estimate to receipt (OPD) or invoice (IPD)
- Multiple receipts per appointment (procedure + consultation + pharmacy)

#### Full accounting
- Salary management for all clinic employees
- Utility expense tracking (water, electricity, rent, equipment EMI)
- Real-time P&L dashboard — income vs expenses vs net
- Multi-doctor revenue split reporting for partnership clinics
- Complete audit trail — every edit, every deletion, every modification tracked with timestamp
- Export to Tally, Excel, PDF
- Daily reconciliation report auto-emailed to admin and doctor at end of day

#### Payments and patient lending
- DoccoPay: embedded patient lending — patients pay in EMI, clinic gets full payment upfront
- UPI QR on receipt, on WhatsApp message, at reception
- Online payment link via WhatsApp for outstanding dues
- Teleconsultation fee collected before the call starts via bot
- Full payment transaction history with reconciliation
- Refund workflow with approval levels

#### Fraud prevention
- Discounts require manager approval above a configurable threshold
- Bill edits create a version history with reason required
- Receipts cannot be deleted — only cancelled with reason and authorized signature
- Role-restricted billing access (staff cannot see doctor-level financial reports)

---

### Module 6: In-house Pharmacy and Lab

**Philosophy:** Most Indian clinics have an in-house pharmacy or lab. Docco manages both natively — no third-party integration fees.

#### In-house pharmacy
- Smart inventory with batch-level expiry tracking and low-stock alerts
- Pharmacy bill generated from Rx with one click
- Drug dispense logged per patient (full medication history)
- Supplier management and purchase order generation
- Pre-printed pharmacy bill support
- Stock audit and discrepancy reporting
- Dead stock alerts for slow-moving items

#### In-house lab
- Lab order sent directly from the consultation screen
- Lab results auto-linked to the originating clinical note
- Results shared with patient via WhatsApp
- Upload lab reports from the queue — doctor or staff can do this
- Lab billing with GST compliance
- Lab requisition slips and structured report formats per test type
- DICOM support for in-house radiology images

#### Partner lab integration
- Lab test booking via WhatsApp bot for patients
- Home sample collection scheduling from the bot
- Results auto-received from partner labs and linked to patient record
- AI summary of lab report (not diagnosis — summary for doctor review)
- Comparison view: old report vs new report side-by-side

#### Document and report management
- All reports in one patient timeline: uploaded, in-house, partner lab
- Report series automatically generate trend graphs for vitals
- OCR on scanned or photographed reports — extracts values into structured data
- Reports accessible to patient on WhatsApp without logging into any app

---

### Module 7: Patient-Facing — App and WhatsApp

**Philosophy:** Patients who don't install apps get WhatsApp. Patients who want more get the app. Both are fully functional.

#### Personal Health Record (PHR)
- ABHA ID creation and linking in under 30 seconds
- All prescriptions, reports, and documents in one organized timeline
- Family accounts under one mobile number — parents manage children's records
- Vitals tracking: BP, glucose, weight, cholesterol, menstrual cycle
- Heart rate measurement via smartphone camera (no smartwatch needed)
- Google Fit and Health Connect sync

#### Smart patient reminders
- Medicine reminders per the prescription's dosing schedule
- 1-click Google Calendar event creation sent via WhatsApp link
- Vaccination reminders with the specific vaccine name
- Follow-up reminders in the patient's preferred regional language
- None of these require the patient to install the app

---

### Module 8: Compliance and Security

- ABDM and ABHA full integration
- PMJAY integration
- HL7 and FHIR interoperability for data exchange
- DICOM for secure radiology image storage and viewing
- Consent-driven data sharing per ABDM guidelines
- Fingerprint-based Aadhaar authentication (L1 certified devices)
- HIPAA-aligned encryption and access controls
- Role-based permissions with multi-factor authentication
- Complete audit trails for clinical, administrative, and billing actions
- Clinic license expiry alerts: pharmacy, bio-waste, fire safety, NABH, PCPNDT
- Secure migration from existing systems (Eka, Practo, HealthPlix, paper records)
- Role-based training: front desk, clinicians, admin — separate onboarding tracks
- Dedicated implementation specialists per clinic

---

### Module 9: Growth Engine

**Philosophy:** Clinics grow when they get more reviews, more referrals, and more repeat patients. Build this into the product.

#### Google Reviews funnel (automated)
- Post-visit WhatsApp: "How was your experience today?"
- Positive response → redirect to clinic's Google Review link
- Negative response → internal flag to admin, no public post
- GMB review link setup directly from the dashboard
- Google Maps "Reserve with Google" integration

#### Referral program ("Dost Doctor")
- Every clinic gets a unique referral link
- 1 referral = 1 month free
- 3 referrals = Docco-branded gift (doctors love branded merchandise)
- WhatsApp bot automates referral tracking end-to-end
- Built into the product from day one — not an afterthought

#### Specialist referral network
- Built-in specialist directory for doctor-to-doctor referrals
- Referral tracked and documented in patient record
- Patient gets referred doctor's details and clinic location on WhatsApp

#### Analytics
- Service-wise revenue bar chart — no Excel export needed
- Patient footfall trends by day, week, month
- Doctor-wise revenue and patient count
- Follow-up conversion rate (how many patients actually follow up)
- Daily reconciliation report auto-emailed to doctor and admin

#### White-label
- Custom subdomain for every clinic (yourclinic.in or yourclinic.docco.com)
- Clinic-branded WhatsApp bot name and personality
- Custom logo, color theme, and prescription letterhead
- White-label for hospital chains and franchise clinics
- Marketing collateral support for clinics

---

## Pricing Strategy

### What Eka gets wrong with pricing
- Charging per WhatsApp message kills adoption — doctors feel nickel-and-dimed
- No free tier creates friction for smaller clinics
- Flat pricing ignores the solo doctor vs polyclinic difference

### Docco pricing principles
1. **WhatsApp and SMS always included** — no per-message charges, ever
2. **Broadcast messages** — chargeable (this is actually marketing, not patient care comms)
3. **Tier by clinic size**, not by feature: Solo doctor / Small clinic / Polyclinic / Hospital
4. **Free onboarding migration** — remove the switching cost from competitors
5. **Referral discounts built in** from launch

---

## Implementation Roadmap

### Phase 1 — Foundation (Months 1-4)
- Core EMR pad with specialty configuration
- Appointment management and queue
- Billing with GST
- WhatsApp integration (automated comms, free)
- ABHA integration
- Offline mode

### Phase 2 — Intelligence (Months 5-8)
- AI Scribe built into pad
- Drug interaction checker
- Pediatric dose calculator
- ICD-10/11 integration
- Template AI generation
- Growth charts and vitals graphs
- Internal clinic chat

### Phase 3 — Ecosystem (Months 9-14)
- In-house pharmacy module
- In-house lab module
- Partner lab integration
- DoccoPay (patient lending)
- Gatekeeper bot (AI triage on WhatsApp)
- Multi-location and polyclinic admin
- Full analytics dashboard

### Phase 4 — Scale (Months 15-18)
- White-label offering
- Hospital-grade IPD expansion
- Telemedicine platform offering
- API for insurance and third-party integrations
- "Dost Doctor" referral program launch

---

## Key Differentiators Summary

| Dimension | Eka Care | Docco |
|---|---|---|
| WhatsApp/SMS cost | Per-message charges | Always free |
| Offline support | None | Full offline-first |
| Mobile app | Limited features | 100% parity with web |
| Pediatric dosing | Manual | Auto-calculated from weight |
| Drug interaction | None | Automatic pre-save check |
| ICD coding | None | ICD-10 + ICD-11 |
| Pharmacy module | None | Full native module |
| Lab module | None | Full native module |
| Bulk reschedule | None | 1-click any date |
| Multi-doctor admin | Limited | Full polyclinic panel |
| Template creation | Clunky, in-visit only | AI-generated, any time |
| Growth charts | None | WHO auto-print on Rx |
| Google Reviews | Manual setup only | Automated post-visit funnel |
| Internal chat | None | Built-in doctor-staff chat |
| Patient dues | Basic | Full tracking + auto-reminders |
| GST billing | Not supported | Full GST-compliant |
| Vaccination scheduler | Basic | Full schedule + smart reminders |
| AI in EMR | Separate product (EkaScribe) | Built into pad |
| Family accounts | Not linked | Under one mobile number |

---

*Blueprint prepared June 2026. Docco v1.0 concept document.*
