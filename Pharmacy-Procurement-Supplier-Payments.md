# Pharmacy Procurement — Supplier Payments

## Overview

After a GRN is finalized and costed, a **Supplier Payment** bill can be raised to record the payment made to the supplier against one or more GRNs or direct purchases.

Supplier payments in HMIS are bill-based — each payment generates a payment bill linked to the source GRN(s).

---

## Recording a Supplier Payment

**Navigation:** Pharmacy → **Supplier Payments** → **Manage Supplier Payments** tab → **Settle Bills By Supplier** (or **Bills to Settle**)

**Steps:**
1. Select the supplier (Credit Company).
2. The system lists all unsettled, finalized GRNs for that supplier.
3. Select the GRN(s) to include in this payment.
4. Enter the payment amount and payment method (cheque, bank transfer, cash).
5. Enter the **voucher/cheque number** and **payment date**.
6. Click **Save** to generate the payment bill.

---

## Viewing and Searching Supplier Payments

**Navigation:** Pharmacy → **Supplier Payments** → **Manage Supplier Payments** tab → **Settled Payments**

- Filter by date range.
- Click **Manage** on a payment to open it.
- Click **Reprint** to print the voucher again.

---

## Cancelling a Supplier Payment

A supplier payment bill can be cancelled if not yet reconciled with accounts.

**Navigation:** Pharmacy → **Supplier Payments** → **Manage Supplier Payments** tab → **Settled Payments** → **Manage** → **Cancel**

> **Warning:** Cancelling a payment re-opens the linked GRN(s) as unsettled.

---

## Known Issues

- **Issue #18592** — The settled bills list incorrectly includes unsettled GRN/DP payments, causing an error page when viewing the voucher (under investigation).

---

## Supplier Management

Suppliers are managed as **Credit Companies** under the Administration module.

**Navigation:** Administration → Manage Institutions → Credit Companies → Manage Credit Companies

Each supplier record includes:
- Name and institution code
- Contact information
- Credit terms

For more details, see [Stores — Supplier Management](Stores-Supplier-Management).

---

## Related Articles

- [Pharmacy Procurement — GRN and Goods Receipt](Pharmacy-Procurement-GRN)
- [Pharmacy Procurement — GRN Returns](Pharmacy-Procurement-GRN-Returns)
- [Pharmacy Procurement — Purchase Orders](Pharmacy-Procurement-Purchase-Orders)
- [Supply Chain and Procurement Overview](Supply-Chain-and-Procurement-Overview)
