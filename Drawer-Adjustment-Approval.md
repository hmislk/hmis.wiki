# Drawer Adjustment Approval

When a manager approves or rejects a drawer adjustment request, a **browser confirmation dialog** now appears before the action is executed. This prevents accidental approvals or rejections with a single misclick.

---

## Navigating to the Approval Page

1. Go to **Request Manager → Request Search**
2. Set the date range and click **Search**
3. Find a **Drawer Adjustment** request with status **Pending**
4. Click **To Approve** in the Actions column

---

## Approval Page Overview

The page shows all details of the adjustment request before you act on it.

![Drawer Adjustment Approval Page](images/drawer_adjustment_approve_page.png)

Fields displayed:
| Field | Description |
|---|---|
| Request No | Unique request identifier (e.g. DRADJ-1) |
| Request Status | Current status: Pending / Under Review / Completed / Rejected |
| Bill No | The associated cashier bill number |
| Requested By | Staff member who submitted the request |
| Target User (Drawer) | The drawer holder whose balance will be adjusted |
| Payment Method | Cash, Card, etc. |
| Adjustment Amount | Positive (add) or negative (deduct) amount |
| Reason | Explanation provided by the requester |
| Requested At | Date and time the request was submitted |

---

## Approving a Request

1. Optionally enter a comment in the **Approval / Rejection Comment** field
2. Click the **Approve** button (green)
3. A confirmation dialog appears:

   > **Are you sure you want to approve this drawer adjustment?**

4. Click **OK** to confirm — the adjustment is applied and the status changes to **Completed**
5. Click **Cancel** to return to the page without making any change

![After Approval — Status: Completed](images/drawer_adjustment_approve_success.png)

---

## Rejecting a Request

1. Enter a **rejection reason** in the **Approval / Rejection Comment** field (required)
2. Click the **Reject** button (red)
3. A confirmation dialog appears:

   > **Are you sure you want to reject this drawer adjustment?**

4. Click **OK** to confirm — the status changes to **Rejected**
5. Click **Cancel** to return to the page without making any change

![After Rejection — Status: Rejected](images/drawer_adjustment_reject_complete.png)

---

## Required Privilege

This page requires the **Drawer Adjustment Approval** privilege.

To grant it:

1. Go to **Administration → Users → Manage User Privileges**
2. Select the user and department, then click **List Privileges**
3. Expand **Request Manage → Drawer Adjustment Approval**
4. Check the box and click **Update User Privileges**

---

## Related

- [Drawer Adjustment Request](Drawer-Adjustment-Request) — how to submit a new request
- [Request Manager](Request-Manager) — overview of the request workflow
