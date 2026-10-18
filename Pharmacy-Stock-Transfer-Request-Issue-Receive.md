# Pharmacy Stock Transfer: Request → Issue → Receive

This guide walks pharmacy and store staff through the complete **inter-department stock transfer** workflow, where one department requests stock from another, the supplying department issues it to a staff member, and the requesting department receives it into their stock.

The workflow has three stages, performed by two departments:

| Stage | Performed by | Result |
|-------|--------------|--------|
| **1. Request** | Requesting department | A transfer request is created, finalized, and approved |
| **2. Issue** | Supplying department | Stock is issued to a carrying staff member |
| **3. Receive** | Requesting department | Stock is received into the requesting department |

Throughout this guide we use a worked example: the **GRO** department requesting store items from **General Stores**.

---

## Before You Start

- You must be logged in and have the **Pharmacy Disbursement** privileges for the actions you perform.
- The requesting department can only request item types it is configured to stock.
- The supplying department must have the requested items in stock.

To switch between departments during this workflow, use **Logout** (top-right of the menu bar) and log back in, then select the correct department on the **Select Department** screen.

![Select Department screen](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_01_department_selection.png)

---

## Stage 1 — Create and Approve the Transfer Request

*Performed while logged in to the **requesting** department (GRO in this example).*

### 1.1 Open the Disbursement area

Go to **Pharmacy** > **Disbursement**. The **Disbursement Management** screen opens with tabs for **Transfer Requests**, **Issues**, **Receive**, and **Reports**.

![Disbursement Management screen](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_02_disbursement_index.png)

### 1.2 Start a new request

On the **Transfer Requests** tab, click **Create Request**. Select the department you are requesting **from** — either from the dropdown or from the **Departments with Recent Requests Sent To** quick-pick buttons.

![Select department to request from](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_03_create_request_select_dept.png)

Once a department is selected, the request form shows **Request From** (your department) and **Request To** (the supplying department), along with the item types each department supports.

![Empty request form](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_04_request_form_empty.png)

### 1.3 Choose the department type and add items

1. Set the **Department Type** (for store consumables this is **Store**).
2. In the **Add Items** section, type part of an item name in the **Item** box. A suggestion list appears.
3. Select the item, enter the **Quantity**, and click **Add Item**.

> **Tip — keyboard entry:** You can add items entirely from the keyboard. Type the item name, press **Enter** to select the highlighted suggestion, type the quantity, then press **Enter** again to add the row. The cursor returns to the Item box ready for the next item.

![Request form ready to add items](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_05_request_form_ready.png)

Each added item appears in the **Bill Items** list with its quantity.

![First item added to the request](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_06_first_item_added.png)

Repeat until all required items are listed. In the example, seven items were added.

![Request with seven items before saving](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_07_request_7items_before_save.png)

### 1.4 Save the request

Click **Save**. A confirmation message **"Transfer Request Successfully Created"** appears, and the request receives a request number (for example **TREQ/RH/GRO/26/00053**).

![Request saved](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_08_request_saved.png)

#### Edit a saved request before finalizing

A saved request can be changed until it is finalized.

1. On the **Transfer Requests** tab, click **Finalize Requests**, then **Search**.
2. Click **Edit and Finalize Request** on the request.
3. Add items as in step 1.3, or click **Remove** on any item that is no longer needed.
4. Click **Save**.

A removed item stays removed: it does not come back when the request is opened again, and it is not included when the request is approved.

![Saved request reopened after removing an item](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_08a_edit_request_item_removed.png)

### 1.5 Finalize the request

Click **Finalize**. Confirm the prompt **"Are you sure you want to finalize this transfer request? This action cannot be undone."** A message **"Transfer Request Successfully Finalized"** confirms the request is ready for approval.

![Request finalized](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_09_request_finalized.png)

### 1.6 Approve the request

1. On the **Transfer Requests** tab, click **Approve Requests**.
2. Set the date range if needed and click **Search**. Your finalized request appears in the list with an **Approve Request** button.

![Approve Requests list](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_10_approve_request_list.png)

3. Click **Approve Request** to open the approval view, which shows every requested item.

![Approval view](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_11_approval_view.png)

4. Click **Approve**. The request is now approved and ready for the supplying department to issue.

![Request approved](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_12_request_approved.png)

### 1.7 Reject the request

If the request should not go ahead, the person approving it can reject it
instead. Approval happens inside the requesting department, so rejecting means
your department has decided not to authorise its own request — it is not the
supplying department refusing to supply. Rejecting is final: a rejected request
cannot be approved afterwards, and a new request must be raised instead.

1. Open the approval view as in step 1.6.
2. Click **Reject**, next to **Approve** at the top right.
3. Enter a **reason for rejection**. This is required — the request will not be
   rejected without one.
4. Click **Reject Request**.

You are returned to the **Approve Requests** list, where the request now shows
**Cancelled at**, **Cancelled By** and the **Reason** in red, and its **Approve
Request** button is greyed out. The request stays visible in that list rather
than disappearing, so everyone can see it was rejected and why.

Rejecting moves no stock, and the request is never sent to the supplying
department. Nothing has been issued at this stage, so there is nothing to
reverse — the request is simply closed with a reason recorded against it.

> **Who can reject?** The same permission that allows approving a transfer
> request (`PharmacyDisbursementRequestApproval`). If **Approve** is greyed out
> for you, **Reject** will be too.


---

## Stage 2 — Issue the Stock

*Performed while logged in to the **supplying** department (General Stores in this example). Log out and log back in, selecting the supplying department.*

### 2.1 Open the issue list

Go to **Pharmacy** > **Disbursement** > **Issues** tab > **Issue for Requests**. Click **Search** to list approved requests awaiting issue. Find the request and click **Issue**.

![Issue request list](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_13_issue_request_list.png)

### 2.2 The issue page

The issue page lists each requested item with its **Requested Qty**, **Issued Qty**, **Remaining Qty**, **Stock in Units**, **Expiry**, and an editable **Qty** to issue. A batch is auto-selected for each item that has stock, and the issue quantity is pre-filled.

![Issue page](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_14_issue_page.png)

### 2.3 Select the carrying staff member

In **Select Staff Name**, type at least three letters of the staff member's name. The matching staff appear in a short list; select the person who will carry the stock to the requesting department.

> **Tip:** You can type a full name (for example *first name surname*) — the search matches every word you type, in any order.

### 2.4 Enter a comment and issue

1. Enter a **Comment** (this field is required).
2. Review the issue quantities for each row.
3. Click **Issue** and confirm the prompt **"Are you sure you want to Settle This Bill ?"**

![Issue ready with six items](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_15_issue_ready_6items.png)

After issuing, a printable issue receipt is shown. The stock is now deducted from the supplying department and held against the selected staff member until it is received.

![Issue print preview](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_16_issue_print_preview.png)

### 2.5 Cancel an approved request instead of issuing

If an approved request should not be supplied at all, cancel it before anything is issued.

1. In the **Issue for Requests** list, click **View Request** on the row.
2. Click **Cancel Request** at the top right. The button is greyed out once an issue has been made against the request.
3. Enter the reason in the **Cancellation comment (required)** box. The box is always empty when the dialog opens.
4. Click **Yes**.

![Cancel Request dialog with the required comment box](images/24517-cancel-dialog-comment-required.png)

*The Cancel Request dialog. A reason must be typed before Yes will cancel the request.*

If you click **Yes** with the box empty, or with only spaces in it, the request is not cancelled and the message **"Please Provide a comment to cancel the bill"** appears.

![Error shown when the cancellation comment is missing](images/24517-cancel-blank-comment-blocked.png)

*Clicking Yes without a comment leaves the request as it was and shows this error.*

After a successful cancellation you are returned to the **Issue for Requests** list, and the cancellation is recorded with its own bill number and your comment.

---

## Stage 3 — Receive the Stock

*Performed while logged in to the **requesting** department (GRO). Log out and log back in, selecting the requesting department.*

### 3.1 Open the receive list

Go to **Pharmacy** > **Disbursement** > **Receive** tab > **Receive Issued Items**. Click **Search** to list issued transfers awaiting receipt. Find the issue (shown with the supplying department and the carrying staff member) and click **Receive**.

![Issued list ready to receive](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_17_issued_list_to_receive.png)

### 3.2 The receive page

The receive page lists each issued item with its **Issued Quantity** and an editable **Receiving Quantity** (pre-filled to the issued amount). Adjust the receiving quantity only if you are receiving less than was issued.

![Receive page ready](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_18_receive_page_ready.png)

### 3.3 Confirm and receive

1. Enter a **Comment** (required).
2. Click **Receive** and confirm the prompt **"Are you sure you want to receive this transfer?"**

> **Note:** The **Receive** button is protected against accidental double-clicks. Even if the button is clicked more than once, the transfer is only received once — stock is not duplicated.

After receiving, a printable receive receipt is shown. The stock is now added to the requesting department's inventory, and the original issue is marked as fully received.

![Receive print preview](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/transfer_19_receive_print_preview.png)

---

## What Happens to Stock at Each Stage

| Stage | Supplying dept stock | Carrying staff stock | Requesting dept stock |
|-------|----------------------|----------------------|-----------------------|
| After **Issue** | decreased by the issued quantity | increased by the issued quantity | unchanged |
| After **Receive** | unchanged | decreased to zero | increased by the received quantity |

This means stock is always accounted for — it moves from the supplying department, to the carrying staff member, and finally into the requesting department.

---

## Partial Transfers

### Issuing Less Than Requested

You do not need to issue the full requested quantity at once. The system tracks **Remaining Qty** across multiple issues:

1. On the issue page, the **Issued Qty** column defaults to the full requested amount
2. Change the quantity to issue only what is currently available
3. After issuing, the **Remaining Qty** on future issues reflects what's still needed
4. You can issue the remaining quantity later — the system pre-fills with the outstanding amount

**Example — Partial Issue:**
- Request: 30 units of Gauze
- First issue: 10 units → **Remaining Qty: 20**
- Second issue: 20 units (auto-filled) → **Remaining Qty: 0**

**Example — Partial Receive:**
- Issued: 15 units of A4 Paper
- You can receive less than was issued on the receive page
- Remaining items remain "in transit" and appear on the Goods in Transit report

### Tracking Partial Transfers

Each partial issue creates a separate issue bill with its own bill number:

| Request | Issue 1 | Issue 2 |
|---------|---------|---------|
| TREQ/RH/LBK/26/00082 (30 units) | TI/RH/GSK/26/00219 (10 units) | TI/RH/GSK/26/00220 (20 units) |

All partial issue bills are linked to the same original request, and the remaining quantity tracks correctly across all of them.

---

## Insufficient Stock Handling

When the supplying department does not have enough stock to fulfill a request:

1. The system detects the shortage when you click **Issue**
2. The item with insufficient stock is **removed** from the bill
3. No partial stock deduction occurs — the entire item is rejected
4. An error message appears: **"No Bill Items are added to Transfer"** (if all items fail)

![Insufficient stock blocked on issue page](images/transfer_insufficient_stock_blocked.png)

> **Important:** The system does NOT partially issue available stock when one item has insufficient quantity. The failing item is rejected entirely. If you have multiple items and some pass while others fail, only the passing items are included in the issue.

**If Stock Runs Out Between Issues:**
- If you issued some items earlier and stock for remaining items has been consumed, the new issue will fail with the same behavior
- Add stock to the supplying department before attempting to issue again

**Error Messages for Stock Issues:**

| Message | Meaning |
|---------|---------|
| "[Item name] is not available in the stock" | The specific item has zero available stock |
| "No Bill Items are added to Transfer" | All items were rejected due to stock issues |

---

## Tips and Troubleshooting

- **A list is empty after opening it:** Most transfer lists are filtered by date. Click **Search** (adjusting the date range if needed) to load records.
- **An item cannot be requested:** The requesting department can only request item types it is configured to support. Check the item-type information shown on the request form.
- **An item has no batch or quantity on the issue page:** If a row shows blank Stock/Expiry/Quantity even though stock exists, a batch was not auto-selected for that item. Remove that row to issue the rest, and report the item to your administrator.
- **The comment field is required:** Both the issue and receive screens require a comment before the bill can be settled.
- **Switching departments:** Use **Logout** and log back in to change the active department between stages.

---

## Related Pages

- [Goods in Transit Report](Pharmacy/Goods-in-Transit-Report.md) — Track issued-but-not-yet-received items
- [Stores Stock Transfers](Stores-Stock-Transfers)
- [Theatre Stock Transfers](Theatre-Stock-Transfers)
- [Direct Issue to BHTs from Pharmacy](Direct-Issue-to-BHTs-from-Pharmacy)
- [Pharmacy Batch Management and Expiry Tracking](Pharmacy-Batch-Management-and-Expiry-Tracking)
