# Inward Appointments

**Path:** Inpatient > Appointment > Add Appointment

**Video:** [Book an inpatient appointment without taking a payment](https://youtu.be/wb3OaRl2wHY) (about 3 min). More videos are in the [Video Library](Video-Library).

For a step-by-step guide to booking a surgery and admitting from it, see [Surgery and Procedure Appointments](Inpatient-Surgery-Appointments).

Use this page to book an inpatient appointment in advance: a room admission, a procedure (surgery or treatment), a consultant, a department, or a combination (**Appointment Type**). You can collect an appointment fee or advance payment at the time of booking.

![screencapture-qa-carecode-org-coop-test-faces-inward-inward-appointment-xhtml-2025-03-18-00_16_31](https://github.com/user-attachments/assets/c8c20655-f3bc-4858-9936-2c3c39826a64)

## Steps

1. Enter patient details
2. Select room/ward and admission date range
3. Enter payment method and fee amount (optional when booking without payment is switched on, see below)
4. Enter the referring doctor and the appointment date
5. Click **Make Appointment**
6. Print reservation receipt

![screencapture-qa-carecode-org-coop-test-faces-inward-inward-appointment-xhtml-2025-03-18-00_17_27](https://github.com/user-attachments/assets/ec49139a-4fbe-42bb-8a0c-56f2a5462879)

## Booking without payment

By default a payment is compulsory. To allow appointments without a payment, an administrator switches on the application option **Inward Appointment - Allow Saving Without Payment** (Administration > Manage Institutions > Preferences > Application Options, then **Edit Option**, turn on the switch, **Save**).

When it is on, the Payment Details panel says "Payment is optional. Leave 'Select' to book without taking a payment." Leave **Payment Method** on **Select** and click **Make Appointment**. The appointment is saved with a total of 0.00 and no payment. This works for every Appointment Type, including Room Admission. If you choose a payment method, the payment is taken as before.

A separate option, **Inward Appointment - Allow Appointment Without Referring Doctor**, makes the referring doctor optional.

An unpaid appointment shows **Not paid** in the Payment column of [Manage Appointments](Inward-Manage-Appointments).

---

## Appointment Fee in Reports

Appointment fees are grouped with inward deposits in all cashier and financial reports.

| Report | Section |
|---|---|
| Cashier Summary | Inward Payments |
| Cashier Summary (Reports menu) | Inward Payments |
| Daily Return | Inward Payments |
| All Cashier Summary | Inward Payments |

Cancellations appear under **Inward Payment Cancellations** in the same reports.

---

[Back](https://github.com/hmislk/hmis/wiki/Inward)
