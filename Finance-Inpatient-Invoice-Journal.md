# Inpatient Invoice Journal

## Introduction

The **inpatient invoice journal** is an accounting-focused report that lists all inward billing transactions in a structured format suitable for journal entry posting to an external accounting system (such as QuickBooks). Each row shows the bill reference, patient, charge category, amount, and corresponding accounting codes, enabling systematic transfer of inpatient revenue data to the general ledger.

## Navigation

Inpatient menu (bed icon) → **Inpatient Analytics** → **BHT Summary Reports** tab → **Inpatient Invoice Journal**

## Generating the Invoice Journal

1. Open the report from the menu above.
2. Set the **From** and **To** dates, and choose whether they apply to the **Discharge Date** or the **Admission Date**. When Admission Status is *Admitted but not discharged*, the dates always apply to the admission date.
3. Select **filters** as needed:
   - **Admission Status**: Admitted but not discharged, Discharged but final bill not completed, Discharged and final bill completed (the default), or Any status
   - **Admission Type**, for example BHT or OPD Card
   - **Payment Method**
   - **Institution**, **Site** and **Department**
4. Click **Generate**.
5. Use **Print**, **Excel** or **PDF** to export the results.

## Report Columns

One row per admission. The current fixed columns are:

| Column | Description |
|---|---|
| BHT No | Bed Head Ticket / admission reference |
| Patient Name | Admitted patient |
| Admitted / Discharged | Admission and discharge dates |
| Final Bill No | The admission's confirmed final bill number |
| Admission Type | BHT, OPD Card, or another configured admission type |
| *(one column per InwardChargeType)* | See "Charge-type column order is configurable" below |
| Discount | Item-level discounts on the admission's services, issues and fees |
| Charge Type Discount | Discounts typed into the **Type Discount** column of the Final Bill page. Appears only when at least one admission in the results has one |
| Bill Level Discount | The **Bill Level Discount** given on the Final Bill page. For an older final bill, this is the amount typed in the former **Discount Amount** box that was not already counted under Discount. Appears only when at least one admission in the results has one |
| Final Bill Adjustment | The amount added or removed by editing **Adjusted Total** on the Final Bill page, when the final bill total follows the adjusted values. Appears only when at least one admission in the results has one |
| Service Charge / Gross Total | Service charge (margin) and the sum of the charge-type columns |
| Net Total | Gross − Discount − Charge Type Discount − Bill Level Discount + Service Charge + Final Bill Adjustment (always shown). For a finalized admission this equals the final bill's net total |
| Total Final Payment | Sum of final-bill payments for the admission |
| Total Deposit | Sum of "Make a Deposit" amounts |
| Credit Settlement | Amount settled by a credit company |
| Credit Company Due | Outstanding balance still owed by the credit company |
| Credit Company | Name of the credit company billed, if any |

Column totals are shown in the table footer.

The discount, service charge and gross total columns are controlled by the option **Inpatient Invoice Journal - Show Gross Total, Discount and Service Charge Columns** (on by default), under **Administration → Manage Institutions → Preferences → Application Options**. Leave it on: with it off, the charge-type columns no longer add up to Net Total. The option **Inpatient Reports - Show Gross Value, Discount and Service Charge** controls only the inpatient pharmacy summary reports and does not affect this journal.

### Configure Columns

*(Issue [#23515](https://github.com/hmislk/hmis/issues/23515))* A collapsible **Configure Columns** panel sits above the results table, with one checkbox per fixed column listed above (the per-charge-type columns and the Discount/Service Charge/Gross Total columns are not included — those are controlled separately, by the data itself and by the config option respectively). Unchecking a column hides it immediately; the choice is saved automatically per user and remembered the next time you open this report.

![Inpatient Invoice Journal with every configurable column checked](images/23515-invoice-journal-all-columns.png)

*Every column visible — the default state.*

![Inpatient Invoice Journal with Patient Name unchecked](images/23515-invoice-journal-patient-name-hidden.png)

*Same report with "Patient Name" unchecked via Configure Columns — the column disappears and the remaining columns shift left.*

Whichever columns you uncheck are omitted consistently from the on-screen table, **Print**, **Excel**, and **PDF** — all four surfaces always agree.

### Charge-type column order is configurable

One column renders per `InwardChargeType` that has at least one non-zero
value in the current result set (an all-zero column is hidden). Their
left-to-right order is controlled by the **Report Order** number set per
charge type on the [Inpatient Charge Type Labels](Admin-Inpatient-Charge-Type-Labels)
page — not by the enum's internal declaration order. This lets an admin
group related charges (e.g. all room-related charges) next to each other
without needing a code change:

![Inpatient Invoice Journal report with Room Charges reordered to appear immediately after Admission Fee — ahead of Professional Charge, which sits later in the underlying enum but has a higher (later-sorting) Report Order value](images/23340-invoice-journal-reordered.png)

*Room Charges (Report Order 139) now appears before Professional Charge (default Report Order 300), reversing their previous enum-declaration order — patient names redacted.*

### Assisting Charge has its own column only if your hospital separates it

By default a doctor's fee is filed as a **Professional Charge** when the staff member is a
consultant, and as an **Assisting Charge** otherwise (nurses, junior doctors, assistants), so the
journal shows both columns.

Hospitals that bill both as a single doctor's fee enable the setting *"Professional Fee and
Assisting Fees are shown as one charge type on the final bill."*. Every inpatient doctor's fee is
then a professional charge, and the Assisting Charge column is not shown at all — its values are
included in Professional Charge instead:

![Inpatient Invoice Journal for a hospital that merges the two: Professional Charge sits directly between Operation Theatre Charges and Room Charges, with no Assisting Charge column](images/23543-invoice-journal-merged-professional.png)

*With the setting enabled, Professional Charge carries the consultant and assisting fees together — the second row's 13,000.00 is a 7,000.00 consultant fee plus a 6,000.00 assisting fee. Patient names redacted.*

The same setting governs the rest of the system consistently: the final bill shows one doctors'
section rather than two, the interim bill drops its separate Assisting Charges tab, Assisting Charge
disappears from the charge-type pickers on the charge-type reports, and the
[Professional & Other Fee Summary](Finance-Professional-Other-Fee-Summary-Report) counts assisting
fees in its Professional Fee Total.

This ordering is independent of the Final Bill's own charge-type order,
which is unaffected by this setting (issue [#23340](https://github.com/hmislk/hmis/issues/23340)).

### Deposit, Final Payment, and Credit Company Due columns

After the charge-type columns and Net Total, the report shows five
reconciliation columns:

| Column | Meaning |
|---|---|
| Total Final Payment | Total paid via the **Make a Payment** button (`BillTypeAtomic.INWARD_PAYMENT`), net of any cancellation or refund |
| Total Deposit | Total paid via the **Make a Deposit** button (`BillTypeAtomic.INWARD_DEPOSIT`), net of any cancellation or refund |
| Credit Settlement | Amount already settled/received from the credit company for this admission |
| Credit Company Due | Amount still **outstanding** — owed by the credit company but not yet settled |
| Credit Company | Name of the credit company/companies funding this admission, if any |

**"Total Final Payment" was previously mislabeled "Total Deposits".** Before
issue [#23518](https://github.com/hmislk/hmis/issues/23518), this column was
named "Total Deposits" but actually queried `INWARD_PAYMENT` bills — a
naming bug left over from when "Make a Payment" and "Make a Deposit" were a
single combined feature (see [Inward Payment vs Deposit](https://github.com/hmislk/hmis/blob/development/developer_docs/billing/inward-payment-vs-deposit.md)
for the historical split). It has been renamed to correctly describe what it
has always shown; the genuine deposit total ("Total Deposit") and the
outstanding "Credit Company Due" figure are new. "Credit Company Due" is
computed dynamically per credit-company commitment bill
(`netTotal − CreditBean.getSettledAmountByCompany(...)`), the same
authoritative pattern used by the Inward Credit Company Debtor Report
(`credit/inward_credit_company_debtor_report.xhtml`) — see
[Inward CC Settlement Tracking](https://github.com/hmislk/hmis/blob/development/developer_docs/billing/inward-cc-settlement-tracking.md)
— so it stays correct even after a settlement is cancelled.

![Inpatient Invoice Journal report showing the Net Total, Total Final Payment, Total Deposit, Credit Settlement, Credit Company Due, and Credit Company columns for two admissions](images/23518-invoice-journal-deposit-payment-due-columns.png)

*Right-hand columns of the report: one admission with a genuine deposit (Total Deposit 223,587.97, no credit company), and one insurance-funded admission with an unsettled Credit Company Due of 56,350.10 — patient names and BHT numbers redacted.*

> **Note (issue [#23539](https://github.com/hmislk/hmis/issues/23539)):**
> refunding or cancelling a deposit/payment previously left "Total Deposit"
> / "Total Final Payment" unchanged at their full, un-deducted value — a
> refund creates a separate `_REFUND` bill (own billTypeAtomic, negative
> amount) rather than altering the original, so the query only matching
> the single original billTypeAtomic never saw it. Both totals now match
> the full 4-type family already used elsewhere in the codebase for the
> same scenario (`INWARD_DEPOSIT`/`INWARD_PAYMENT` +
> `_CANCELLATION` + `_REFUND` + `_REFUND_CANCELLATION`), summed with each
> row's natural sign, so a refund or cancellation is correctly deducted.
>
> ![Inpatient Invoice Journal report showing Total Deposit correctly reduced after a partial refund](images/23539-invoice-journal-refund-deducted.png)
>
> *A Rs 5,000 deposit with a Rs 1,000 refund now shows Total Deposit = 4,000.00 (test patient; other rows' patient names redacted).*

All five columns get footer grand-totals and are included automatically in
Excel/PDF export and Print, the same as every other column on this report.

### Cancelled bills count as zero, matching the interim bill

A cancelled service, investigation, professional fee, medicine issue or store issue adds nothing to the journal. Its column shows 0.00 for that admission, not a negative amount. The Net Total for each admission therefore matches the **Total Charges** on that patient's [Interim Bill](Finance-Inpatient-Interim-Bills).

Example: an admitted patient has Room Charges 11,600, Nebulisation 1,000, an Echo of 3,000 and a Consultant Fee of 1,000. The Echo and the Consultant Fee are then cancelled. The journal shows Consultant Fee 0.00 and Net Total 12,600.00. There is no Echo column, because no admission in the results has an Echo charge left.

![Inpatient Invoice Journal for admitted patients: the highlighted admission shows Consultant Fee 0.00, Room Charges 11,600.00, Nebulisation 1,000.00 and Net Total 12,600.00 after its Echo and Consultant Fee bills were cancelled](images/24548-after-journal.png)

*The highlighted admission had its Echo and Consultant Fee bills cancelled. Both count as zero, and the Net Total is 12,600.00. Test data; patient names and BHT numbers redacted.*

![Interim Bill summary for the same admission showing Gross Total 12,600.00 and Total Charges 12,600.00](images/24548-after-interim.png)

*The Interim Bill for the same admission shows the same Total Charges: 12,600.00.*

Before issue [#24548](https://github.com/hmislk/hmis/issues/24548), the journal left out the original bill but still counted its cancellation, so each cancelled charge was subtracted from the total. In this example the journal used to show Consultant Fee −1,000.00, Echo −3,000.00 and a lower Net Total than the interim bill. The [Professional & Other Fee Summary](Finance-Professional-Other-Fee-Summary-Report) had the same problem and is fixed in the same way.

**Timed services that are still running**, such as oxygen that hasn't been stopped yet, are charged up to the moment you generate the report, the same way the Interim Bill charges them. Generating the report again later shows a higher amount until the service is stopped.

**Room charges for admitted patients** grow each day the patient stays. For a patient who is still admitted, the journal calculates the room charges up to the moment you generate the report, the same way the Interim Bill does, including the room discount and any charges linked to the room (for example a theatre's fixed charge). You do not need to open the Interim Bill first. Generating the report does not change any saved figures.

**Charges of a baby or a surgery are part of the mother's row.** A baby admission and a surgery's procedure record belong to the mother's admission, and the Interim Bill and Final Bill add their charges to hers. The journal does the same: it shows one row for the mother, including the baby's and the procedure's charges, and no separate row for the baby.

For an admitted patient the journal's Net Total equals the **Total Charges** on the Interim Bill, less any discount, and for a finalized admission it equals the final bill's net total. One case can differ: charges added to a baby admission after the mother's final bill was settled, which appear in the mother's row but were never on her final bill.

**Package admissions** are shown at the package price, exactly as on the Interim Bill. Each charge type the package covers shows the package's amount for it, whatever the actual usage, and a **Package Excess Charges** column carries any usage above the package's total price. Charge types the package does not cover show their actual charges.

![Inpatient Invoice Journal row for a package admission: Nursing Care 1,000.00 and Room Charges 60,000.00 from the package, Net Total 63,250.00](images/24744-journal-package-admission.png)

*A package admission whose package covers Room Charges (60,000) and Nursing Care (1,000). The covered columns show the package amounts. Patient name and BHT number redacted.*

![Interim Bill summary for the same package admission showing Total Charges 63,250.00](images/24744-interim-package-admission.png)

*The Interim Bill for the same admission: Total Charges 63,250.00.*

![Inpatient Invoice Journal row for an admitted patient: Laboratory 14,330.00, Medicine 1,983.50, Operation Theatre Charges 13,000.00, Room Charges 222,600.00 and Net Total 253,989.90](images/24717-journal-admitted-row.png)

*An admitted patient's row in the journal. Net Total 253,989.90. Patient name and BHT number redacted.*

![Interim Bill summary for the same patient showing Total Charges 253,989.90](images/24717-interim-summary.png)

*The Interim Bill for the same patient shows the same Total Charges: 253,989.90.*

## Use Cases

### Internal Accounting Reconciliation

The invoice journal allows the accounts department to verify that all inpatient charges have been captured and to reconcile the billing system totals against the general ledger.

### QuickBooks IIF Export

When configured for QuickBooks integration, the invoice journal can generate an IIF-format file that is imported directly into QuickBooks as journal entries. See [QuickBooks Integration Overview](Finance-QB-Integration-Overview.md).

### Insurance / Credit Company Verification

Filter by payment method = Credit to view all insurance-billed charges for a period, then match against insurer claim reports.

## Filtering Tips

- Use a narrow date range (single day) for daily journal posting.
- Filter by ward to produce department-level revenue summaries.
- Export to Excel before importing to QuickBooks or other accounting tools.
- The results table can be wider than your screen — scroll horizontally within the table to reach every column instead of relying on the browser to shrink them; BHT No, Patient Name, and Credit Company stay on one line so they're always readable.

## Related Report

Need just the Professional Fee vs. Other Fee split for each admission, without the full charge-type breakdown? See the [Professional & Other Fee Summary Report](Finance-Professional-Other-Fee-Summary-Report), a focused three-column view built from the same underlying data.

## Technical Reference

| Item | Detail |
|---|---|
| Page | `inward/inward_report_invoice_journal.xhtml` |
| Controller | `InwardInvoiceJournalController` |
| Export format | Excel (Apache POI) |
| QB integration | See [Finance-QB-Integration-Overview](Finance-QB-Integration-Overview.md) |
