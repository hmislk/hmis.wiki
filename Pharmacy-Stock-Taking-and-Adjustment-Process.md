# Pharmacy Stock Taking and Adjustment Process

## Overview

Stock taking in the pharmacy system is implemented through **bill-based artefacts** that capture both the system snapshot and the subsequent adjustments. This ensures that every stage of the process—counting, reconciliation, authorisation, and adjustment—is traceable within the same accounting and audit framework used for other pharmacy operations.

---

## Key Artifacts

1. **Stock Bill (Snapshot Bill)**

   * Generated at the start of a stock take.
   * Serves as the **system snapshot** of stock on hand at a defined cut-off point.
   * Each **Bill Item** corresponds to a **Stock Record** identified by:

     * **Stock ID** (unique per batch + location)
     * **Batch Number**
     * **Expiry Date**
     * **Item Code** and **Item Name**
     * **Category**

2. **Stock Count Sheet (Excel Extract)**

   * Downloadable Excel file generated from the Snapshot Bill.
   * May contain **system quantities** (Guided Count) or exclude them (Blind Count), depending on configuration.
   * Acts as the data collection tool for recording **Physical Quantities**.

3. **Physical Count Bill**

   * Created when the completed Stock Count Sheet is uploaded back into the system.
   * References both the **original Snapshot Bill** and its **Bill Items**.
   * Stores user-entered **Physical Quantities** alongside system snapshot values.

4. **Authorisation Workflow**

   * Physical Count Bill is routed to an **Authoriser** (e.g., Pharmacy Manager).
   * Authorisation confirms validity of entered quantities.
   * Audit logs track reviewer, timestamp, and decision.

5. **Stock Adjustment Bill**

   * Automatically generated after authorisation.
   * Contains item-level adjustments:

     * **Stock Gain** (Physical > System)
     * **Stock Loss** (Physical < System)
   * Posted directly to the **Inventory Ledger**.

6. **Audit Trail**

   * Comprehensive logging of all bills, item references, approvals, and stock movements.
   * Enables regulatory compliance and retrospective review.

---

## Process Flow

### 1. Initiation (System Snapshot)

* A **Snapshot Bill** is generated to freeze stock balances at the selected cut-off time.
* Each stock entry in the bill is linked to a **Stock ID** (batch + location).
* A **Stock Count Sheet** (Excel) is produced for field use.

### 2. Physical Counting

* Pharmacy staff conduct batch-wise counts, including **expiry dates and lot numbers**.
* Counts are recorded in the downloaded Excel sheet.
* Physical quantities are entered against each Stock ID.

### 3. Upload and Reconciliation

* The filled Stock Count Sheet is uploaded back into the system.
* A **Physical Count Bill** is created, referencing the Snapshot Bill and its items.
* Variances are calculated:

  * **System Quantity** vs. **Physical Quantity**.

### 4. Authorisation

* The Physical Count Bill enters an **authorisation queue**.
* The Pharmacy Manager or designated authority reviews variances.
* Options: Approve, Reject, or Request Recount.

### 5. Adjustment Posting

* Upon authorisation, the system generates a **Stock Adjustment Bill**.
* Adjustments are applied item-wise:

  * **Gain Bill Items** increase stock.
  * **Loss Bill Items** decrease stock.
* Adjustments are committed to the **Inventory Ledger**.

### 6. Closure

* All three bills (Snapshot, Physical Count, Adjustment) remain linked for audit.
* Reports can be generated for **regulatory submission** or **internal review**.

---

## Technical Considerations

* **Bill Referential Integrity**: Every Physical Count Bill must reference the Snapshot Bill and its Bill Items for traceability.
* **Stock ID as Primary Reference**: Ensures uniqueness and avoids duplication when multiple batches of the same item exist.
* **Excel Integration**: Import/export modules must validate:

  * Stock ID correctness
  * Numeric formats for Physical Quantities
  * Missing or duplicate entries
* **Approval Workflow**: Implement **role-based access control** (RBAC) to restrict authorisation to designated officers.
* **Audit Compliance**: Maintain immutable audit logs of all bill states (Draft, Uploaded, Authorised, Posted).
* **Financial Integration**: Stock Adjustment Bills may optionally post to **General Ledger (GL)** accounts for accounting compliance.

---

## Example Data Flow

1. **Snapshot Bill (ID: SB-2025-08-01)**

   * 500 items captured at 08:00.
   * Bill Items linked to Stock IDs (batch + location).

2. **Stock Count Sheet (Excel)**

   * Columns: Stock ID, Code, Name, Category, Batch, Expiry, System Qty (optional), Physical Qty.

3. **Physical Count Bill (ID: PCB-2025-08-02)**

   * Upload processed.
   * Variances: 25 items flagged.

4. **Authorisation**

   * Approved by Chief Pharmacist on 2025-08-03.

5. **Stock Adjustment Bill (ID: SAB-2025-08-03)**

   * 10 Gains (unrecorded returns).
   * 15 Losses (expired stock, shrinkage).
   * Posted to Inventory Ledger.

---

## Standards Alignment

* **GS1**: Stock IDs may incorporate GS1 barcodes for item + batch traceability.
* **WHO Good Pharmacy Practice (GPP)**: Requires documented and auditable stock reconciliations.
* **ISO 9001 / 13485**: Supports quality management by enforcing controlled documentation and traceability.
* **IFRS/IPSAS**: Adjustment Bills may feed into financial statements under inventory accounting standards.

---

## Conclusion

This bill-based approach to stock taking ensures a **robust, auditable, and standards-compliant process**. By linking Snapshot Bills, Physical Count Bills, and Adjustment Bills, the system provides full traceability from **system snapshot → physical verification → authorised adjustment**. This framework enhances accuracy, accountability, and compliance in pharmacy logistics management.

