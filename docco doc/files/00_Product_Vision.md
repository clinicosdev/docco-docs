# Docco — Product Requirements Document
## 00. Product Vision

**Status:** Approved · **Owner:** Head of Product · **Last updated:** June 2026
**Audience:** Product, Design, Engineering, QA, Marketing, Sales, Customer Success, Support

---

### 1. What Docco is

Docco is an Operating System for Clinics. It is not a clinic management application — an application solves one workflow. An operating system is the substrate every workflow runs on top of.

Docco is a multi-tenant SaaS platform on which clinics and hospitals create organizations, invite staff, manage patients, prescribe medicines, bill, manage inventory, run labs, communicate with patients over WhatsApp, and operate their entire business — from a solo doctor's single-room clinic to a 200-doctor hospital chain.

Functionally, Docco combines what five categories of product do separately, applied to Indian healthcare:

| Category | What Docco takes from it |
|---|---|
| Salesforce | Organization model, RBAC, workspace-based multitenancy |
| Stripe | Billing, subscriptions, payment infrastructure, developer-grade APIs |
| Slack | Member invitations, roles, real-time collaboration patterns |
| Notion | Configurable workspace, flexible records, templates |
| WhatsApp | The primary patient communication channel — not a notification add-on |
| (AI) | Clinical decision support, scribe, automation — embedded, not bolted on |

### 2. Why this exists

India has over 700,000 registered allopathic doctors and over 1 million clinics, the overwhelming majority of which run on paper, WhatsApp Business app, or fragmented point solutions (a billing tool here, an appointment app there). Existing clinic software (Eka Care, Practo Ray, HealthPlix) was built as feature checklists, not as platforms — they cannot support a 10-branch hospital chain and a solo dermatologist with the same architecture, so they compromise both.

Docco is built platform-first specifically so the same system serves both ends of that spectrum without forking the codebase or the data model.

### 3. Who this is for

**Primary segment:** Independent doctors and small clinics (1–5 doctors) in Tier 2/3 Indian cities. This segment is underserved, price-sensitive, and currently runs on WhatsApp Business + paper + Tally.

**Expansion segment:** Multi-branch clinic chains and polyclinics (5–50 doctors across locations).

**Enterprise segment (Phase 3+):** Hospital chains, diagnostic chains, and corporate healthcare providers requiring SSO, dedicated infrastructure, and compliance certifications.

### 4. What Docco is not

- Docco is not an insurance product.
- Docco is not a telemedicine marketplace that connects patients to unknown doctors (it is a tool for a doctor's *existing* practice).
- Docco is not a consumer health app — the patient-facing surface exists to serve the doctor-patient relationship, not to be a destination in itself.
- Docco does not practice medicine. AI features assist clinical documentation and decision support; they never autonomously prescribe, diagnose, or act without a licensed practitioner's review and approval.

### 5. Product principles

These principles override feature-level decisions whenever they conflict.

**P1 — The doctor's brand is the brand the patient sees.** Docco is invisible infrastructure to the patient. WhatsApp messages, prescriptions, and receipts carry the clinic's identity, not Docco's, except for a minimal "Powered by Docco" footer.

**P2 — Zero-configuration is the default experience.** A new clinic should be productive within their first session without reading documentation. Specialty presets, sensible defaults, and progressive disclosure of advanced settings are mandatory design constraints, not nice-to-haves.

**P3 — Offline is not a fallback, it is a requirement.** Any workflow core to running a clinic (registration, prescription writing, queue management) must function with zero connectivity and sync without data loss when connectivity returns.

**P4 — Every workflow-critical communication is free.** Appointment confirmations, prescription delivery, and follow-up reminders sent via WhatsApp/SMS carry no per-message cost to the clinic. This is a product principle, not just a pricing decision — it shapes which features are core (free) versus premium (metered).

**P5 — Clinical data is append-only and auditable.** No feature may allow silent overwrite or deletion of finalized clinical or financial records. This principle is non-negotiable across every module PRD in this set.

**P6 — Platform before features.** Every new capability is built as a module that plugs into the existing organization → membership → RBAC → resource model. No feature may introduce a parallel identity, tenancy, or permission system.

### 6. Strategic goals (FY2026–FY2028)

| Goal | Metric | Target |
|---|---|---|
| Clinic adoption | Active paying organizations | 10,000 by end of FY2027 |
| Doctor retention | 90-day retention rate | ≥ 75% |
| Workflow completeness | % of clinics using ≥3 modules (EMR, Billing, WhatsApp minimum) | ≥ 60% |
| Patient communication reach | WhatsApp messages delivered/month | 50M by end of FY2027 |
| Platform reliability | Core API uptime | 99.9% |
| Enterprise readiness | Hospital chains (10+ doctors) onboarded | 50 by end of FY2028 |

### 7. Out of scope for this document set

This PRD set defines product requirements for modules 01–22. It does not redefine:
- System architecture (see Architecture Specification v1.0)
- Database schema (see Architecture Specification, Section 7)
- UI/visual design (see Design System, maintained separately by Design)
- Pricing and packaging (see Commercial Strategy, maintained separately by Revenue)

Where this document references architecture decisions (tenant model, RBAC, event bus), it treats them as fixed constraints, not subjects for redesign.

### 8. How to read this document set

Each module PRD (01–22) is self-contained and independently testable. Module PRDs reference each other via Requirement IDs (e.g., `APT-014`) rather than duplicating specification. Dependencies between modules are explicitly mapped in each document's Dependencies section.

Requirement ID prefixes used across this set:

| Prefix | Module |
|---|---|
| AUTH | Authentication |
| ORG | Organization |
| WS | Workspace |
| MEM | Membership |
| RBAC | Roles & Permissions |
| PAT | Patients |
| APT | Appointments |
| EMR | EMR / Prescriptions |
| BIL | Billing |
| INV | Inventory |
| LAB | Lab |
| WA | WhatsApp |
| AI | AI Engine |
| ANL | Analytics |
| NOT | Notifications |
| SET | Settings |
| ADM | Admin |
| MKT | Marketplace |
| MOB | Mobile |
| OFF | Offline |
| API | Public API |
| INTG | Integrations |

---

*This document is the root reference for all module PRDs. Any conflict between a module PRD and this document is resolved in favor of this document, and must be raised to Product for reconciliation.*
