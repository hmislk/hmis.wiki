# Inward Ward Return to Pharmacy

## Overview

When medicines that were issued to a ward are no longer needed — for example, a patient was discharged or a treatment plan changed — ward staff can return the unused items to the pharmacy. The medicines are physically carried by a porter, and the return is tracked in the system. If the return was submitted in error and the pharmacy has not yet accepted the items, ward staff can cancel the return, which automatically restores the stock back to the ward.

## When to Use

Use this feature when:
- Medicines issued to the ward are no longer required for a patient and need to go back to the pharmacy
- A ward return was submitted in error and needs to be cancelled before the pharmacy accepts the items
- You need to record the handover of medicines from the ward to a porter who will deliver them to the pharmacy

## How to Use

### Creating a Return to Pharmacy

1. Navigate to **Inward** → **Pharmacy** → **Return Medicines to Pharmacy** (or the equivalent menu entry for your ward)
2. The ward stock list will display items currently held in the ward
3. For each item to return:
   - Locate the item and batch in the stock list
   - Enter the **quantity** to return
   - Click **Add** to add the line
4. Select the **Porter** who will carry the medicines to the pharmacy from the staff dropdown
5. Select the **Destination Pharmacy** from the department list
6. Click **Confirm Return** — a confirmation prompt will appear asking you to verify the return
7. Click **OK** to confirm

The system deducts the quantities from the ward's stock and credits them to the porter's stock record. A return bill is generated and the pharmacy staff can see it in their pending acceptance list.

> **Important:** Once you confirm the return, the ward's stock is immediately reduced. Ensure quantities are correct before confirming.

### Cancelling a Ward Return

You can cancel a return **only if the pharmacy has not yet accepted the items**. Once the pharmacy marks the return as accepted, cancellation is no longer possible.

Cancelling reverses the stock movement: the quantities are deducted from the porter's stock and restored to the ward's stock automatically.

1. After confirming the return, the **Return to Pharmacy** print-preview panel will be displayed
2. Click the **Cancel Return** button in the panel header
   - If the button is greyed out (disabled), either the pharmacy has already accepted the return, or it has already been cancelled
3. In the confirmation dialog, enter a reason for the cancellation in the comment box
4. Click **Yes** to confirm

The return bill is marked as cancelled, the porter's stock is reduced by the returned quantities, and the ward's stock is restored. Pharmacy staff will no longer see this return in their pending acceptance list.

> **Note:** The Cancel Return button is only visible immediately after settling the return, while you remain on the print-preview page. To cancel a return from a previous session, contact your pharmacy team.

## Understanding Messages

### Success Messages
- **"Return to pharmacy cancelled."**: The return has been cancelled and stock has been restored to the ward

### Error Messages
- **"This return has already been accepted by the pharmacy and can no longer be cancelled."**: The pharmacy team has already recorded acceptance of these items. The stock now belongs to the pharmacy and cannot be automatically reversed — contact the pharmacy to handle the correction manually.
- **"Cannot cancel: porter no longer holds enough stock of [item] batch [batch no] to reverse this return (need X, available Y)."**: The porter has already delivered part of the stock and it is no longer in their possession. The system cannot safely reverse the movement. Contact the pharmacy team to arrange a manual correction.
- **"Provide a comment to cancel the return."**: You must enter a reason before confirming the cancellation.
- **"No return bill found."**: The return bill is no longer in the current session. Navigate back to the return list to locate the bill.

## Best Practices

- Cancel the return immediately on the same screen if you confirmed it by mistake — navigate away from the print-preview and the cancel option will no longer be accessible in this session
- Verify quantities carefully before confirming the return, since the ward stock is reduced at that point
- If you need to cancel a return and can no longer access the cancel button, contact pharmacy staff before the porter reaches the pharmacy so they can reject the return on their end

## Troubleshooting

### The "Cancel Return" button is greyed out

**Cause:** One of the following:
- The pharmacy has already accepted the return (the most common cause)
- The return bill has already been cancelled

**Solution:** Check with pharmacy staff whether they have processed the acceptance. If they have, ask them whether a manual stock correction is appropriate.

### I submitted a return but used the wrong quantities

**Cause:** Incorrect quantities were entered before confirming.
**Solution:** Cancel the return immediately (while on the print-preview page), then create a new return with the correct quantities.

### The porter has already left with the medicines and I need to cancel

**Cause:** The return was confirmed and the porter has departed.
**Solution:** Contact the pharmacy to ask them to decline or cancel the acceptance on their end. Do not attempt to cancel in the system if the porter's stock has already been reduced.

## Permissions

The **Cancel Return** button is available to users who have been granted the **Inward Pharmacy Return Cancel** privilege. Contact your system administrator if you need this access.

## Related Features

- [Inward BHT Medicine Request](Inward-BHT-Medicine-Request) — Request medicines from pharmacy for a BHT patient
- [Inward Issue Cancellation](Inward-Issue-Cancellation) — Cancel a pharmacy issue (pharmacy side)
- [Pharmacy Inward Issue](Pharmacy-Inward-Issue) — Pharmacy-side workflows for inpatient medicines
- [Pharmacy Pack Transactions and Ward Stock](Pharmacy-Pack-Transactions-and-Ward-Stock) — How ward stock is managed

[Back to Pharmacy](Pharmacy)
