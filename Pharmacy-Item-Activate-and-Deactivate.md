# Pharmacy Item: Activate and Deactivate

## Overview

You can switch a pharmacy item off without deleting it. An item that is switched off is **inactive**. You can switch it on again at any time. This works for AMPs (Actual Medicinal Products) and AMPPs (Actual Medicinal Product Packs).

## When to Use

Use this function when you stop using an item for a time. Examples:
- A supplier stops the item for some months.
- You want to stop buying the item, but you still have stock to sell or issue.

Do not use it to remove a wrong item. For that, use **Retire Selected** (see "Inactive and Retired").

## Who Can Use It

1. The **Administration** menu shows for users with the Admin privilege.
2. The **Pharmaceutical Management** item shows for users with the Pharmacy Administration privilege.

The Activate and Deactivate button has no extra privilege check. Any user who can open the page can use it.

## How to Use

### Open the Page

1. Click **Administration** in the main menu.
2. Click **Pharmaceutical Management**.
3. Open the **Pharmacy Item Management** section on the left.
4. Click **AMPs** or **AMPPs**.

### Deactivate an Item

1. In **Search & Select AMP**, type at least 2 letters of the name, code or barcode.
2. Click the item in the list. A green **ACTIVE** badge shows next to it.
3. Click **Deactivate**.
4. Read the question: "Are you sure you want to DEACTIVATE this AMP: (item name)?"
5. Click **Yes** to confirm.
6. The message "AMP Deactivated Successfully" appears.

For an AMPP, the question and message say "AMPP".

### Activate an Item Again

1. Click **Inactive** in the **Filter** row. The page shows only inactive items.
2. Find the item and click it. A red **INACTIVE** badge shows.
3. Click **Activate**.
4. Click **Yes** to confirm.
5. The message "AMP Activated Successfully" appears.

### See Inactive Items

1. Click one of the **Filter** buttons: **Active**, **Inactive**, **Retired** (AMP page only) or **All**.
2. The line **Currently showing** tells you which filter is on.
3. Click **All AMPs List** to see a full list. The **Status** column shows Active or Inactive. You can download the list.

## What Inactive Means

- The item stays in the system. Nothing is deleted.
- The page keeps a record of each change in the **Audit History** of the AMP.
- **Inactive** and **Retired** are two separate settings. Activate and Deactivate never changes the retired setting.

### Where an inactive item shows

- **Buying screens:** An inactive item does not show when you make a Purchase Order or a Direct Purchase. You cannot buy an item that you switched off.
- **Screens that list stock:** An inactive item still shows where the screen lists stock. Examples are sale, issue and transfer. You can sell or issue the stock that you still have.
- **Old records:** Old bills, stock and reports keep the item.

Some screens do not follow these rules yet. We will update them in a coming release. Until then, an inactive item can show in other item search lists.

## Inactive and Retired

| | Inactive | Retired |
|---|---|---|
| Button | Deactivate | Retire Selected |
| Reason needed | No | Yes |
| Switch back | Activate | Un-retire Selected |
| Who can reverse | Any user on the page | Users with the Pharmacy Item Un-retire privilege |

The **Activate** and **Deactivate** button is off for a retired AMP. Un-retire the AMP first.

## Understanding Messages

- **"AMP Deactivated Successfully"**: The item is now inactive.
- **"AMP Activated Successfully"**: The item is active again.
- **"AMPP Deactivated Successfully"** and **"AMPP Activated Successfully"**: The same for an AMPP.
- **"No AMP selected"**: Select an item before you click the button.
- **"Please select an AMPP to change status"**: Select an AMPP first.

## Notes

- The button is off while you edit an item, and when no item is selected.
- The AMP page has four filters: Active, Inactive, Retired and All. The AMPP page has three: Active, Inactive and All.
- The search box on the AMP page shows only items that match the filter you chose.
- Activate and Deactivate is on the AMP and AMPP pages. This page does not cover other item types.
