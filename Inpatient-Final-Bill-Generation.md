# Inpatient — Final Bill Generation

The final bill consolidates all charges accumulated during the admission into a single billable document. It is generated after **nursing discharge** is confirmed and must be settled before the admission is fully closed.

**Page:** Admission Profile → Billing panel → **Final Bill** (shown after discharge), or via menu search  
**XHTML:** `/inward/inward_bill_final.xhtml` (generation), `/inward/inward_bill_final_break_down.xhtml` (breakdown)  
**Controller:** `BhtSummeryController` / `InwardBeanController`  
**Privilege:** `InwardBilling`

---

## What the Final Bill Includes

Some final bill aggregates samples are given below:

| Charge Category | Examples |
|---|---|
| Room charges | Room rent, guardian room rent |
| Timed services | Oxygen, IV fluids, nursing procedures |
| Services & investigations | Lab tests, radiology, physiotherapy |
| Outside charges | External provider fees |
| Pharmacy issues | Medicines dispensed to the BHT |
| Professional fees | Consultant and specialist fees |
| Surgery fees | Theatre and surgery charges |
| Admission items | Auto-charged items configured on the admission type |

---

## Bill Generation Steps

1. Open the Final Bill page for the discharged BHT.
2. Click **Process** — the system calculates all charges and updates totals.
3. Review the line items in the bill breakdown panel.
4. Optionally adjust line items (if permitted).
5. Click **Settle** — this locks the bill and redirects to payment.

Depending on configuration, additional options appear:
- **Show an Intermediate Bill on Final Bill Edit** — if enabled, Process shows a preliminary printable bill before Settle
- **Save Provisional Bill** — saves a draft without settling (if config key enabled)

---

## Bill Breakdown

The breakdown view (`inward_bill_final_break_down.xhtml`) shows charges grouped by category with subtotals. This view is useful for:

- Itemised review before settlement
- Printing a pre-settlement itemised statement for the patient or their insurance company

---

## Credit Company Allocation (Credit Admissions)

For an admission with **Payment Method = Credit**, clicking **Process** also splits the net due between the credit company(ies) recorded on the admission and the patient's own co-payment. See [Insurance Allocation on the Final Bill](Inward-Admission-Insurance-and-Credit-Company-Details#insurance-allocation-on-the-final-bill) for how the split is calculated and how to override it before settling.

## Discounts

Discounts can be applied to the final bill through the Discount Matrix configuration. See [Admin — Inpatient Discount Matrix](Admin-Inpatient-Discount-Matrix).

---

## Price Adjustments

Per-BHT price adjustments (overrides to standard fees) can be applied for services, investigations, pharmacy, and store items. See [Admin — Inpatient Price Adjustments](Admin-Inpatient-Price-Adjustments).

---

## After Settlement

Once **Settle** is clicked:

- `patientEncounter.paymentFinalized = true`
- The final bill is locked — no further charges can be added
- The Admission Profile Billing panel switches from "Interim Bill" to "Final Bill"
- Proceed to [Inpatient — Final Bill Payment](Inpatient-Final-Bill-Payment)

---

## Interim Bill (During Admission)

Before discharge, an **Interim Bill** (running total) is available from the Admission Profile at any time. It shows the current total without finalising anything. See also the **Estimated Bill** which includes professional fee estimates.

---

## Related Articles

- [Inpatient — Nursing Discharge](Inpatient-Nursing-Discharge) — must be confirmed before settling the bill
- [Inpatient — Room Discharge](Inpatient-Room-Discharge) — must be done before nursing discharge
- [Inpatient — Final Bill Payment](Inpatient-Final-Bill-Payment) — collecting payment after settling
- [Inpatient — Final Bill Versions](Inpatient-Final-Bill-Versions) — creating corrected versions, retiring, and emailing a final bill after the first version is settled
- [Inward Admission — Insurance and Credit Company Details](Inward-Admission-Insurance-and-Credit-Company-Details) — recording credit companies and how the final bill splits charges between them and the patient
- [Inpatient — Patient Deposits](Inpatient-Patient-Deposits) — deposits collected earlier are applied here
- [Admin — Inpatient Discount Matrix](Admin-Inpatient-Discount-Matrix) — configuring discounts
- [Admin — Inpatient Price Adjustments](Admin-Inpatient-Price-Adjustments) — per-BHT price overrides
