# Pharmacy Procurement — Purchase Orders

## Overview

A **Purchase Order (PO)** is a formal request sent to a supplier to procure pharmaceutical items or medical supplies. In the HMIS pharmacy module, purchase orders go through a structured workflow from request to approval to receipt via GRN.

---

## Purchase Order Request

Before a full PO is created, a **Purchase Order Request** can be raised to indicate procurement needs.

**Navigation:** Pharmacy → Procurement → **Purchase Orders** tab → **Create PO**

**Steps:**
1. Select the requesting department.
2. Add items with required quantities.
3. Save the request.
4. The request moves to the approval queue.

> **Tip:** Items currently below reorder level are highlighted to assist in quantity decisions.

---

## Creating a Purchase Order

**Navigation:** Pharmacy → Procurement → **Purchase Orders** tab → **Create PO**, then **Finalize POs**

**Steps:**
1. Select the supplier (Credit Company) from the autocomplete.
2. Select the requesting/ordering department.
3. Add items — enter item name, quantity, and expected unit price.
4. Review the item list for completeness.
5. Click **Save** to generate the PO bill.

The system assigns a unique **PO number** automatically.

---

## PO Approval Workflow

If approval is configured:

1. The created PO appears in the **PO Approval Queue**.
2. An authorised user reviews and approves or rejects.
3. Approved POs become available for GRN creation.
4. Rejected POs are returned with comments.

**Navigation:** Pharmacy → Procurement → **Purchase Orders** tab → **PO Approval**

---

## PO List and Reprint

All purchase orders can be listed and reprinted.

**Navigation:** Pharmacy → Procurement → **GRN** tab → **Create GRN from PO**

- Search by date range.
- Click **View PO** (View and Print Purchase Order) on an approved PO to see and reprint it.

---

## Cancelling a Purchase Order

A PO that has not yet been received via GRN can be cancelled.

**Navigation:** Pharmacy → **Returns and Cancellations** → **Other Functions** tab → **Multiple Purchase Order Cancellation**

1. Set the date range and click **Search Saved PO** or **Search Finalized PO**.
2. Tick the POs to cancel and click **Cancel Selected PO**.
3. A cancelled PO cannot be used for GRN creation.

To stop receiving against a PO without cancelling it, use **PO Close** on the **Create GRN from PO** list (Pharmacy → Procurement → **GRN** tab).

> **Note:** POs that already have GRNs linked cannot be cancelled.

---

## Known Issues

- **Issue #5742** — Store PO cancellation has a reported bug (Store module; pharmacy PO is separate).
- **Issue #14087** — Items should be addable during PO approval screen (pending).
- **Issue #19122** — Items below reorder level should be listed during PO creation (under development).
- **Issue #18561** — System allows multiple open GRNs for the same PO before the first is approved (under review).

---

## Related Articles

- [Pharmacy Procurement — GRN and Goods Receipt](Pharmacy-Procurement-GRN)
- [Pharmacy Procurement — GRN Returns](Pharmacy-Procurement-GRN-Returns)
- [Pharmacy Procurement — Supplier Payments](Pharmacy-Procurement-Supplier-Payments)
- [Supply Chain and Procurement Overview](Supply-Chain-and-Procurement-Overview)
