# Admin — Inpatient Charge Type Labels

**Page**: `/inward/inward_charge_type_labels.xhtml`
**Reached from**: [Admin — Manage Inpatient Services](Admin-Inpatient-Module-Configuration-Overview) → **Charge Type Labels** tab.
**Controller**: `InwardChargeTypeLabelController`
**Privilege**: `InwardAdministration`

This page lets an institution **rename the charge-type buckets** that appear on the inward final bill, the interim bill, and the charge-type breakdown / summary reports.

Out-of-the-box buckets include: *Pharmacy*, *Lab Investigations*, *Services*, *Outside Charges*, *Room Charges*, *Professional Fees*, *Theatre*, *Timed Services*. Different hospitals call them different things — this is where you alias them.

## What you can change

For each charge type (`ChargeType` enum value) you can set:

- **Display label** — the name shown to patients and staff on bills and reports.
- **Display order** — controls the order of rows on the breakdown.
- **Hidden** flag — to suppress a bucket entirely if it does not apply to your hospital.
- **Description / note** — internal note for administrators.

The label change is applied wherever the bill is rendered, including:

- Final bill print.
- Interim bill print.
- The Inward Charge Type Summary by BHT report ([#19928](https://github.com/hmislk/hmis/issues/19928)).
- The Inward Charge Type Breakdown by BHT report ([#19930](https://github.com/hmislk/hmis/issues/19930)).

## Examples

| Default label | Common alias |
|---|---|
| Pharmacy | Medications |
| Lab Investigations | Laboratory |
| Outside Charges | External Services |
| Professional Fees | Doctors' Fees |
| Theatre | Operating Theatre |
| Timed Services | Special Services |

Pick aliases that match the language your patients see on every other hospital document — consistency reduces billing-counter queries.

## What you cannot change

- The **underlying charge type** that a bill item maps to. That mapping is driven by item-type configuration elsewhere and by `BillType` / `BillTypeAtomic`.
- The **order in which items are summed**. The display order changes the row order on reports, but bills are still computed correctly.
- **Historical bills' labels**. Already-rendered final bills (where the patient kept a paper copy) used the labels active at print time; changing labels here does not invalidate history.

## See also

- [Admin — Inpatient Module Configuration Overview](Admin-Inpatient-Module-Configuration-Overview)
- [Admin — Inpatient Discount Matrix](Admin-Inpatient-Discount-Matrix)
- [Inpatient — Final Bill Generation](Inpatient-Final-Bill-Generation)
- [Inward Admission Insurance and Credit Company Details](Inward-Admission-Insurance-and-Credit-Company-Details)
