**Path:** Pharmacy > Procurement > Create Purchase Orders

![screencapture-qa-carecode-org-qa1-faces-pharmacy-pharmacy-purhcase-order-request-xhtml-2025-05-27-08_06_55](https://github.com/user-attachments/assets/a226c98a-05b3-499b-b63b-13ebff7ec352)

First, search and select the supplier and payment method. Next, add items to the purchase order. There are a few ways we can add items to the purchase order. 
* 1. Add all supplier items
* 2. Add all supplier items below ROL (Re-Order Level)
* 3. Add a single supplier item
* 4. Add any item

After adding items, you can enter the quantity, free quantity, and the purchase rate. Then the total cost will be calculated automatically. For each item, you can also see the history of sales, available stock, expiry, etc., to make a more educated decision on how much to order. 

After adding items to the PO, you can save the purchase order or finalise the purchase order. When a PO is saved, you can go back and edit the details of the PO, but the PO can not be approved. When a PO is finalised, it can not be edited and is ready to be approved.

When the PO is finalised, we can print the PO request.

![screencapture-qa-carecode-org-qa1-faces-pharmacy-pharmacy-purhcase-order-request-xhtml-2025-05-27-08_19_40](https://github.com/user-attachments/assets/9a84510e-e24c-48ac-b637-808124008ee0)

## Warning when an item is already on an open purchase order

When you add an item that is already on another purchase order that has not yet received its goods, a warning appears at the top of the page listing those purchase order numbers.

![Warning shown when adding an item that is already on an open purchase order](images/23811-po-open-po-warning.png)

*Adding Cataflam 50mg Tab warns that it is already on two purchase orders awaiting goods — and the item is still added as line 01.*

This is a warning only, never a block. The item is always added, so you can still order deliberately from a second supplier, or top up an order that is only partly covered. The warning counts purchase orders across the whole hospital, both approved orders still waiting for goods and finalised requests not yet approved. Once the goods for a line arrive on a GRN, that order stops triggering the warning.

![No warning for an item whose earlier order has already been received](images/23811-po-no-warning.png)

*Fexet 60mg Tab adds as line 02 with no warning, because its earlier purchase order has already been received.*

Administrators can turn the warning off with the configuration option **Pharmacy PO - Warn When Item Is On An Open Purchase Order**.

[Back](https://github.com/hmislk/hmis/wiki/Pharmacy-Ordering)