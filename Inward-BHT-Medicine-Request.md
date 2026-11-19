# Inward BHT Medicine Request

**Video:** [Inpatient medicines 1: ward requests medicines for a BHT and prints the request](https://youtu.be/ycvi6gZ7AH4) (about 1.5 min). More videos are in the [Video Library](Video-Library).

## Overview

Ward staff use the BHT Medicine Request to ask the pharmacy to prepare and issue medicines for an admitted patient. The ward submits the request, and pharmacy staff review it and issue the medicines when ready. If the request was submitted in error — and the pharmacy has not yet acted on it — ward staff can cancel it.

## When to Use

Use this feature when:
- A doctor has prescribed medicines and the ward needs to request them from the pharmacy
- A previous request was submitted in error and needs to be cancelled before the pharmacy issues against it
- You want to review or reprint a previously submitted medicine request for a patient

## How to Use

### Submitting a New Medicine Request

1. Navigate to **Inpatient** → **Pharmacy** → **Request Medicines from Pharmacy**
2. Search for the patient using their **BHT number** or name
3. Select the patient — the admission details will load
4. In the **Drug Order** section, type the first few letters of the medicine name in the search box and select the correct item from the suggestions
5. Enter the **Quantity** required
6. Click **Add** to add the line to the request
7. Repeat steps 4–6 for each medicine needed
8. Click **Submit Request** to send it to the pharmacy

> **Note:** The request is visible to pharmacy staff immediately after you submit it.

### Viewing and Reprinting Existing Requests

1. Navigate to **Inpatient** → **Pharmacy** → **BHT Issue Requests**
2. Enter a date range in the **From Date** and **To Date** fields
3. Optionally enter a **Request No** or **BHT No** to narrow the search
4. Click **Search All**, **Search Not Issued**, or **Search Issued Only** depending on what you need:
   - **Search Not Issued** — shows requests the pharmacy has not yet acted on
   - **Search Issued Only** — shows requests where pharmacy has already issued medicines
   - **Search All** — shows all requests in the date range
5. Find the request in the list and click **View Request** to open it
6. Click **Reprint** to print the request slip

> **Note:** Once every requested item has been fully issued, the request is automatically marked **Completed** and a "Completed" tag appears on the View Request page. If a patient needs to be discharged before every item has been issued, ask pharmacy staff to force the request to Completed status using the **Mark as Complete** button on this same page — this requires a pharmacy privilege, so the button appears disabled for most ward users.

### Cancelling a Medicine Request

You can cancel a request **only if the pharmacy has not yet issued medicines against it**. Once pharmacy staff have issued, the request is locked and cannot be cancelled.

1. Navigate to **Inpatient** → **Pharmacy** → **BHT Issue Requests**
2. Search for the request (use **Search Not Issued** to find requests that are still cancellable)
3. Click **View Request** on the relevant row
4. On the request details page, click the **Cancel Request** button
   - If the button is greyed out (disabled), the pharmacy has already issued against this request and cancellation is not possible
5. In the confirmation dialog, enter a reason for the cancellation in the **Cancellation comment (required)** box. The box is always empty when the dialog opens; a comment typed for an earlier cancellation is never carried over.
6. Click **Yes** to confirm cancellation

![Cancel Request dialog with the required comment box](images/24517-bht-cancel-dialog-comment-required.png)

*The Cancel Request dialog. A reason must be typed before Yes will cancel the request.*

If the comment box is empty, or contains only spaces, the request is **not** cancelled and an error message asks for a comment.

The request will be marked as cancelled and you are returned to the request list. The cancellation details (who cancelled it and when) are displayed on the list page for audit purposes.

## Understanding Messages

### After Cancelling
No pop-up message is shown. You are returned to the request list, and the request is marked cancelled; the pharmacy will no longer see it in their pending issue list.

### Error Messages
- **"This request has already been issued from pharmacy and can no longer be cancelled."**: The pharmacy has already processed an issue against this request. To reverse the issue, contact the pharmacy to cancel the issue bill separately.
- **"Provide Comment To Cancel !"**: The comment box was empty or contained only spaces. Enter a reason in the comment box before confirming the cancellation.

## Best Practices

- Cancel requests as soon as you realise they were submitted in error — once the pharmacy starts preparing the medicines, cancellation is no longer possible
- Use **Search Not Issued** when looking for requests you may want to cancel, as it filters to only the requests still pending at the pharmacy
- Include a clear reason in the cancellation comment so pharmacy staff and auditors understand why the request was withdrawn

## Troubleshooting

### The "Cancel Request" button is greyed out
**Cause:** The pharmacy has already issued medicines against this request, or the request has already been cancelled.
**Solution:** Check the request details to see if an issued bill is linked. If the pharmacy issued in error, ask pharmacy staff to cancel their issue bill — the request will become cancellable again once that issue is cancelled.

### I cannot find the request in the list
**Cause:** The request may belong to a different pharmacy department. The list only shows requests directed to the pharmacy department of your current session.
**Solution:** Confirm which pharmacy department the request was sent to and ensure your session is set to that department.

## Permissions

The **Cancel Request** button is available to users who have been granted the **Inward Pharmacy Issue Request Cancel** privilege. Contact your system administrator if you need this access.

## Recent Fixes (July 2026)

- **Comments on IP pharmacy requests** — ward staff can now enter a comment on the BHT Issue Request, which prints on the settle receipt and shows consistently on the reprint page. Prescription-to-dispense request items are now filtered by VTM/ATM/VMP/AMP medicine type, and the from/to time calculation for inpatient medicine requests was completed. ([Issue #15381](https://github.com/hmislk/hmis/issues/15381), [PR #22043](https://github.com/hmislk/hmis/pull/22043))

## Related Features

- [Inward Issue print](Inward-Issue-print) — Print pharmacy issues against BHT requests
- [Inward Issue Reprint](Inward-Issue-Reprint) — Reprint previously printed issue slips
- [Inward Issue Cancellation](Inward-Issue-Cancellation) — Cancel an issue that pharmacy has already processed
- [Inward Ward Return to Pharmacy](Inward-Ward-Return-to-Pharmacy) — Return unused ward medicines back to the pharmacy
- [Pharmacy Inward Issue](Pharmacy-Inward-Issue) — Pharmacy-side view of BHT issue requests

[Back to Pharmacy](Pharmacy)
