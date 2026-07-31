# pharmacy_transfer_request_list_search_for_approval
Source: `/pharmacy/pharmacy_transfer_request_list_search_for_approval.xhtml`

Lists all transfer requests created by the current department for a date range, with **Edit Request**, **To Approve**, and **View Bill** actions per row (enabled/disabled based on whether the request has been checked/approved/cancelled). Not currently linked from the Disbursement menu — reachable only by direct URL.

![Request list with Edit/To Approve/View actions](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/22567-01-search-for-approval-button-states.png)

## Privileges
- `PharmacyDisbursementRequestApproval` - requires `PharmacyDisbursementRequestApproval` permission.
