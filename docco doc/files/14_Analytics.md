# Docco — Product Requirements Document
## 14. Analytics

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Data Platform Team
**Requirement ID prefix:** `ANL`

---

### 1. Purpose

This module governs clinic-facing operational and financial analytics: revenue reporting, patient footfall trends, doctor performance, inventory turnover, and follow-up conversion. It is distinct from Docco's own internal product analytics (referenced throughout other module PRDs as "Analytics events," which feed Docco's product team, not the clinic).

### 2. Problem

Clinic owners currently have no unified view of their business performance — revenue sits in a billing tool or notebook, patient volume is tracked informally if at all, and decisions about staffing, inventory, and service pricing are made without data. Existing clinic software in this market either lacks reporting entirely or requires exporting to Excel for any meaningful analysis.

### 3. Business value

Analytics is a strong retention lever — a clinic owner who relies on Docco's dashboard to understand their business has high switching cost. It is also the foundation for any future data-driven product (benchmarking against anonymized peer clinics, AI-driven operational suggestions).

### 4. User value

A clinic owner opens a dashboard and immediately understands today's, this month's, and this quarter's performance — revenue, patient volume, follow-up conversion — without needing to export anything or involve an accountant for basic visibility.

### 5. Goals

- Provide real-time and historical revenue reporting broken down by service line, doctor, and branch.
- Provide patient footfall and follow-up conversion tracking.
- Provide inventory turnover and wastage reporting (referencing `10_Inventory.md` data).
- Ensure all analytics queries run against a read-optimized data store, never impacting primary transactional database performance.

### 6. Non-goals

- This module does not define Docco's own internal product/usage analytics (the "Analytics events" tables referenced in every other module PRD) — those serve Docco's product team and are a separate internal system, not a clinic-facing deliverable.
- This module does not implement predictive analytics or AI-driven business suggestions in Phase 1 — tracked as a future consideration.
- This module does not define data export format specifics beyond the general capability — see Validation section for baseline requirements.

### 7. Stakeholders

| Stakeholder | Interest |
|---|---|
| Clinic Owners | Primary consumers; business decision-making depends on this data |
| Accountants | Need accurate revenue/financial reporting reconciled with `09_Billing.md` |
| Customer Success | Dashboard engagement is a strong retention signal worth monitoring |
| Engineering (Data Platform team) | Must keep analytics queries fully isolated from OLTP performance |

### 8. Primary users

Clinic Owners and Admins who view dashboards and reports. Accountants who review financial-specific reports.

### 9. Secondary users

Doctors, who may view a scoped view of their own performance (patient volume, follow-up rates) if granted visibility by the Owner/Admin.

### 10. Dependencies

| Depends on | Reason |
|---|---|
| `07_Appointments.md` | Footfall and conversion metrics derive from appointment data |
| `09_Billing.md` | Revenue reporting derives from billing data |
| `10_Inventory.md` | Stock turnover/wastage reporting derives from inventory data |
| `05_RBAC.md` | Report visibility is permission-gated |

| Depended on by | Reason |
|---|---|
| None — this is a terminal, read-only consumer module in the dependency chain |

### 11. Business rules

- **ANL-RULE-01:** Analytics data is read-only and derived — no data is ever created or edited through this module; all writes happen in the source modules (Billing, Appointments, Inventory).
- **ANL-RULE-02:** Analytics queries never execute against the primary transactional database; they execute against a dedicated read replica or purpose-built analytical store (per Architecture Spec Section 14), ensuring reporting load never degrades core EMR/billing performance.
- **ANL-RULE-03:** Revenue figures in analytics must reconcile exactly with the sum of finalized billing receipts (per `09_Billing.md`) for the same period — any discrepancy is treated as a data pipeline bug, not an acceptable rounding/timing variance beyond a defined small tolerance (e.g., receipts finalized in the last 5 minutes may lag in the analytics view due to pipeline latency).
- **ANL-RULE-04:** Doctor-level performance reporting is visible to that doctor (their own data) and to Owner/Admin roles by default; visibility to other doctors of each other's individual performance requires explicit organization configuration (off by default, to avoid an unintended competitive/surveillance dynamic among colleagues).
- **ANL-RULE-05:** Historical data retention for analytics matches the underlying source data's retention policy — analytics never independently truncates or ages out data sooner than the source-of-truth modules retain it.

### 12. User stories

**ANL-001**
As a clinic Owner,
I want to see today's revenue compared to the same day last week,
So that I can quickly gauge whether business is trending normally.

*Acceptance Criteria*
- Given I open the dashboard, When today's data is displayed, Then I see total revenue, patient count, and a comparison delta against the prior comparable period, updated within 5 minutes of the underlying transaction.

**ANL-002**
As a multi-doctor clinic Owner,
I want to see revenue broken down by doctor,
So that I can understand each doctor's contribution to the practice.

*Acceptance Criteria*
- Given multiple doctors have generated billing activity in the selected period, When I view the revenue-by-doctor report, Then each doctor's attributed revenue is shown, summing exactly to the total clinic revenue for that period.

**ANL-003**
As a clinic Accountant,
I want to export a monthly revenue report,
So that I can use it for tax filing and reconciliation with my own accounting records.

*Acceptance Criteria*
- Given I select a month and request export, When the export completes, Then I receive a structured file (CSV/Excel) with line-item detail matching the underlying receipts, not just summary totals.

**ANL-004**
As a clinic Owner,
I want to see what percentage of patients who were advised to follow up actually returned,
So that I can identify and address gaps in patient retention/care continuity.

*Acceptance Criteria*
- Given prescriptions with follow-up dates exist in the selected period, When I view the follow-up conversion report, Then I see the percentage who booked/attended a follow-up appointment within an acceptable window of the advised date, with the ability to drill into the list of non-returning patients for targeted outreach.

### 13. Edge cases

| Edge case | Expected behavior |
|---|---|
| A receipt is voided (per `BIL-RULE-04`) after it was already included in a previously viewed analytics report | The analytics view reflects current state on every fresh load (not cached indefinitely); the voided receipt's net financial effect is correctly reflected going forward; historical point-in-time report snapshots, if a clinic had exported one earlier, are not retroactively altered (the export was accurate as of its generation time). |
| Doctor is removed from the organization (per `MEM-RULE-05`) but has historical revenue attribution | Historical reports continue to correctly attribute past revenue to that doctor by name, consistent with the platform's permanent historical attribution principle (per `MEM-RULE-05`). |
| Analytics read replica lags significantly behind the primary database due to an infrastructure issue | A visible "data as of [timestamp]" indicator is always shown on the dashboard so users are never misled into believing data is more current than it is. |
| Organization spans multiple branches with different GST registration states | Revenue reporting can be filtered/grouped by branch to respect the distinct tax jurisdictions, rather than only offering an organization-wide aggregate that obscures branch-level tax reporting needs. |

### 14. Permissions

| Action | Owner | Admin | Doctor | Accountant | Others |
|---|---|---|---|---|---|
| View organization-wide revenue dashboard | Yes | Yes | No (unless granted) | Yes | No |
| View own performance (patient count, follow-up rate) | Yes | Yes | Yes | No | No |
| View other doctors' individual performance | Yes | Yes | No (unless org enables peer visibility) | No | No |
| Export financial reports | Yes | Yes | No | Yes | No |
| View inventory turnover/wastage reports | Yes | Yes | No | Yes (if granted) | No |

### 15. Validation

| Field | Validation rule |
|---|---|
| Date range filter | Must be a valid range with start ≤ end; maximum range length may be capped by plan tier (e.g., trial accounts limited to 90-day lookback) |
| Export format | CSV or XLSX; UTF-8 encoding to correctly support regional language patient/staff names in exported data |

### 16. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Scheduled report ready (e.g., weekly digest, if configured) | Email | Owner, Admin (opt-in) |
| Export completed | In-app | The requesting user |

### 17. Analytics events

(Docco's internal tracking of this module's own usage — distinct from the clinic-facing reports this module produces.)

| Event | Properties | Purpose |
|---|---|---|
| `analytics.dashboard_viewed` | report_type | Engagement tracking |
| `analytics.export_requested` | format, date_range_days | Feature usage |
| `analytics.filter_applied` | filter_type | Understanding which views matter most to users |

### 18. Success metrics

| Metric | Target |
|---|---|
| % of Owners who view the dashboard at least weekly | ≥ 60% |
| Revenue reconciliation accuracy (analytics vs. source billing data) | 100% within defined tolerance window |
| Dashboard load time (P95) | ≤ 2 seconds |
| Export completion time for a 12-month report | ≤ 30 seconds |

### 19. Failure states

| Failure | System response |
|---|---|
| Analytics data pipeline (event stream to read store) falls significantly behind | Dashboard shows the visible staleness indicator (per edge case above); a background alert notifies the Data Platform team if lag exceeds a defined SLA threshold, but the clinic-facing experience degrades to "stale but labeled," never silently wrong. |

### 20. Future considerations

- AI-driven business insights and recommendations (e.g., "Tuesdays are consistently your slowest day, consider promotional scheduling") — Phase 3, building on the AI module's capabilities.
- Anonymized peer benchmarking (e.g., "your follow-up conversion rate vs. similar specialty clinics") — requires careful privacy design and aggregate-only data handling.
- Scheduled/automated report delivery (daily/weekly/monthly digest emails) beyond the basic opt-in mentioned above.

### 21. Open questions

| Question | Owner | Status |
|---|---|---|
| Should peer-doctor performance visibility default to on for solo-owner clinics where the Owner is also the only doctor (i.e., the setting is moot), simplifying the configuration UX for that common case? | Product | Open — likely yes, but requires UX design input on how the setting is presented contextually |

### 22. Out of scope

- Docco's own internal product usage analytics infrastructure — separate internal system
- Predictive/AI-driven insights — deferred per Future Considerations

---

*Module PRD 14 of 22. Cross-references: `07_Appointments.md`, `09_Billing.md`, `10_Inventory.md`, `05_RBAC.md`.*
