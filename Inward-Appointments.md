# Inward Appointments

**Path:** Inward > Appointments > Inward Appointments

---

## Overview

The Inward Appointments page allows staff to schedule a patient for an inward (ward) stay and collect an advance or appointment fee at the same time. The payment is recorded as an **Inward Appointment Bill** and flows through to cashier and financial reports alongside regular inward deposits.

![screencapture-qa-carecode-org-coop-test-faces-inward-inward-appointment-xhtml-2025-03-18-00_16_31](https://github.com/user-attachments/assets/c8c20655-f3bc-4858-9936-2c3c39826a64)

---

## Step-by-Step Guide

### 1. Enter Patient Details

Search for an existing patient by name, registration number, or NIC, or register a new patient. The patient's name and registration number will auto-populate once selected.

### 2. Enter Reservation Details

Select the **room/ward** and the **admission date range** (expected admission date and expected discharge date) for the reservation.

### 3. Enter Payment / Fee Details

This section collects the appointment fee or advance payment.

| Field | Description |
|---|---|
| **Payment Method** | Cash, Card, Cheque, or other configured methods |
| **Amount** | The fee amount to be collected from the patient |

> **Important:** The amount entered here is recorded as a separate **Inward Appointment Bill**. It is distinct from any deposit or service bills raised after the patient is admitted. Do not leave the amount as zero if a fee is being collected — an appointment bill with zero value will be created but will not appear in financial totals.

### 4. Referring Details

Enter the name of the referring doctor or institution if applicable. This is optional.

### 5. Confirm the Appointment

Click **Make Appointment** to save the reservation and record the payment.

A confirmation receipt will be generated that you can print for the patient.

![screencapture-qa-carecode-org-coop-test-faces-inward-inward-appointment-xhtml-2025-03-18-00_17_27](https://github.com/user-attachments/assets/ec49139a-4fbe-42bb-8a0c-56f2a5462879)

---

## How Appointment Fees Appear in Financial Reports

Appointment fees are classified as **Bill Type: Inward Appointment Bill** (`BillTypeAtomic: INWARD_APPOINTMENT_BILL`). They are treated the same as inward deposits in all financial reports:

| Report | Where appointment fees appear |
|---|---|
| **Cashier Summary** (`cashier/cashier_summary.xhtml`) | Listed under the cashier row; visible when filtered by date and cashier |
| **Cashier Summary — Reports menu** (`reports/cashier_reports/cashier_summary.xhtml`) | Grouped under the **Inward Payments** section |
| **Daily Return** (`reports/financialReports/daily_return.xhtml`) | Grouped under the **Inward Payments** section |
| **All Cashier Summary** (`reports/cashier_reports/all_cashier_summary.xhtml`) | Included automatically (this report uses a dynamic cash-in/cash-out query) |

If an appointment is cancelled, the reversal bill (`INWARD_APPOINTMENT_CANCEL_BILL`) appears under **Inward Payment Cancellations** in the same reports.

---

## Frequently Asked Questions

**Can I collect a fee later after the appointment is already saved?**
No — the appointment page records the fee at the time of booking. If no fee was collected at booking time, use the **Inward Bill Payment** page after the patient is admitted to record any subsequent payments.

**What if the patient does not show up?**
Cancel the appointment bill from the inward bill cancellation screen. The cancellation will appear in the Inward Payment Cancellations section of all cashier and financial reports.

**Will the appointment fee be offset against the patient's final bill?**
Whether the advance is applied to the final bill depends on your institution's settlement workflow. Consult your finance department for the applicable policy.

---

[Back](https://github.com/hmislk/hmis/wiki/Inward)
