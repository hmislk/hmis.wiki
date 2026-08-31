An interim hospital bill is a partial or preliminary bill given during a patient's hospital stay, providing an indication of charges incurred so far, while the final bill is issued after discharge and processing of claims. 

Under the section "Patient Details" all the information about the selected BHT will be displayed. 

Under the section "Fees and Details" the different types of fees accumulated by the patient during their stay will be displayed, as a set of tabs:
> * Room Charges
> * Timed Service Charges
> * Service and Investigation Charges
> * Medicine and Consumable Charges
> * Outside Charges
> * Professional Fees
> * Assistant Charges
> * Deposits & Payments
> * Post Final Payment

Each tab has its own **Excel** and **PDF** export button, so any tab's figures can be downloaded independently for record-keeping or sharing outside the system.

The old standalone "Store Issue" tab has been removed — stores are no longer a separate issuing pathway from Pharmacy, so store-issued medicine now shows up under the **Store** sub-tab inside Medicine and Consumable Charges (see below), not as its own top-level tab.

### Medicine and Consumable Charges — per-department totals

When the config `'Medicine, Sort by the type of department that issued it.'` is enabled, this tab splits medicine issues into department sub-tabs (ETU, Pharmacy, Inward, Theatre, Store, Inventory). Each sub-tab now shows a **Total** footer row summing its own bills, and the tab as a whole shows an overall **Total Medicine Issue** figure summing across every department:

![Fees and Details panel with renamed tabs and Excel/PDF export buttons on each tab](images/23339-fees-details-tabs-renamed-export.png)

In the section under "Summary" Total Charges, Amount Paid By Patient an the Due amount will be displayed.

In the section "Discharge" you can discharge a patient or cancel the discharge. The discharge time will be displayed here. 

You can select "Recalculate" to calculate the charges that will be displayed under the section "Charges"

## Outside Charges on the Printed Interim Bill

When an [Outside Charge](https://github.com/hmislk/hmis/wiki/Add-Outside-Charges) has been added to the admission, the printed/reprinted Interim Bill now lists it **by its own item name**, instead of only showing the shared charge category it belongs to (e.g. "Instrument Charges").

For example, if an Outside Charge for a "Harmonic Machine" was added under the Instrument Charges category, the Interim Bill print now shows a line reading **"Harmonic Machine"** with its amount, rather than a generic "Instrument Charges" line that gave no indication of what was actually charged:

![Interim Bill print showing the Outside Charge item name as its own line](https://github.com/hmislk/hmis.wiki/raw/master/images/issue_22989_interim_bill_item_listed.png)

If a charge category has both regular service charges **and** an Outside Charge in it, the category line shows only its regular service total, and the Outside Charge item appears as its own separate line below — so nothing is counted twice, and every amount on the bill is traceable to what it's actually for.

This applies to both the Interim Bill print (from the [Interim Bill](https://github.com/hmislk/hmis/wiki/Intrim-Bill) page) and the Interim Bill reprint (from [Interim Bill Search](https://github.com/hmislk/hmis/wiki/Intrim-Bill-Search)).

## Returned / Cancelled Services and Investigations Stay Visible

Previously, once a Service or Investigation bill was fully returned or cancelled, the item disappeared entirely from the **Service and Investigation Charges** tab, leaving no trace that it had ever been billed.

It now stays on the list. Each row shows three separate counts — **Billed Count**, **Returned / Cancelled**, and **Net Count** — plus a **Status** badge:

| Status | Meaning |
| --- | --- |
| **Active** (green) | Nothing returned or cancelled; the full billed quantity still stands |
| **Partially Returned / Cancelled** (amber) | Part of the billed quantity was returned or cancelled; the rest is still billed |
| **Fully Returned / Cancelled** (red) | The whole billed quantity has been returned or cancelled; Net Count is 0 |

![Service and Investigation Charges tab keeping fully returned/cancelled rows visible with Billed / Returned / Net counts and a status badge](images/23321-service-detail-returned-cancelled-visible.png)

The Gross / Discount / Service Charge / Net / VAT figures on the row are the **net** amounts (billed minus returned/cancelled), so a fully returned item reads as `0.00` across the money columns while still showing what was originally billed. The **View Bill Items** button remains available on these rows so the underlying bills and their returns can still be opened.

## Returned Medicines Are Deducted From the Medicine Total

When medicines that were issued to an inpatient are returned (from the Medicine Issue return workflow), the returned value is now correctly subtracted from the relevant Medicine charge line under "Charges" — e.g. "Theatre Medicine", "Inward Medicine", or the plain "Medicine" line, depending on which department issued it.

![Charges panel showing a Medicine total already net of a returned item](https://github.com/hmislk/hmis.wiki/raw/master/images/22990-medicine-return-deducted.png)

The return itself is still recorded and printable as its own "Return Bill" from the Medicine Issue tab, so the individual returned item and its value remain fully traceable — only the Medicine category *total* shown here is the net (issued minus returned) figure.

This now also covers the porter-mediated [Ward Return to Pharmacy](Inward-Ward-Return-to-Pharmacy) workflow (medicines received onto the ward via a pharmacy request, then sent back to the pharmacy by a porter) — previously this return's value was recorded but never subtracted anywhere, so it silently never reduced the Medicine total:

![Medicine and Consumable Charges tab showing the department-wise Total Medicine Issue figure already net of a porter-flow ward return](https://github.com/hmislk/hmis.wiki/raw/master/images/22990-ward-return-porter-flow-deducted.png)

> **Known limitation:** when `'Medicine, Sort by the type of department that issued it.'` is enabled, the department sub-tab totals (ETU/Pharmacy/Inward/Theatre/Store/Inventory) are correctly net overall, but a ward return is bucketed under the *returning* department (Inward) rather than the *issuing* department (Pharmacy) — so the Inward sub-tab's per-bill list can show a higher sum than its own net total line, with the difference sitting in the Pharmacy sub-tab instead. The **Total Medicine Issue** figure at the top of the tab, and the plain "Medicine"/department total lines in the Charges panel, are unaffected and always correctly net. Also, a porter-flow return bill does not yet appear as its own row in the per-bill Medicine Issue list (it's tracked differently from the older direct-issue/request return bills) — only the total reflects it.

[Back](https://github.com/hmislk/hmis/wiki/Inward)
