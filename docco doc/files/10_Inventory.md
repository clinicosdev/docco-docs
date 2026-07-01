# Docco — Product Requirements Document
## 10. Inventory (Pharmacy)

**Status:** Approved · **Owner:** Head of Product · **Module owner (Eng):** Operations Team
**Requirement ID prefix:** `INV`

---

### 1. Purpose

The Inventory module governs in-house pharmacy stock management: item catalog, batch tracking, expiry management, drug dispense from prescription, purchase orders, and supplier management. It produces pharmacy sales receipts (a subtype of BIL receipt) and feeds stock-level data to clinical modules for dispense safety.

### 2. Problem

In-house pharmacy is how most small-to-medium clinics generate 30–50% of their revenue, yet it is managed with paper ledgers, WhatsApp messages to suppliers, and a monthly stock-count done by guesswork. Expired drugs are dispensed because no one tracked expiry dates systematically. Revenue leaks because dispenses go unrecorded against the prescription.

### 3. Business value

Pharmacy module adoption is a significant ARPU (average revenue per user) driver. Clinics that use Docco for pharmacy become sticky on two dimensions: financial (pharmacy revenue is now tracked in Docco) and operational (their drug inventory is in the system, switching means migrating stock data).

### 4. Goals

- Batch-level drug inventory with expiry tracking and FIFO dispense.
- Low-stock alerts at configurable reorder thresholds per item.
- Prescription-linked dispense: dispense from a prescription deducts stock and generates a pharmacy receipt automatically.
- Supplier management and purchase order creation.
- Branch-level stock isolation (Branch A and Branch B have independent stock levels).

### 5. Non-goals

- In-house lab test kits or consumables (tracked as inventory items in a future Lab Inventory submodule, out of scope for Phase 1).
- Drug formulation or compounding workflows.
- Retail pharmacy counter serving walk-in patients not already registered in Docco (this module serves the clinic's internal pharmacy, not a standalone retail pharmacy).

### 6. Dependencies

| Depends on | Reason |
|---|---|
| `03_Workspace.md` | Stock is branch-scoped |
| `08_EMR.md` | Dispense is triggered by a finalized prescription |
| `09_Billing.md` | Pharmacy dispense generates a BIL receipt |
| `05_RBAC.md` | Pharmacist role gates dispense and inventory management |

| Depended on by | Reason |
|---|---|
| `14_Analytics.md` | Inventory data populates pharmacy analytics |
| `15_Notifications.md` | Low-stock and expiry alerts sent to staff |

### 7. Business rules

- **INV-RULE-01:** Every item in inventory is tracked at the batch level. A batch has: item, batch number, expiry date, quantity, purchase price, MRP. Multiple batches of the same drug can coexist; dispense uses FIFO (earliest expiry first) automatically.
- **INV-RULE-02:** A batch with an expiry date in the past cannot be dispensed. Attempting to dispense an expired batch is blocked with a specific error naming the batch and expiry date.
- **INV-RULE-03:** Dispense from a prescription deducts stock atomically. If stock is insufficient to fulfill the prescribed quantity, partial dispense is supported — the pharmacist records how much was dispensed; the remaining quantity is noted as pending for the patient to collect later.
- **INV-RULE-04:** Stock levels can only be modified through defined operations: purchase receipt (stock in), dispense (stock out), stock adjustment (manual correction with mandatory reason), or return (stock back in). There is no direct quantity-edit field — all changes are transactional movements.
- **INV-RULE-05:** A low-stock alert fires when an item's total available quantity (across all unexpired batches at a branch) falls below the item's configured reorder point. The alert is sent once per item per day (not repeatedly per transaction).
- **INV-RULE-06:** Branch-level stock is isolated. A dispense at Branch A deducts from Branch A's stock only. Cross-branch stock transfer is a deliberate, recorded operation (stock-out at source branch, stock-in at destination branch) — never automatic.
- **INV-RULE-07:** Purchase orders are internal records used for supplier tracking. They do not automatically create stock — a purchase receipt (goods received confirmation) is the event that adds stock to inventory.

### 8. User stories

**INV-001**
As a pharmacist receiving a new drug shipment,
I want to add the batch to inventory with its batch number, expiry date, and quantity,
So that stock levels are accurate from the moment the shipment is received.

*Acceptance Criteria*
- Given I create a purchase receipt for a supplier, enter line items with batch number, quantity, MRP, and expiry, When I save, Then stock for each item increases by the received quantity at the specified batch.
- Given I enter an expiry date in the past accidentally, When I try to save, Then a warning is shown: "This batch has already expired. Are you sure you want to add it?" — I must explicitly confirm, and the batch is flagged as expired-at-receipt in the audit.

**INV-002**
As a pharmacist dispensing drugs against a prescription,
I want the system to automatically select the earliest-expiring batch (FIFO),
So that older stock is always dispensed first without manual tracking.

*Acceptance Criteria*
- Given a prescription for Amoxicillin 500mg x 15 tablets and two batches exist (Batch A: 10 tablets expiring June 2026, Batch B: 20 tablets expiring December 2026), When I process the dispense, Then 10 tablets are taken from Batch A and 5 from Batch B automatically, with the split shown to the pharmacist for confirmation.

**INV-003**
As a pharmacist,
I want to be alerted when a drug's stock falls below its reorder point,
So that I can place an order before the drug runs out entirely.

*Acceptance Criteria*
- Given Paracetamol 500mg has a reorder point of 50 tablets and current stock is 48, When a dispense brings the level to 47, Then a low-stock alert is sent via in-app notification to the Pharmacist and Admin.
- Given the same item triggers a low-stock alert today, When another dispense happens tomorrow (still below reorder point), Then only one alert per day is sent — not one per dispense.

**INV-004**
As a clinic Admin,
I want to do a manual stock adjustment when a physical count reveals a discrepancy,
So that the digital inventory reflects reality even when dispenses weren't perfectly recorded.

*Acceptance Criteria*
- Given I initiate a stock adjustment for Metformin 500mg (physical count shows 80 tablets, system shows 95), When I enter the corrected quantity and a reason (e.g., "Physical count discrepancy"), Then the adjustment is recorded as a stock movement with the reason, timestamped and attributed to me, and the system quantity updates to 80.

### 9. Edge cases

| Edge case | Expected behavior |
|---|---|
| Drug not in the item catalog is on a prescription | Pharmacist can create a new item on the fly from the dispense screen. Item is added to the catalog with the information entered; the dispense proceeds. |
| Prescription requests more quantity than available in stock | Partial dispense is processed for the available quantity. The remaining quantity is flagged as "pending dispense" on the prescription. Patient is informed of partial supply. |
| Item's entire stock has expired | Item shows as "Out of stock (all batches expired)" in the dispense interface. Dispense is blocked. New batch must be received before dispense resumes. |
| Two pharmacists attempt to dispense the last 5 units of a drug simultaneously | Atomic stock deduction in the database (row-level lock on the batch record) prevents both from succeeding. Second dispense attempt returns "Insufficient stock" error and is prompted to check current stock before retrying. |
| Supplier deleted from the supplier list after POs have been raised against them | Supplier record is soft-deleted. Historical POs retain the supplier reference and name. New POs cannot be created for the deleted supplier. |

### 10. Permissions

| Action | Owner | Admin | Doctor | Pharmacist | Receptionist | Accountant |
|---|---|---|---|---|---|---|
| Add items to catalog | Yes | Yes | No | Yes | No | No |
| Receive stock (purchase receipt) | Yes | Yes | No | Yes | No | No |
| Dispense from prescription | Yes | Yes | No | Yes | No | No |
| Manual stock adjustment | Yes | Yes | No | Yes (with reason) | No | No |
| View stock levels | Yes | Yes | Yes (read) | Yes | No | Yes (value only) |
| Create/edit purchase order | Yes | Yes | No | Yes | No | No |
| Manage suppliers | Yes | Yes | No | Yes | No | No |
| Cross-branch stock transfer | Yes | Yes | No | No | No | No |
| Export inventory data | Yes | Yes | No | No | No | Yes |

### 11. Validation

| Field | Rule |
|---|---|
| Batch number | Free text; max 50 chars; not required to be unique |
| Expiry date | Cannot be more than 20 years in the future (catches data entry errors) |
| Quantity received | Integer > 0 |
| Reorder point | Integer ≥ 0; 0 means no alert |
| Stock adjustment reason | Required; minimum 10 characters |
| MRP | Positive decimal; max 6 digits before decimal |

### 12. Notifications

| Event | Channel | Recipient |
|---|---|---|
| Low stock alert | In-app | Pharmacist, Admin |
| Batch expiring within 30 days | In-app | Pharmacist, Admin |
| Batch expired (in stock, not yet disposed) | In-app (daily digest) | Pharmacist, Admin |
| Cross-branch transfer completed | In-app | Both branch Admins |

### 13. Analytics events

| Event | Properties | Purpose |
|---|---|---|
| `inventory.stock_received` | item_count, total_value | Procurement tracking |
| `inventory.dispensed` | drug_name, quantity, from_prescription (bool) | Dispense pattern |
| `inventory.low_stock_triggered` | item_name, current_qty, reorder_point | Stock management effectiveness |
| `inventory.adjustment_made` | reason_category, variance_units | Shrinkage monitoring |

### 14. Success metrics

| Metric | Target |
|---|---|
| Stockout rate (dispenses blocked by zero stock) | ≤ 2% of all dispense attempts |
| Expired drug dispense incidents | 0 |
| Inventory reconciliation accuracy (system vs physical count) | ≤ 2% variance per quarterly audit |

### 15. Future considerations

- Automatic reorder via supplier integration (send PO automatically when reorder point is hit) — Phase 3.
- Drug expiry disposal workflow with regulatory documentation — Phase 2.
- Wholesale purchase pricing optimization (price comparison across suppliers) — Phase 3.

### 16. Open questions

| Question | Owner | Status |
|---|---|---|
| Should we support serialized tracking (individual strip-level, not just batch-level) for controlled substances in Phase 2? | Compliance + Product | Open |

### 17. Out of scope

- Lab consumables inventory — future Lab Inventory submodule
- Full retail pharmacy (over-the-counter, non-prescription sales) beyond simple walk-in dispense

---
*Module PRD 10 of 22. Next: `11_Lab.md`.*
