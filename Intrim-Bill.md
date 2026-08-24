An interim hospital bill is a partial or preliminary bill given during a patient's hospital stay, providing an indication of charges incurred so far, while the final bill is issued after discharge and processing of claims. 

Under the section "Patient Details" all the information about the selected BHT will be displayed. 

Under the section "Fees and Details" the different types of fees accumulated by the patient during their stay will be displayed. These different types of details and fees include,
> *  Room details
> * Timed service details 
> * Service Details 
> * Medicine Issued
> * Store Issue
> * Outside Charge Details
> * Professional Fees
> * Assisting Fees 
> * Payments

In the section under "Summary" Total Charges, Amount Paid By Patient an the Due amount will be displayed.

In the section "Discharge" you can discharge a patient or cancel the discharge. The discharge time will be displayed here. 

You can select "Recalculate" to calculate the charges that will be displayed under the section "Charges"

## Outside Charges on the Printed Interim Bill

When an [Outside Charge](https://github.com/hmislk/hmis/wiki/Add-Outside-Charges) has been added to the admission, the printed/reprinted Interim Bill now lists it **by its own item name**, instead of only showing the shared charge category it belongs to (e.g. "Instrument Charges").

For example, if an Outside Charge for a "Harmonic Machine" was added under the Instrument Charges category, the Interim Bill print now shows a line reading **"Harmonic Machine"** with its amount, rather than a generic "Instrument Charges" line that gave no indication of what was actually charged:

![Interim Bill print showing the Outside Charge item name as its own line](https://github.com/hmislk/hmis.wiki/raw/master/images/issue_22989_interim_bill_item_listed.png)

If a charge category has both regular service charges **and** an Outside Charge in it, the category line shows only its regular service total, and the Outside Charge item appears as its own separate line below — so nothing is counted twice, and every amount on the bill is traceable to what it's actually for.

This applies to both the Interim Bill print (from the [Interim Bill](https://github.com/hmislk/hmis/wiki/Intrim-Bill) page) and the Interim Bill reprint (from [Interim Bill Search](https://github.com/hmislk/hmis/wiki/Intrim-Bill-Search)).

## Returned Medicines Are Deducted From the Medicine Total

When medicines that were issued to an inpatient are returned (from the Medicine Issue return workflow), the returned value is now correctly subtracted from the relevant Medicine charge line under "Charges" — e.g. "Theatre Medicine", "Inward Medicine", or the plain "Medicine" line, depending on which department issued it.

![Charges panel showing a Medicine total already net of a returned item](https://github.com/hmislk/hmis.wiki/raw/master/images/22990-medicine-return-deducted.png)

The return itself is still recorded and printable as its own "Return Bill" from the Medicine Issue tab, so the individual returned item and its value remain fully traceable — only the Medicine category *total* shown here is the net (issued minus returned) figure.

[Back](https://github.com/hmislk/hmis/wiki/Inward)
