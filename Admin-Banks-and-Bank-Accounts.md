# Banks and Bank Accounts

## Overview

Banks and bank accounts are maintained in HMIS as master data. They are used when configuring institutions (linking an institution to its bank account for cheque printing and payment tracking) and when recording financial transactions that reference specific accounts.

## When to Use

- Adding a new bank to the master list before it can be linked to an institution
- Adding bank branches and accounts for payment or cheque configuration

## Navigating to Bank Management

The bank management screen is accessible from the administration index:

1. Click **Administration** → **Manage Institutions**
2. Select **Banks** from the management index

> **Required privilege:** AdminInstitutions

## Managing Banks

### Adding a Bank

1. Click **Add New** in the bank list panel — a blank detail form will appear on the right
2. Enter the **Name** of the bank in the Name field
3. Click **Save**
4. A **"Saved Successfully"** message confirms the bank has been added and it will appear in the list immediately

> **Important:** The Name field is mandatory. If you click **Save** without entering a name, the system will show **"Bank name is required."** and the record will not be saved.

### Editing a Bank

1. Select the bank from the list on the left — its details appear on the right
2. Update the **Name** field as needed
3. Click **Save**

### Deleting a Bank

1. Select the bank from the list
2. Click **Delete** (confirmation required)

> **Note:** Only delete banks that have never been linked to an institution or bank account.

## Bank Accounts

Bank accounts are managed separately from banks. They are linked to a specific bank (and optionally a branch) and can be associated with an institution for cheque printing.

### Bank Account Fields

- **Account Name** — the account holder name
- **Account Number** — the bank account number
- **Bank Branch** — the branch this account is held at

To manage bank accounts, navigate to the **Bank Accounts** section in the institutions management index.

## Banking Branches

Branches of a bank can be added separately. An institution can be linked to a specific branch (not just the bank) for precise identification on cheques and payment documents.

Navigate to **Banking Branches** in the institutions management index to add or edit branches.

## Understanding Messages

| Message | Meaning |
|---|---|
| **"Saved Successfully"** | The bank record was created or updated. |
| **"Bank name is required."** | You clicked Save without entering a name. Enter a name and try again. |
| **"Deleted Successfully"** | The selected bank has been removed from the list. |

## Related Features

- [Creating and Managing Institutions](Admin-Creating-and-Managing-Institutions)
- [Organisation Hierarchy Overview](Admin-Organisation-Hierarchy-Overview)
