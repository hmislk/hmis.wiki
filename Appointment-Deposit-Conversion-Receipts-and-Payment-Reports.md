# Appointment Deposit Conversion — Receipts and Payment Reports

## Overview

When a patient who paid a deposit at appointment time is later admitted, the **Convert Appointment Deposit to Inward Deposit** action ([Appointment Deposit Conversion](Inward-Appointments)) cancels the original appointment payment and creates a matching Inward Deposit for the admission. This page documents what happens on screen once that conversion succeeds, plus two new reports for reviewing and reprinting these payments afterwards.

This feature exists because the cancellation receipt and the new deposit receipt serve **different people**: the deposit receipt is what a patient submits to their insurance company, while the cancellation receipt is for the cashier's own records. They need to be printable independently — printing one should not force printing the other.

## Converting an Appointment Deposit

From **Inpatient Dashboard → Payment Actions** (or the equivalent action on the Nursing Dashboard's **Payments** panel, see below), select **Convert Appointment Deposit**. The page shows the pending appointment deposit bill (bill number, date, payment method, amount) and a **Convert to Inward Deposit** button.

Before conversion, no receipts are shown. After a successful conversion, the page reveals two receipt panels side by side:

- **Appointment Deposit Cancellation Receipt** — the cancellation of the original appointment payment
- **New Inpatient Deposit Receipt** — the new Inward Deposit for the admission, same amount

![Appointment bill receipt showing correctly resolved patient details](images/22783-01-appointment-bill-receipt-name-fixed.png)

Each receipt panel has its **own** Settings and Print button:

- **Settings** opens the paper-format dialog (A4 / POS / Five Five — the same printer configuration used elsewhere in Inward payments)
- **Print** prints only that panel's receipt

This means a cashier can print just the cancellation receipt for their own records, and separately print (or hand to the patient to print) only the deposit receipt for submission to an insurance company — printing one never forces the other to print.

The page header follows the standard three-zone layout: patient name and BHT on the left, **Inpatient Dashboard** and **Nursing WorkBench** navigation buttons in the center.

> **Note:** If your department's active printer configuration uses **Five Five Custom 3 Paper**, receipts on this page (and on the appointment bill view/reprint page below) will not render — only A4, POS, and standard Five Five are currently supported. Switch the department's Settings to one of those three formats to see the receipts.

## Reviewing and Reprinting Later

Once a conversion has happened, the original appointment bill, its cancellation, and the new deposit no longer need to stay on the conversion page to be reprinted — two reports cover this afterwards.

### Per-Admission: Payments & Cancellations

On the **Inpatient Dashboard**, scroll to the **Reports** panel — it's the last column, below **Pharmaceuticals & Consumables** — and click **Payments & Cancellations** (second row, next to **All Inward Service Bills**). This lists every deposit and appointment-bill payment (and its cancellation, if any) tied to that specific admission, with the running net total in the footer.

> **Don't confuse it with the Billing panel's "Payments" button.** The Billing panel (left column, under Admission) has its own pre-existing **Payments** button — that's a different, older page. The report described here is specifically **Payments & Cancellations** in the **Reports** panel on the right.

![Where to find Payments & Cancellations on the Inpatient Dashboard](images/22783-05-inpatient-dashboard-reports-location.png)

![Per-admission Payments & Cancellations report](images/22783-03-inpatient-payments-report.png)

Cancelled and returned rows are highlighted in red under **Status**; the **Type** column distinguishes a plain **Payment** from a **Cancellation**. Click **View** on any row to open that bill's receipt for reprinting.

### Department-Wide: Filterable Payments Report

From the **Nursing Dashboard**, a new **Payments** panel (alongside the existing Pharmaceuticals & Consumables panel) offers:

- **Department Payments Report** — all payments and cancellations across every admission in the department, filterable by From/To Date, BHT No, and Patient Name
- **This Admission's Payments** — a shortcut to the per-admission report above, when an admission is currently selected

![Nursing Dashboard Payments panel](images/22783-04-nursing-dashboard-payments-panel.png)

The department-wide report is useful for finding a specific payment when you don't already know which admission it belongs to — for example, when reconciling a batch of receipts at the end of a shift.

When you open the report, **From Date** defaults to the start of today (00:00:00) and **To Date** to the end of today (23:59:59), so payments made later today are included. Dates you change are kept for the rest of your session.

![Department Payments & Cancellations report opened from the Nursing WorkBench, with From Date at 00:00:00 and To Date at 23:59:59 today](images/24640-fixed-todate-end-of-day.png)

*On opening, the date range covers the whole of today: From Date 00:00:00, To Date 23:59:59.*

Both reports' **View** buttons route to the correct receipt page regardless of bill type (deposit, deposit cancellation, appointment bill, or appointment cancellation) — you don't need to know which type a bill is before clicking View.

## Refunding an Appointment Deposit

If an appointment is never converted or admitted and the patient wants their
deposit back in cash instead, use **Refund** on the [Manage Appointment](Inward-Manage-Appointments) screen rather than
converting it. This routes through the same appointment bill view/reprint page
described above, adding a third receipt variant — **Appointment Deposit Refund
Receipt** — alongside the existing Bill and Cancellation Receipt views, correctly
labelled and distinct from a cancellation (it carries its own Payment record and
a negative amount, rather than reversing the bill outright). See
[Inward Manage Appointments — Refund](Inward-Manage-Appointments#refund) for the full flow.

## Access Control

The Nursing Dashboard's **Payments** panel is gated by the **Nursing Workbench - Payments Panel** privilege, assignable through **Administration → Manage Users → User Roles → Manage Privileges** under the **Nursing Work Bench → Nursing Workbench Panels** section, alongside the other Nursing Workbench panel privileges (Edit, Clinical Data, Room Management, Service, Operation Theatre, Pharmaceuticals, Reports).

## Related Features

- [Inward Appointments](Inward-Appointments)
- [Inward BHT Deposit and Credit Settlement Detail Report](Inward-BHT-Deposit-and-Credit-Settlement-Detail-Report) — per-BHT deposit/credit breakdown (issue [#23258](https://github.com/hmislk/hmis/issues/23258) moved this content from "Summary" to "Detail")
- [Inward BHT Deposit and Credit Settlement Summary Report](Inward-BHT-Deposit-and-Credit-Settlement-Summary-Report) — line-level transaction log

## Related Pull Request

Implemented in [hmislk/hmis#22789](https://github.com/hmislk/hmis/pull/22789), resolving [hmislk/hmis#22783](https://github.com/hmislk/hmis/issues/22783).
