# Admin — Inpatient Discount Matrix

Three pages, one per chargeable family, where an admin defines how much discount each insurer / scheme / payment method gets on each item category.

| Page | Covers | Reached from |
|---|---|---|
| Inward Discount Matrix — Services & Investigations | Service bills, investigation bills | Admin → Manage Inpatient Services → **Discount Matrix** tab |
| Inward Discount Matrix — Pharmacy | Pharmacy issues on BHT | same |
| Inward Discount Matrix — Room Facility Charges | Room rent, MO, nursing components | same |

Controller: `InwardDiscountMatrixController`.
Privilege: `InwardAdministration`.

## What the matrix is

A grid of:

- **Rows** — payment methods / credit companies / schemes that pay for inpatient care.
- **Columns** — item categories (or rooms, depending on the page).
- **Cells** — the percent discount.

For example: "Cash patients pay 0% off on pharmacy"; "Insurer A gets a 15% discount on services"; "Corporate plan B gets 20% off room rent in private rooms".

The matrix is consulted whenever a bill item is added to a BHT: the engine looks up `(payment method, item category) → discount %` and applies it.

## Add an entry

1. Open the appropriate matrix page (Services / Pharmacy / Rooms).
2. Pick the **payment method / credit company / scheme** for the new row.
3. Pick the **item category** (or room facility charge) for the column.
4. Enter the **discount %**.
5. Save.

## Duplicate prevention

Each (payment method, category) pair can have **only one** active matrix entry. Adding a duplicate is rejected at save time — see [#20061](https://github.com/hmislk/hmis/issues/20061) for the duplicate-prevention enforcement.

If you need to update an existing entry, edit it; do not create a new row.

## Membership scheme discounts

Membership scheme discounts apply to inward bills as well as OPD — see [#19306](https://github.com/hmislk/hmis/issues/19306). The matrix here is the place to configure the inward leg.

## When the matrix is **not** consulted

- For **outside charges** added on the BHT — those carry the supplier's price as-is.
- For **estimated professional fees** — the consultant's own fee is fixed by their fee structure, not by this matrix (but the company may discount the fee separately via the professional-fee discount matrix; check institution practice).

## Sanity-checking after changes

After editing the matrix:

1. Admit a test patient under the affected payment method.
2. Add a sample charge in each affected category.
3. Open the interim bill — confirm the discounted lines match expectation.
4. Check the credit company's per-CC commitment bill (if applicable) — see the developer guide [Inward Credit Company Settlement Tracking](https://github.com/hmislk/hmis/blob/development/developer_docs/billing/inward-cc-settlement-tracking.md).

A wrong matrix is one of the most common sources of credit-company billing disputes; spot-check before going live.

## See also

- [Admin — Inpatient Module Configuration Overview](Admin-Inpatient-Module-Configuration-Overview)
- [Admin — Inpatient Price Adjustments](Admin-Inpatient-Price-Adjustments)
- [Inward Admission Insurance and Credit Company Details](Inward-Admission-Insurance-and-Credit-Company-Details)
- [Inpatient — Final Bill Generation](Inpatient-Final-Bill-Generation)
