# BHT Deposit and Credit Settlement Summary Report

The **BHT Deposit and Credit Settlement Summary** report is a line-level payment log: one row per individual deposit payment, final (post-final-bill "Make Payment") payment, or credit-company settlement transaction recorded against an inpatient admission (BHT), within the selected filters.

Use this report to see exactly which transactions make up the totals shown on the [BHT Deposit and Credit Settlement Detail report](Inward-BHT-Deposit-and-Credit-Settlement-Detail-Report) — e.g. to find the individual bill, date/time, and reference number behind a particular deposit or settlement amount.

> **Note (issue [#23258](https://github.com/hmislk/hmis/issues/23258)):** the report content shown under the "Summary" and "Detail" titles was previously swapped relative to what users expect — this page now documents the actual (corrected) content of the Summary report, a plain transaction-by-transaction log. The full per-BHT financial breakdown (deposits/final-payment/credit totals, final bill, balance) lives on the [Detail report](Inward-BHT-Deposit-and-Credit-Settlement-Detail-Report).
>
> **Note (issue [#23263](https://github.com/hmislk/hmis/issues/23263)):** final (post-final-bill "Make Payment") transactions were not queried by this report at all, so a BHT whose only recorded payment was a final settlement — no deposit, no credit-company settlement — never appeared. A new **Type** column (Deposit / Final Payment / CC Settlement) was also added so the three transaction kinds can be told apart at a glance, and the footer now totals each kind separately instead of one combined per-method total.

## Where to Find It

**Inward → Reports → Payment Reports → BHT Deposit and Credit Settlement Summary**

## Filters

| Filter | Description |
|---|---|
| From / To | Date range for the report |
| Date Basis | Filter by **Admission Date** or **Discharge Date** |
| Admission Status | e.g. Discharged and final bill completed, currently admitted, etc. |
| Admission Type | Restrict to a specific admission type, or leave as **All** |
| Payment Method | Restrict to a specific payment method, or leave as **All Methods** |
| Institution | Restrict to a specific institution, or leave as **All Institutions** |
| Site | Restrict to a specific site, or leave as **All Sites** |
| Department | Restrict to a specific department, or leave as **All Departments** (list narrows based on the Institution/Site chosen) |

Click **Generate** to run the report.

## Report Columns

The report shows one row per **individual payment transaction** — a single deposit payment, a single final (post-final-bill) payment, or a single credit-company settlement item — not one row per BHT. A BHT with several payments over its stay appears as several rows.

- BHT No
- Patient Name
- Admission Type
- Admitted / Discharged — the admission's dates, repeated on every row for that BHT
- **Type** — `Deposit`, `Final Payment`, or `CC Settlement`
- Bill No — the specific bill this payment/settlement belongs to
- Date / Time — when the transaction was recorded
- Payment Method — Cash, Card, etc., or **CC Settlement** for a credit-company settlement row
- Amount — final-payment rows keep their real sign, so a cancelled/refunded final payment shows as its own negative-amount row alongside the original, rather than being netted away
- Reference No — e.g. a card/cheque reference, where applicable
- Credit Company — populated only on CC Settlement rows

The table footer totals the Amount column separately for **Deposits** (per payment method), **Final Payments** (per payment method, plus a **Total Final**), and **CC Settlement**, plus an overall **Grand Total** across all rows.

## Exporting

Results can be exported using the buttons above the results table:
- **Print**
- **Excel**
- **PDF**

## Related Reports

- **[BHT Deposit and Credit Settlement Detail](Inward-BHT-Deposit-and-Credit-Settlement-Detail-Report)** — one row per BHT, with the full deposit/final-payment/credit breakdown and outstanding balance that these individual transactions roll up into.
