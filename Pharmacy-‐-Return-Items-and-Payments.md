Path: Pharmacy > Retail Transactions > Return Items and Payments

1. Search and Find the bill which needs to be returned

Then select the return button under actions.

2. Enter the returning quantity

3. Enter a comment 

$. then select "Return" to return the items and the payment

## Recent Fixes (July 2026)

A configurable day-limit now governs retail sale returns (applies to both this two-step return flow and the cash/item pre-return flow):

- **Within the "days allowed without approval" window (default 3 days)** — returns proceed as before, no approval needed.
- **Between that limit and a second "days allowed with approval" outer limit (default 7 days)** — the return is blocked until an approval request is submitted (via a new "Request Approval" action) and approved by a user with the `PharmacyRetailSaleReturnApproval` privilege, through the standard request/approval workflow.
- **Beyond the outer limit** — the return is hard-blocked with no override.

Both limits are configurable (config keys: *"Pharmacy Retail Sale Return - Days Allowed Without Approval"* and *"Pharmacy Retail Sale Return - Days Allowed With Approval"*). The cash-refund step is intentionally left ungated so normal processing delay between pharmacist and cashier doesn't retroactively block a refund. ([Issue #22055](https://github.com/hmislk/hmis/issues/22055), [PR #22059](https://github.com/hmislk/hmis/pull/22059))