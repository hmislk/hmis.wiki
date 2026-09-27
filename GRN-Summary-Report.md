# GRN Summary Report

## Overview

The **GRN Summary Report** lists Pharmacy GRNs and Direct Purchases for a
date range — one row per bill, whichever combination of **Approved**,
**Cancelled**, or **Returned** it currently is — with the bill's **Amount**,
**Dis. Amount** (discount), and **Stock Amount** (value posted to stock).

## Where to Find It

**Analytics/Reports → Inventory Reports → 15. GRN Summary Report**, or
navigate directly to `reports/inventoryReports/grn_summary_report.xhtml`.
Set a date range, optionally narrow by **Institution**, **Site**,
**Department/Store**, **Payment Mode**, or **Purchase Type** (GRN vs. Direct
Purchase), and click **Process**.

> The report button is privilege-gated per department
> (`ReportsGrnSummaryReport`), separately from which department's *data* you
> point the report at with the **Department/Store** filter. If the button is
> missing from your current department's Inventory Reports tab, it may only
> be granted for a different department you also have access to — switch to
> that department to reach the menu entry, then use the report's own
> **Department/Store** filter to select the department whose GRNs you
> actually want to see.

## Amount Column Always Shows a Positive Value

Every row's **Amount** and **Dis. Amount** are shown as a plain magnitude,
regardless of bill type. Internally, HMIS stores these as *signed* accounting
values — a purchase (`Pharmacy GRN`, `Direct Purchase`) is negative (money
out), while a cancellation or return is positive (money back in) — but that
sign is meaningful only for netting totals together, not for reading a single
row. The report strips it for display so every row reads as a plain amount,
and the **Status** column (Approved / Cancelled / Returned) already tells you
which direction the money moved.

**Plain GRN receipts** — Amount shown positive:

![GRN Summary Report table showing positive Amount values for ordinary GRN receipts](images/grn-summary-report-01-positive-amounts.png)

*Ordinary "Pharmacy GRN" rows — Amount is a plain magnitude.*

**A cancelled GRN** — Amount still shown positive, with Status = Cancelled:

![GRN Summary Report row for a cancelled GRN, Amount shown as a positive value](images/grn-summary-report-02-cancelled-row-positive.png)

*Row 44, `MPGRNCAN/33` — "Pharmacy GRN Cancelled", Amount 85,897.50 (not -85,897.50).*

**A GRN return** — Amount also shown positive:

![GRN Summary Report row for a GRN return, Amount shown as a positive value](images/grn-summary-report-03-returned-row-positive.png)

*`MP//26/034607` — "Pharmacy GRN Return", Amount 69,500.00.*

This applies consistently across the on-screen table, the **PDF** export
(including its **Total** footer row, which is the absolute value of the
underlying net — purchases minus cancellations/returns — not a sum of the
displayed per-row magnitudes), the **Excel** (Download) export (which
mirrors whatever the on-screen table shows), and the **Print** view (see
below).

The **Stock Amount** column is unaffected by this change and can still show
a negative value (e.g. for a cancelled GRN, reflecting stock removed) — it
reflects a separate, pre-existing sign convention on stock valuation that is
tracked separately.

## Print View Also Shows Positive Amounts

Clicking **Print** opens a separate printable page
(`grn_summary_view.xhtml`) with its own **PO Sub Total** and **GRN Sub
Total** columns — a different pair of fields from the main table's
**Amount**/**Dis. Amount** columns above. Until issue #23604 was reopened
and fixed a second time, this page still printed the raw signed value, so
an ordinary GRN or Direct Purchase row showed a negative number here even
after the main table and PDF were already fixed. Both sub-total columns,
and the footer **Total** row beneath them, now show a plain magnitude the
same way the rest of the report does:

![GRN Summary Report Print view showing positive PO Sub Total and GRN Sub Total for ordinary GRN and Direct Purchase rows](images/grn-summary-report-04-print-view-positive-amounts.png)

*Print view, Main Pharmacy, 20–27 Sep 2026 — all four rows (a Direct
Purchase Refund, a GRN Return, a Direct Purchase, and an ordinary GRN) show
positive PO Sub Total / GRN Sub Total, including the Total footer row.*
