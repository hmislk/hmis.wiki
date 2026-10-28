# Pharmacy Requested & Issued Drug Overview

Compare one ward medicine request with what the pharmacy actually issued for it, line by line: requested item and quantity, the item and quantity issued (including substitutes), returns and cancellations, and the net quantity the patient ended up with.

**Path:** Pharmacy → Inpatient Medication Management → **Pharmacy Requested & Issued Drug Overview**

## How to use it

1. Type the patient name or BHT number and click **Select**.
2. Pick the request in **Requested Bill**.

The page then shows:

- **Requested From / Requested User** — the ward and the person who raised the request.
- A list of every bill linked to the request, in order. Each line is labelled:
  - **Issued** — an issue made against the request
  - **Returned** — a refund of issued medicines
  - **Cancelled** — a cancelled issue, whichever cancel screen was used (including Interim Bill → Medicine and Consumable Charges → View Issue → To Cancel)
- A comparison table:

| Column | Meaning |
|---|---|
| Requested Item / Qty | What the ward asked for |
| Issued Item / Qty | What the pharmacy issued against that line (a substitute shows here under the requested item) |
| Issue Bill No | The issue bill |
| Returned / Cancelled | Quantity refunded or cancelled from that issue |
| Net Issued | Issued − Returned − Cancelled |

![Request with a cancelled issue and a re-issue](images/pharmacy_requested_issued_overview_cancelled.png)

*The first issue was cancelled, so its line shows "-2 cancelled" and a net of 0; the re-issue on the next line carries the 2 units.*

How special cases appear:

- **Issued in more than one line** — when a requested item was issued in parts (several batches, or several issues), the extra issued lines appear directly under the requested item with the requested columns left blank.
- **(Substitute)** — the pharmacy issued a different medicine for that requested line.
- **Not issued** — nothing has been issued yet for that requested line.
- **Not linked to a request line** — an issued line that is not linked to any current line of the request (for example, an item added on the issue screen). These lines are listed at the end.

## Who Can Use This

The menu item needs the **PharmacySummaryViews** privilege.

## Related pages

- [Inpatient Pharmacy Requests](Inpatient-Pharmacy-Requests)
- [Inpatient Pharmaceutical Management](Inpatient-Pharmaceutical-Management)

[Back](https://github.com/hmislk/hmis/wiki/Inward)
