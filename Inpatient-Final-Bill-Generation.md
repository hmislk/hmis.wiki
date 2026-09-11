# Inpatient — Final Bill Generation

The final bill consolidates all charges accumulated during the admission into a single billable document. It is generated after **nursing discharge** is confirmed and must be settled before the admission is fully closed.

**Page:** Admission Profile → Billing panel → **Final Bill** (shown after discharge), or via menu search  
**XHTML:** `/inward/inward_bill_final.xhtml` (generation), `/inward/inward_bill_final_break_down.xhtml` (breakdown)  
**Controller:** `BhtSummeryController` / `InwardBeanController`  
**Privilege:** `InwardBilling` to reach the billing screens; `InwardSettleFinalBill` to settle the bill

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

Medicine that was cancelled or returned during the stay is **not** shown as a separate line — its value is already netted into the Medicine total, so the Medicine line reflects what was actually charged after cancellations/returns.

---

## Bill Generation Steps

1. Open the Final Bill page for the discharged BHT — from the admission's Interim Bill, click **Create Final Bill**.
2. Click **Process** — the system calculates all charges and updates totals.
3. Review the line items in the bill breakdown panel.
4. Optionally adjust line items (if permitted).
5. Click **Save Final Bill** — this settles the bill and moves on to payment collection. The button is disabled until the figures have been processed, and requires the `InwardSettleFinalBill` privilege.

Depending on configuration, additional options appear:
- **Show an Intermediate Bill on Final Bill Edit** — if enabled, Process shows a preliminary printable bill before Settle

Provisional bills are no longer saved from this page; see [Provisional Bill Search](Provisional-Bill-Search) to find and work with them.

---

## Bill Breakdown

The breakdown view (`inward_bill_final_break_down.xhtml`) shows charges grouped by category with subtotals. This view is useful for:

- Itemised review before settlement
- Printing a pre-settlement itemised statement for the patient or their insurance company

---

## Adjusting Category Totals

Each charge category row has an **Adjusted Total** field. By default it is editable for most categories, but locked for Room Charges, MO Charges, Maintain Charges, Nursing Charges, Linen Charges, Medical Care (ICU), Administration Charge, and Professional Charge — these are driven by other configured rules and are not meant to be hand-edited. Whether this lock applies is a per-institution setting; some institutions allow every category's Adjusted Total to be edited freely.

If the sum of the category totals doesn't match the sum of the adjusted totals, Settle can be blocked with "There is a difference between actual and adjusted values. Please Adjust category amount correctly." — also a per-institution setting; some institutions don't enforce this check.

See [Application-Level Configuration](Admin-Application-Level-Configuration) for the keys that control both.

---

## Professional Fees on the Final Bill

The **Profesionall Fee** panel below the charge types lists one row per doctor, with the doctor's total fee and an **Adjusted Value**. Every doctor fee that makes up the **Professional Charge** total is listed there:

- fees added through **Add Professional Fee**, and
- doctor fees charged on a **service bill**. For example, an MRI "REPORTING - Dr ..." item billed by the Diagnostic Centre carries the radiologist's fee.

If the same doctor has both, their row shows the combined amount. Click **View** to see each fee on its own line with its bill number. That's the quickest way to spot a fee that was entered twice, such as a reporting fee already on the MRI bill that was also added as a professional fee.

![Final bill Profesionall Fee panel with two doctors and the line for professional charges without a doctor](images/23723-final-bill-professional-fee-table.png)

*Doctor B's 1,000.00 combines a 500.00 reporting fee from the MRI service bill with a 500.00 professional fee. The line underneath is a service item charged under Professional Charge with no doctor attached. The three add up to the 4,000.00 Professional Charge total. Doctor names are replaced; amounts are local test data.*

In the **Fee Breakdown** popup, fees from a service bill show their amount as plain text rather than an editable box. They belong to that service bill, so change them there (a return or cancellation of the service bill), not on the final bill. Fees from professional fee bills stay editable.

![Fee Breakdown popup showing a professional fee bill row with an editable adjusted value and a service bill row that is read-only](images/23723-fee-breakdown-service-bill-row.png)

*The same doctor on two bills: `Inward/INWPRO/...` (a professional fee, editable) and `OPDDC//...` (the MRI service bill, read-only). Doctor name replaced.*

**Professional charges without a doctor.** Some service items are charged under Professional Charge with the whole amount as a hospital fee and no doctor, for example a reporting item set up without a staff fee. No doctor row can show those, so the panel shows their total on a separate line: *Professional charges without a doctor (from service bills)*.

**Adjusting a doctor's fee** changes the Professional Charge adjusted total only by the amount you changed. Doctor fees from service bills and the no-doctor charges stay in the total. For example, lowering a 2,000.00 fee to 1,500.00 on a 4,000.00 Professional Charge gives an adjusted total of 3,500.00. As with any category, Save Final Bill is blocked while adjusted and actual totals differ, if that check is switched on (see above).

---

## Price Matrix Value (Service Charge Margin)

If any of the admission's charge categories are covered by a configured [Price Matrix](Inward-Price-Adjustment-Matrix), the markup the matrix applied is already folded into that category's **Total** — it isn't billed separately. To let billing staff see how a category's Total was arrived at, the **Charges Overview** panel and the **Charge Types** grid both show a **Service Charge (Margin)** figure alongside Total:

- **Charges Overview** (top-right panel): **Gross Total** (before any matrix markup) and **Service Charge (Margin)** (the matrix markup), which together add up to **Total Charges**.
- **Charge Types** grid: a **Service Charge (Margin)** column next to **Total**, per charge category — covers Room Charges, Maintain Charges, MO Charges, Nursing Charges, Linen Charges, Medical Care (ICU), Administration Charge, Professional Charge, and matrix-priced services/investigations.

![Charges Overview and Charge Types showing Service Charge (Margin)](images/22975-01-charges-overview-and-charge-types-matrix-value.png)

Both figures are informational only — editing Adjusted Total still works the same way described above.

---

## Credit Company Allocation (Credit Admissions)

For an admission with **Payment Method = Credit**, clicking **Process** also splits the net due between the credit company(ies) recorded on the admission and the patient's own co-payment. See [Insurance Allocation on the Final Bill](Inward-Admission-Insurance-and-Credit-Company-Details#insurance-allocation-on-the-final-bill) for how the split is calculated and how to override it before settling.

If the credit company + patient allocation rows don't add up to the net due amount, Settle can be blocked with "Total allocation (...) must equal the net due amount (...)." — this is also a per-institution setting; see [Application-Level Configuration](Admin-Application-Level-Configuration).

## Discounts

Discounts can be applied to the final bill through the Discount Matrix configuration. See [Admin — Inpatient Discount Matrix](Admin-Inpatient-Discount-Matrix).

---

## Price Adjustments

Price adjustments are the hospital's **service-charge margin**, configured as a matrix for services, investigations, pharmacy, store items and room facility charges. The margin is resolved when each item is billed and is already inside the category totals shown here — it is not something applied on this screen, and it increases rather than reduces the bill. See [Inward Price Adjustment Matrix](Inward-Price-Adjustment-Matrix) and [Admin — Inpatient Price Adjustments](Admin-Inpatient-Price-Adjustments).

---

## After Settlement

Once **Save Final Bill** is clicked:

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
- [Admin — Inpatient Price Adjustments](Admin-Inpatient-Price-Adjustments) — configuring the service-charge margin matrix
- [Inpatient Final Bill](Finance-Inpatient-Final-Bill) — the finance view: what the bill is made of, and reprinting, correcting or cancelling it
