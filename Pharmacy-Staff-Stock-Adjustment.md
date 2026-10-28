# Pharmacy — Staff Stock Adjustment

## Overview

Staff stock is medicine held by a staff member (for example items issued to a ward sister or a theatre nurse) rather than by a department. **Staff Stock Adjustment** corrects the quantity of one batch of a staff member's stock when the physical count differs from the system.

The adjustment is recorded against the **staff member who holds the stock**, not against the pharmacy you are logged in to. The staff member's stock history and stock reports therefore show the change, and the logged-in department's own stock is not touched.

## Navigating

**Pharmacy → Adjustments → Staff Stock Adjustment**

## Step-by-Step

1. In **Select Staff**, choose the staff member whose stock you are correcting.
2. Click **List Staff Stock**. The **Stocks** table lists that staff member's batches.
3. Select the batch to correct.
4. Enter the **New Quantity**: the quantity the staff member actually holds, not the difference.
5. Enter a **Comment** explaining the correction.
6. Click **Make Adjustment**. If adjustments in your institution need a second person's approval, the button reads **Send for Approval** instead, and the stock changes only once the request is approved (see [Pharmacy Adjustment Approval Workflow](Pharmacy-Adjustment-Approval-Workflow)).

When it is saved, the **Staff Stock Adjustment Note** shows the item, the staff member, the quantity before, the change and the quantity after. Click **Print** to print it, or **New Adjustment** to start another.

![Staff Stock Adjustment Note showing Before Qty 8, Changed Qty -2 and After Qty 6 (adjustment number and staff name masked)](images/24791-staff-stock-adjustment-note.png)

## Understanding Messages

### Success
- **"Staff Stock Adjustment Successfully.."**: the staff member's stock now shows the new quantity, and the change is in their stock history.

### Error Messages
- **"Add Quantity.."**: enter the **New Quantity**.
- **"Add the Comment.."**: enter a reason in **Comment**.
- **"Select a staff stock.."**: the selected row is not a staff member's stock. Nothing is saved. List the staff member's stock again and select a batch from it.

![Staff Stock Adjustment refused with "Select a staff stock.." (staff name and code masked)](images/24791-staff-stock-adjustment-not-staff-stock.png)

## Related Features

- [Stock Adjustment](Stock-Adjustment) — corrects a department's stock instead of a staff member's
- [Pharmacy Adjustment Approval Workflow](Pharmacy-Adjustment-Approval-Workflow)

[Back to Adjustments](Pharmacy-Adjustments)
