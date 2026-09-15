**Path:** Pharmacy > Procurement > Purchase Orders Approval

![screencapture-qa-carecode-org-qa1-faces-pharmacy-pharmacy-purhcase-order-list-to-approve-xhtml-2025-05-27-08_22_10](https://github.com/user-attachments/assets/9674d03b-3dff-4c07-97f0-f7d8cb30ead2)

You can search PO requests using,
* Date Range
* Supplier
* Requested User
* Requested Department
* PO Number
* Requested Value
* Approved Value

After identifying the PO that needs approval, select the Approve OP button available under actions.

![screencapture-qa-carecode-org-qa1-faces-pharmacy-pharmacy-purhcase-order-approving-xhtml-2025-05-27-08_26_21](https://github.com/user-attachments/assets/4935c611-c03f-491f-9787-b6152d08e1f6)

Here you can check and edit the information that was entered during PO creation, such as payment method, quantity, free quantity, purchase rate, etc.

Then select the approve button to approve the PO request. Then a new PO will be printed.

![screencapture-qa-carecode-org-qa1-faces-pharmacy-pharmacy-purhcase-order-approving-xhtml-2025-05-27-08_29_35](https://github.com/user-attachments/assets/d3e9820c-e1d0-43e6-994b-03d65e9b7328)

## Sending the purchase order to the supplier by SMS

After approval, the printed purchase order carries a **Send SMS** button, next to Print and Send Email. The same button is available later on the purchase order view page, so an order can be sent again at any time.

![Send Purchase Order SMS dialog with the supplier's number and message](images/23811-po-send-sms-dialog.png)

*The dialog fills in the supplier's stored mobile number and a message containing a link to the order. Both can be edited before sending.*

The number is taken from the supplier's record, falling back to their telephone number if no mobile is stored. You can type a different number for this message without changing the supplier's record. The message text can also be edited before sending.

The link in the message opens the purchase order in a web browser with no login, so the supplier can read and print it.

![Purchase order as the supplier sees it through the SMS link](images/23811-public-po-view.png)

*The supplier sees the order number, date, payment terms, items and total, with a Print button.*

The link is signed and does not expire in normal use. A link that has been altered shows "Purchase order not available" instead of the order. Only approved purchase orders can be sent this way.

Administrators can hide the button with the configuration option **Pharmacy PO - Show Send SMS Button**, and change the message wording with **Pharmacy PO - SMS Template**. The template understands `{po_no}`, `{institution}`, `{supplier}`, `{net_total}` and `{link}`.

[Back](https://github.com/hmislk/hmis/wiki/Pharmacy-Ordering)
