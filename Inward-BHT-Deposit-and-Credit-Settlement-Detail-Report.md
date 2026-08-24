# BHT Deposit and Credit Settlement Detail Report

The **BHT Deposit and Credit Settlement Detail** report gives billing and finance staff a single-row view, per admission (BHT), of the complete money picture for an inpatient stay: deposits paid in, payments made after the final bill, amounts billed and settled to credit companies (insurers), and the patient's remaining outstanding balance.

It replaces the need to check deposits, post-final payments, and credit settlements separately for a single BHT.

> **Note (issue [#23258](https://github.com/hmislk/hmis/issues/23258)):** this is the per-BHT financial breakdown formerly documented under the "Summary" report title. The report content did not change — only which page title it's shown under, to match what users expect from a "Detail" report versus the plain payment log now shown on the [Summary report](Inward-BHT-Deposit-and-Credit-Settlement-Summary-Report).
>
> **Note (issue [#23262](https://github.com/hmislk/hmis/issues/23262)):** the payment breakdown columns were renamed from "Post-Final Cash/Card/Other" to "Final Cash/Card/Credit/Other", with a new **Final Credit** column separating credit-settled final payments out of what used to be lumped into "Other".

## Where to Find It

**Inward → Reports → Payment Reports → BHT Deposit and Credit Settlement Detail**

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

The report shows one row per BHT (admission).

**Deposits** — money the patient paid in during the admission, before the final bill:
- Deposit Cash
- Deposit Card
- Deposit Other
- **Total Deposits**

**Final Payments** — money the patient paid after the final bill was raised (e.g. settling a due balance via **Make Payment**), broken down by how it was paid:
- Final Cash
- Final Card
- Final Credit
- Final Other
- **Total Final**

**Credit (Insurance)** — amounts billed to and settled by a credit company:
- Total Credit Billed — the amount invoiced to the credit company
- Credit Settled — the amount the credit company has actually paid so far
- Credit Balance — Total Credit Billed minus Credit Settled (what the insurer still owes)
- Credit Company — name(s) of the credit company/companies billed for this admission

**Bill and Balance**:
- Final Bill No
- Total Bill Value — the final bill amount for the admission
- **Total Balance** — what the *patient* still owes:

  `Total Balance = Final Bill Value − (Total Deposits + Total Final + Total Credit Billed)`

  Once an amount is billed to a credit company it is treated as no longer the patient's responsibility, even if the insurer hasn't paid it yet — that outstanding amount shows up in **Credit Balance**, not in **Total Balance**.

Column totals are shown in the table footer, and grand totals for deposits and credit settlements are shown below the table.

## Example

![Report results](images/22656-02-report-results.png)

In the example above:
- **BHT/55349** has no deposits or post-final payments, but Rs 12,000 was billed to credit companies (AIA Insurance Lanka PLC / Aitken Spence) and not yet settled. Total Balance is Rs 13,317.85 — the portion of the Rs 25,317.85 final bill not covered by deposits or credit billing.
- **BHT/55351** has Rs 5,000 in post-final payments and Rs 25,100 billed to AIA Insurance Lanka PLC. Since deposits + post-final payments + credit billed (Rs 30,100) exceeds the Rs 25,100 final bill, Total Balance shows as **-5,000.00** — an overpayment/credit in the patient's favor.

The Rs 5,000 post-final payment for BHT/55351 above was recorded via a **Post Final Bill Payment**, which prints a receipt showing the final bill total, amount paid previously, amount paid this time, and remaining balance:

![Post Final Bill Payment Receipt](images/22656-01-post-final-payment-receipt.png)

## Exporting

Results can be exported using the buttons above the results table:
- **Print**
- **Excel**
- **PDF**

## Related Reports

- **[BHT Deposit and Credit Settlement Summary](Inward-BHT-Deposit-and-Credit-Settlement-Summary-Report)** — the line-level payment log behind this report (one row per individual deposit, post-final payment, or credit settlement transaction).

> **Note:** The older **BHT Deposit Summary** report has been retired, as this report now covers its use case along with post-final payments and credit billing/settlement.
