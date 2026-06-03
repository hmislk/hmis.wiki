# Inpatient Document Upload

## Overview

The Inpatient Document Upload feature allows hospital staff to attach documents — such as consent forms, insurance pre-authorisation letters, and referral letters — directly to a patient's inpatient admission record. Uploaded files can be viewed, downloaded, and removed at any time during or after the admission.

## When to Use

Use this feature when you need to:

- Attach a signed consent form to a patient's admission record before surgery or a procedure
- Upload an insurance pre-authorisation or TPA approval document
- Store a referral letter from a GP or specialist alongside the admission
- Keep any other supporting document linked to a specific inpatient stay

## How to Use

### Accessing the Documents Page

1. Open the **Inpatient Dashboard** for the patient (search for the admission and click the patient's record)
2. In the **Clinical Data** panel, click the **Documents** button
3. The **Admission Documents** page will open, showing all documents already attached to this admission

### Uploading a New Document

1. On the **Admission Documents** page, locate the **Upload New Document** section at the bottom
2. Select the document type from the **Document Type** dropdown:
   - **Consent Form** — signed consent forms for procedures or treatment
   - **Insurance Document** — insurance cards, pre-auth letters, TPA approvals
   - **Referral Letter** — referral letters from GPs or specialists
   - **Other Document** — any document that does not fit the above categories
3. In the **Comments** field, enter any notes about the document (e.g. "Pre-auth for MRI – approved 2026-06-04")
4. Click **Choose File** and select the PDF or image file from your computer
   - Accepted formats: PDF, JPEG, JPG, PNG
   - Maximum file size: 10 MB
5. Click **Upload** to attach the document to the admission

> **Note:** The document is immediately linked to the current admission. You do not need to save separately.

### Viewing and Downloading a Document

1. In the documents list, find the document you want to view
2. Click the **Download** button (arrow-down icon) next to the document
3. The file will open in your browser or download to your computer depending on your browser settings
   - PDF files typically open directly in the browser for viewing and printing
   - Images open in the browser and can be saved or printed from there

### Removing a Document

1. In the documents list, find the document you want to remove
2. Click the **Remove** button (trash icon) next to the document
3. A confirmation prompt will appear — click **Yes** to confirm
4. The document is removed from the list

> **Important:** Removing a document cannot be undone from the user interface. If a document was removed in error, contact your system administrator.

## Understanding the Document List

Each row in the document list shows:

| Column | Description |
|---|---|
| **Type** | The document category (Consent Form, Insurance Document, etc.) |
| **File Name** | The original name of the uploaded file |
| **Comments** | Any notes entered at the time of upload |
| **Uploaded On** | Date and time the document was attached |
| **Uploaded By** | The staff member who uploaded the document |

## Understanding Messages

### Success Messages
- **"Document uploaded successfully"** — The file has been attached to the admission record
- **"Document removed"** — The document has been successfully deleted

### Error Messages
- **"File size exceeds 10 MB limit"** — The file is too large. Compress the PDF or scan the image at a lower resolution and try again
- **"File type not supported"** — Only PDF, JPEG, JPG, and PNG files are accepted. Convert the file to one of these formats before uploading
- **"Please select a document type"** — You must choose a category from the **Document Type** dropdown before uploading

## Best Practices

- Always select the correct document type so documents are easy to find later
- Add a meaningful comment, especially for insurance documents, to include the approval reference number or date
- Upload consent forms before the procedure begins, not after
- If a document has multiple pages, combine them into a single PDF before uploading rather than uploading separate image files

## Permissions

Access to the document upload page requires the **Inpatient Document Upload** privilege. If the **Documents** button is not visible on the inpatient dashboard, contact your system administrator to have this privilege assigned to your role.

## Troubleshooting

### The Documents button is not visible on the dashboard
**Cause:** Your user role does not have the **Inpatient Document Upload** privilege.
**Solution:** Ask your system administrator to assign this privilege to your role.

### The file upload fails with no error message
**Cause:** The file may be corrupted or in an unsupported format.
**Solution:** Try opening the file on your computer first to confirm it is not corrupted, then re-upload. If the problem continues, try converting to PDF and uploading again.

### A document I uploaded is not appearing in the list
**Cause:** The page may not have refreshed after upload.
**Solution:** Click the **Refresh** button or navigate away and return to the Documents page.

## Related Features

- [Inpatient Dashboard](Inpatient-Dashboard)
- [Edit Admission Details](Edit-Admission-Details)
- [Inpatient Forms](Inpatient-Forms)
