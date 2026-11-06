# Inward Payments and Reports: September 2026 Update

This page explains the changes to inpatient (inward) payments, receipts and payment reports released on 24 September 2026. It is written for cashiers, inpatient billing staff and finance staff.

**In this update**

1. [Make a Payment needs a started shift](#1-make-a-payment-needs-a-started-shift)
2. [A clear message when you must start your shift](#2-a-clear-message-when-you-must-start-your-shift)
3. [Payments cannot exceed the due amount](#3-payments-cannot-exceed-the-due-amount)
4. [Correct headings on payment and deposit receipts](#4-correct-headings-on-payment-and-deposit-receipts)
5. [Credit Company Debtor Report improvements](#5-credit-company-debtor-report-improvements)
6. [New Credit Company Commitment Report](#6-new-credit-company-commitment-report)
7. [New Combined Inward Payments Report](#7-new-combined-inward-payments-report)
8. [Inpatient Analytics report buttons](#8-inpatient-analytics-report-buttons)
9. [Add Service page: Item column](#9-add-service-page-item-column)

---

## 1. Make a Payment needs a started shift

Money can only be taken during a started shift. **Make a Deposit** and **Post Final Payment** already worked this way, and **Make a Payment** now does too.

**Where:** *Inpatient Dashboard → Billing → Make a Payment*, and the *Collect Payment* step after a final bill is settled.

**What you see:**

- **With a started shift:** the payment page opens as usual.
- **Without a started shift:** you are taken to the **Cashier** page. Start your shift there, then go back to the patient and click **Make a Payment** again.

See [Starting and Ending a Shift](Finance-Starting-and-Ending-a-Shift) for how to start a shift.

---

## 2. A clear message when you must start your shift

When the system sends you to the Cashier page because no shift is started, it now shows this message at the top of the page:

> **Please start your shift before making payments or billing. Use Start Shift on this page.**

This applies everywhere a started shift is required: inpatient payments and deposits, OPD billing, pharmacy sales and other cashier transactions.

---

## 3. Payments cannot exceed the due amount

Once the patient's **final bill is confirmed**, **Make a Payment** only accepts an amount **equal to or less than the amount due**.

**How the due amount is worked out** (at the moment you click Settle):

- The patient's share of the final bill (final bill total minus the amount committed by credit companies),
- **minus** all deposits and payments already made (after cancellations and refunds),
- **minus** any post-final-bill payments.

**What you see:**

- The **Due** amount is shown under the payment amount once the payment details are finalized.
- If you enter more than the due, the payment is not saved and you see:

  > **Paying amount (X) cannot exceed the due amount (Y).**

  Correct the amount and settle again. This applies to every payment method, including multiple payment methods.

**Before the final bill:** there is no limit. Money taken before discharge should be collected with **Make a Deposit**. Any excess is refunded when the final bill is settled.

---

## 4. Correct headings on payment and deposit receipts

Printed receipts now show the correct heading for the type of transaction. Previously, an inpatient payment receipt printed with a deposit heading.

| Transaction | Receipt heading |
|---|---|
| Deposit | Inward Deposit Receipt |
| Deposit cancellation | Inward Deposit Cancellation Receipt |
| Deposit refund | Inward Deposit Refund Receipt |
| Deposit refund cancellation | Inward Deposit Refund Cancellation Receipt |
| Payment | Inward Payment Receipt |
| Payment cancellation | Inward Payment Cancellation Receipt |
| Payment refund | Inward Payment Refund Receipt |
| Payment refund cancellation | Inward Payment Refund Cancellation Receipt |
| Post final bill payment | Post Final Bill Payment Receipt |
| Post final bill payment cancellation | Post Final Bill Payment Cancellation Receipt |
| Post final bill payment refund | Post Final Bill Payment Refund Receipt |

This applies to the 5.5", 5.5" Custom 3 and POS paper receipt formats, both when the bill is settled and when it is reprinted. The dot-matrix receipt already printed the right heading. See [Dot-Matrix Printing for Inward Deposit and Payment Receipts](Dot-Matrix-Printing-for-Inward-Deposit-and-Payment-Receipts).

---

## 5. Credit Company Debtor Report improvements

**Where:** *Inpatient → Inpatient Analytics → Payment Reports → Credit Company Debtor Report*

This report lists what each credit company owes for inpatient admissions.

### Columns

| Column | Meaning |
|---|---|
| **Commitment Bill No** | The credit company's commitment bill created when the final bill was settled (previously labelled *Bill No*) |
| **Final Bill No** | *(new)* The patient's final bill number |
| **Final Bill Value** | *(new)* The total of the patient's final bill. Shown for reference only and not added to the footer total, because one final bill can be shared by several companies. |
| **Company Commitment** | The amount this credit company agreed to cover (previously labelled *Bill Total*). Hover over the heading for an explanation. |

For **(Active)** rows, meaning patients still admitted, the final bill columns are blank and *Company Commitment* shows the running charges so far. A legend under the table explains this.

The running charges for **(Active)** and **(Discharged - Bill Pending)** rows are the same *Net Total* the [Inpatient Invoice Journal](Finance-Inpatient-Invoice-Journal) shows for that admission: every charge type (rooms, services, timed services, professional fees and all medicine issues, including medicines issued against a ward request), less discounts. For a patient still admitted, room charges are calculated up to the moment you generate the report, the same way the interim bill calculates them, so the figure matches the interim bill without opening it first. A baby's or surgery's charges are included in the mother's figure. The *Credit Company Debtor Report (Grouped)* uses the same figure.

![Credit Company Debtor Report with an (Active) row](images/24693-debtor-active-running-charges.png)

*An (Active) row: Company Commitment is the admission's running charges, the same Net Total as the Inpatient Invoice Journal (patient details blurred).*

### New filters

- **Admission Status:**
  - *Discharged and final bill completed* (default)
  - *Admitted but not discharged*
  - *Discharged but final bill not completed*
  - *Any status*

  Admissions that are discharged but whose final bill is not yet done appear as **(Discharged - Bill Pending)** rows.
- **Report Type:**
  - **Aggregate** (default): one row per company commitment.
  - **Individual:** one row per settlement received from the company, showing the commitment bill, the settlement bill, the settlement date and the amount.
- **Date Basis:** a new option, **Final Bill Created Date**, filters by the date the final bill was created.

  **Discharge Date** lists discharged patients only. Patients who are still admitted have no discharge date, so they are not listed and are not counted in the Bill, Paid or Outstanding totals. A message says so when you click **Process**. If you choose *Admitted but not discharged* with Discharge Date, the report is empty: choose **Admission Date** or **Payment/Bill Date** to see admitted patients. The *Credit Company Debtor Report (Grouped)* follows the same rule.

  With the other Date Basis options, (Active) rows are still selected by their admission date, and (Discharged - Bill Pending) rows by their discharge date (or admission date when you choose Admission Date), because they have no final bill yet.

  ![Discharge Date with Admitted but not discharged](images/23793-discharge-basis-admitted-info.png)

  *Discharge Date with "Admitted but not discharged": nothing is listed, and a message explains why.*

### Order

Rows are listed in the order the final bills were created, then by credit company. Rows without a final bill and (Active) rows come last.

### Excel and PDF

The downloads now include:

- the institution name, report title, who printed it and every filter used;
- notes that say which date selected the (Active) and (Discharged - Bill Pending) rows when it differs from the chosen Date Basis, or that admitted patients were left out under Discharge Date;
- amounts as real numbers in Excel, so they can be added up;
- the footer totals;
- a landscape PDF with room for full bill numbers.

The download always matches the rows on screen as of the last **Process**. If you change a filter, click **Process** again before downloading.

---

## 6. New Credit Company Commitment Report

**Where:** *Inpatient → Inpatient Analytics → Payment Reports → Credit Company Commitment Report*. It can also be pinned to your ⭐ **Favorites** tab.

A simple list of what each credit company committed to pay on **finalized** inpatient bills.

| No. | Final Bill No | BHT No | Patient Name | Date of Discharge | Credit Company | Commitment Value |
|---|---|---|---|---|---|---|

- The footer shows the **total commitment value**.
- It has the same filters as the Credit Company Debtor Report, except *Outstanding Only*.
- **Print**, **Excel** and **PDF** are available.

---

## 7. New Combined Inward Payments Report

**Where:** *Inpatient → Inpatient Analytics → Payment Reports → Combined Inward Payments*

One report for all inpatient deposits, payments and post-final-bill payments, together with their refunds. Refunds show as negative amounts, so the totals give the net amount for the period. See [Combined Inward Payments Report](Inward-Combined-Payments-Report) for full details.

---

## 8. Inpatient Analytics report buttons

On the Inpatient Analytics pages, every report button in the left-hand menu now opens its report from **any** report page. Previously, some buttons did nothing when clicked from a report in a different section (for example, opening *BHT Deposit Detail* while viewing the *Credit Company Debtor Report*), or needed a second click.

---

## 9. Add Service page: Item column

On *Inpatient Dashboard → Services → Add Services & Investigations*, the **Item** column of the *Added Items* table keeps its width when the browser is zoomed out, so item names stay visible.

---

**Related pages:** [Starting and Ending a Shift](Finance-Starting-and-Ending-a-Shift) · [BHT Deposit Detail Report](Inward-BHT-Deposit-Detail-Report) · [BHT Deposit Detail with Credit Companies Report](Inward-BHT-Deposit-Detail-with-Credit-Companies-Report) · [Combined Inward Payments Report](Inward-Combined-Payments-Report) · [Dot-Matrix Printing for Inward Deposit and Payment Receipts](Dot-Matrix-Printing-for-Inward-Deposit-and-Payment-Receipts)
