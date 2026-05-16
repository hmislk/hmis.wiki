**Path:**

Main Menu → Administration → Manage Items / Services → Metadata tab

## Overview

Patient demographic reference lists (Religion, Blood Group, Civil Status, Occupation, Race) are managed by a system administrator through the **Manage Items / Services** administration page. These lists appear as dropdown options on the patient registration and edit form, and on the inpatient admission form.

Only users with the **AdminItems** privilege can access this area.

## Step-by-Step: How to Access

1. Click **Administration** in the main menu.
2. Click **Manage Items / Services**.
3. In the left panel, open the **Metadata** tab (click to expand if collapsed).
4. Click the button for the list you want to manage:

| Button | What it controls |
|---|---|
| **Religions** | Religion options on the patient form |
| **Blood Groups** | Blood group options (e.g. A+, B−, O+, AB+) |
| **Civil Statuses** | Civil status options (e.g. Single, Married, Widowed, Divorced) |
| **Occupations** | Occupation / employment options |
| **Races** | Race / ethnicity options |

The **Manage Clinical Entities** page opens, pre-filtered to that specific type.

## Adding a New Entry

1. Click the appropriate button from the Metadata tab (e.g. **Blood Groups**).
2. On the Manage Clinical Entities page, click **Add**.
3. Enter the **Name** (required) and **Code** (optional but recommended for reports).
4. The **Type** field is pre-filled — do not change it.
5. Click **Save**.

The new entry will immediately appear in the dropdown on the patient form.

## Editing an Entry

1. Select the entry from the list on the left side of the page.
2. Update the **Name** or **Code** in the detail panel on the right.
3. Click **Save**.

## Deleting an Entry

1. Select the entry from the list.
2. Click **Delete**.

Deleted entries are soft-deleted (marked as retired) and will no longer appear in patient forms. Existing patient records that already use the deleted entry are not affected.

---

> **Note for registration staff:** If a required option is not available in a dropdown on the patient registration page, please ask your system administrator (super user) to add it by following the steps above.

[Back to Administration Navigation Guide](https://github.com/hmislk/hmis/wiki/Administration-Navigation-Guide)
