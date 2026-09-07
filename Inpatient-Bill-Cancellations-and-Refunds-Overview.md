# Inpatient — Bill Cancellations and Refunds (Overview)

The inpatient module provides dedicated cancellation and refund pages for each bill type. All cancellations require privilege and record a reason; cancelled bills are retained in the database for audit purposes.

---

## Cancellation Pages

| Bill Type | Page | Notes |
|---|---|---|
| Final bill | `/inward/inward_cancel_bill_final.xhtml` | Cancels the final bill; returns BHT to pre-settlement state |
| Payment bill | `/inward/inward_cancel_bill_payment.xhtml` | Cancels a collected payment |
| Professional fee bill | `/inward/inward_cancel_bill_professional.xhtml` | Cancels a professional fee bill |
| Provisional bill | `/inward/inward_cancel_bill_provisional.xhtml` | Cancels a provisional bill |
| Refund bill | `/inward/inward_cancel_bill_refund.xhtml` | Cancels an already-issued refund |
| Service bill | `/inward/inward_cancel_bill_service.xhtml` | Cancels a services & investigations bill |
| BHT bill (general) | `/inward/bht_bill_cancel.xhtml` | General BHT bill cancellation |
| Deposit payment | `/inward/inward_deposit_cancel_bill_payment.xhtml` | Cancels a deposit collection |

---

## Refund Pages

| Refund Type | Page | Notes |
|---|---|---|
| General inpatient refund | `/inward/inward_bill_refund.xhtml` | Refund against a settled bill |
| Service bill refund | `/inward/inward_bill_service_refund.xhtml` | Refund for a specific service bill item — `InwardServiceController` |

---

## Pharmacy Cancellations

Pharmacy-related inpatient cancellations (issue cancellations, reprint) are handled by the pharmacy module. See:

- [Inward Issue Cancellation](Inward-Issue-Cancellation)
- [Inward Issue Reprint](Inward-Issue-Reprint)

---

## How Cancellations Work

When a bill is cancelled:

- The bill record is flagged `cancelled = true` and a `CancelledBill` record is created — the bill itself is **not** deleted
- Bill items and fee lines remain `retired = false` so that cancellation print-outs display correctly
- A new contra-bill may be created depending on the cancellation type
- The BHT totals are recalculated

> **Note:** Cancellation does NOT set `retired = true` on bill fee lines. This distinction is important for reports and print-outs — cancelled bills remain queryable.

---

## Nursing Discharge Restriction (Service Bills)

Once a patient's nursing discharge has been confirmed (**Inward > Search > Admissions > Nursing WorkBench > Nursing Discharge**), the **Return** and **To Cancel** actions on that patient's inward service bills (`/inward/inward_reprint_bill_service.xhtml`, reached via **Inward > Search > Service Bill**) are disabled by default:

![Return and To Cancel enabled before nursing discharge](images/23576-before-nursing-discharge-toolbar.png)

*Before nursing discharge: both Return and To Cancel are enabled.*

![To Cancel disabled after nursing discharge](images/23576-after-nursing-discharge-toolbar.png)

*After nursing discharge: To Cancel is disabled. Return stays enabled here only because this user holds the escape-hatch privilege below.*

This mirrors the nursing-discharge check that already existed for **Add Charges** (`InwardAddChargesAfterNursingDischarge`). Each action has its own escape-hatch privilege for staff who genuinely need to act after nursing discharge:

| Action | Escape-hatch privilege |
|---|---|
| Return | `InwardProcessReturnAfterNursingDischarge` |
| Cancel | `InwardProcessCancelAfterNursingDischarge` |

A user without the relevant privilege sees the button disabled in the UI; the same check is enforced server-side (`InwardSearch.navigateToCancelInpatientBill()` / `.cancelBillService()`, `InwardServiceRefundController.navigateToRefundInwardServiceBill()` / `.refundInwardServiceBill()`), so the restriction cannot be bypassed by a direct form submission.

---

## Audit Trail

Every cancellation records:

- Cancelling user
- Cancellation timestamp
- Reason for cancellation

---

## Related Articles

- [Inpatient — Final Bill Generation](Inpatient-Final-Bill-Generation) — the bill being cancelled
- [Inpatient — Patient Deposits](Inpatient-Patient-Deposits) — deposit cancellations
- [Inpatient — Final Bill Payment](Inpatient-Final-Bill-Payment) — payment cancellations
