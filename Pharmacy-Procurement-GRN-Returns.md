# Pharmacy Procurement — GRN Returns

## Overview

A **GRN Return** records items that were received via GRN but need to be sent back to the supplier — due to damage, wrong items, expiry at receipt, or quantity discrepancies.

The HMIS pharmacy module supports GRN returns with optional approval and costing workflows.

---

## Initiating a GRN Return

**Navigation:** Pharmacy → Procurement → GRN Return

**Steps:**
1. Search for the original GRN by number or date.
2. Select the GRN.
3. Choose the items to return and enter quantities.
4. Enter a reason for the return.
5. Save as a return request.

---

## GRN Return with Approval Workflow

For deployments requiring supervisor sign-off:

**Workflow:**
```
Create Return Request → Submit → Approve → Finalize
```

**Approve queue:** Pharmacy → Procurement → GRN Return List to Approve  
**Finalize queue:** Pharmacy → Procurement → GRN Return List to Finalize

---

## GRN Return with Costing

When the return involves a credit note or financial adjustment:

**Navigation:** Pharmacy → Procurement → GRN Return with Costing

1. Select the return request.
2. Enter the **supplier credit note number** and amount.
3. Finalize to update financial records.

---

## Stock Impact

| Action | Stock Effect |
|--------|-------------|
| GRN Return (saved) | Reduces stock for returned quantities |
| GRN Return Cancelled | Reverses the stock reduction |

---

## Reprinting a GRN Return

**Navigation:** Pharmacy → Procurement → Reprint GRN Return

---

## Direct Purchase Returns

Items received via Direct Purchase (without a PO) can also be returned through a separate workflow.

**Navigation:** Pharmacy → Procurement → Direct Purchase Return

The approval workflow mirrors the GRN return process:
- Direct Purchase Return Request
- Approve queue
- Finalize queue

---

## Related Articles

- [Pharmacy Procurement — GRN and Goods Receipt](Pharmacy-Procurement-GRN)
- [Pharmacy Procurement — Purchase Orders](Pharmacy-Procurement-Purchase-Orders)
- [Pharmacy Procurement — Supplier Payments](Pharmacy-Procurement-Supplier-Payments)
- [Supply Chain and Procurement Overview](Supply-Chain-and-Procurement-Overview)
