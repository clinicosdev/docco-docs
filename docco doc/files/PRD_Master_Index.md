# Docco PRD Master Index
**Version:** 1.0 · **Status:** Complete · **Last updated:** June 2026

---

## Document set: 23 PRD files, one per module

This index is the navigation layer for the Docco Product Requirements Document set. Each module PRD is a standalone, independently testable document. Together they constitute the complete product specification for the Docco platform.

All documents in this set:
- Use the format, principles, and precedence defined in `00_Product_Vision.md`
- Do NOT redefine architecture (see `Docco_Architecture_Spec.md`)
- Are considered active and version-controlled alongside the codebase

---

## PRD file listing

| # | File | Module | Req. ID prefix | Status |
|---|---|---|---|---|
| 00 | `00_Product_Vision.md` | Product Vision and Principles | — | Approved |
| 01 | `01_Authentication.md` | Authentication | AUTH | Approved |
| 02 | `02_Organization.md` | Organization / Tenant | ORG | Approved |
| 03 | `03_Workspace.md` | Workspace / Branches / Departments | WS | Approved |
| 04 | `04_Membership.md` | Membership and Invitations | MEM | Approved |
| 05 | `05_RBAC.md` | Roles and Permissions | RBAC | Approved |
| 06 | `06_Patients.md` | Patient Master Record | PAT | Approved |
| 07 | `07_Appointments.md` | Appointments and Queue | APT | Approved |
| 08 | `08_EMR.md` | EMR and Prescriptions | EMR | Approved |
| 09 | `09_Billing.md` | Billing and Receipts | BIL | Approved |
| 10 | `10_Inventory.md` | Pharmacy and Inventory | INV | Approved |
| 11 | `11_Lab.md` | Lab Module | LAB | Approved |
| 12 | `12_WhatsApp.md` | WhatsApp OS | WA | Approved |
| 13 | `13_AI.md` | AI Engine | AI | Approved |
| 14 | `14_Analytics.md` | Analytics and Reporting | ANL | Approved |
| 15 | `15_Notifications.md` | Notifications | NOT | Approved |
| 16 | `16_Settings.md` | Settings | SET | Approved |
| 17 | `17_Admin.md` | Platform Admin | ADM | Approved |
| 18 | `18_Marketplace.md` | Marketplace | MKT | Approved |
| 19 | `19_Mobile.md` | Mobile App | MOB | Approved |
| 20 | `20_Offline.md` | Offline Mode | OFF | Approved |
| 21 | `21_APIs.md` | Public API | API | Approved |
| 22 | `22_Integrations.md` | Named Integrations | INTG | Approved |

---

## Module dependency map

```
Platform foundations — read first
  00 Vision  →  01 Auth  →  02 Organization  →  03 Workspace
  04 Membership  →  05 RBAC

Clinical core — read second
  06 Patients  →  07 Appointments  →  08 EMR  →  11 Lab  →  13 AI

Revenue and operations — read third
  09 Billing  →  10 Inventory  →  14 Analytics

Communication layer
  12 WhatsApp  →  15 Notifications

Platform management
  16 Settings  →  17 Admin

Ecosystem and extensibility
  18 Marketplace  →  21 APIs  →  22 Integrations

Cross-cutting concerns
  19 Mobile  →  20 Offline
```

---

## Requirement ID prefix reference

| Prefix | Module |
|---|---|
| AUTH | 01 Authentication |
| ORG | 02 Organization |
| WS | 03 Workspace |
| MEM | 04 Membership |
| RBAC | 05 RBAC |
| PAT | 06 Patients |
| APT | 07 Appointments |
| EMR | 08 EMR |
| BIL | 09 Billing |
| INV | 10 Inventory |
| LAB | 11 Lab |
| WA | 12 WhatsApp |
| AI | 13 AI |
| ANL | 14 Analytics |
| NOT | 15 Notifications |
| SET | 16 Settings |
| ADM | 17 Admin |
| MKT | 18 Marketplace |
| MOB | 19 Mobile |
| OFF | 20 Offline |
| API | 21 APIs |
| INTG | 22 Integrations |

---

## Companion documents in this set

| Document | Purpose |
|---|---|
| `Docco_Architecture_Spec.md` | 20-section system architecture specification |
| `Docco_Brand_Guidelines.md` | Logo, color, typography, and voice |
| `Docco_Product_Blueprint.md` | Competitive analysis and feature strategy |
| `Docco_System_Design.md` | System design diagrams and service map |

---

## How to use this document set

**Product:** Amendments to any module must reference existing requirement IDs and be reconciled against `00_Product_Vision.md`.

**Engineering:** Business Rules = authoritative behavior. Edge Cases = test case catalog. Permissions = RBAC enforcement requirements per endpoint.

**QA:** Every User Story acceptance criterion (Given / When / Then) is a test case. Every edge case row is a test case.

**Design:** PRDs define behavioral and permission constraints. Visual design is a separate deliverable constrained by, not prescribed by, this document set.

**Customer Success and Sales:** Goals and Success Metrics define what each module is measured against. Future Considerations previews the product roadmap.

---

*Docco PRD Master Index · June 2026 · Head of Product.*
