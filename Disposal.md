# Pharmacy Disposal Issue - Step by Step Guide

## Navigation

**Path:** Pharmacy → Consumption → Issue

> **Note:** As of July 2026, the main menu item and page labels for this feature show "Consumption" instead of "Disposal", though the underlying feature/URL are unchanged.

## Step-by-Step Process

### 1. Add Items for Disposal

- **Search Items**: Use the search field to find items by name, code, or barcode
- **Select Items**: Click on the desired item from the search results
- **Enter Quantity**: Specify the quantity to be disposed
- **Add to List**: Press "Add" to add the item to the disposal list
- **Remove Items**: Use the "Remove" button to remove items from the list if needed

### 2. Select Issuing Department

- Choose the department that is issuing/disposing the items from the dropdown menu

### 3. Enter Request Number

- Provide a reference number for tracking the disposal request

### 4. Enter Comments

- Add any relevant comments about the disposal (reason, condition, etc.)

### 5. Complete the Disposal

- Click "Issue" to process the disposal
- The system will generate a disposal record

![screencapture-qa-carecode-org-coop-test-faces-pharmacy-pharmacy-issue-xhtml-2025-02-02-19_45_52](https://github.com/user-attachments/assets/ed9f4733-4fb8-4912-9e38-b51eb2d29516)

### 6. Print Disposal Receipt

- Print the disposal bill for record keeping
- Use "New Issue" to start a new disposal process
![screencapture-qa-carecode-org-coop-test-faces-pharmacy-pharmacy-issue-xhtml-2025-02-02-19_46_28](https://github.com/user-attachments/assets/08f7f9e4-c47d-46f1-86b3-73d928b4011a)

## Recent Fixes (July 2026)

- **Menu/page labels changed from "Disposal" to "Consumption"** — the pharmacy disposal menu item, page headings, button captions, tooltips, and dialog titles now read "Consumption" instead of "Disposal" (user-facing labels only; underlying workflow and data are unchanged). ([Issue #9346](https://github.com/hmislk/hmis/issues/9346), [PR #22140](https://github.com/hmislk/hmis/pull/22140))
- **Expired items can no longer be disposed/issued** — issuing an expired item via Disposal now blocks with a validation message instead of allowing the transaction. ([Issue #14081](https://github.com/hmislk/hmis/issues/14081), [PR #21734](https://github.com/hmislk/hmis/pull/21734))



[Back](https://github.com/hmislk/hmis/wiki/Pharmacy-Transactions-between-different-units)