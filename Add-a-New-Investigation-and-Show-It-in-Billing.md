# Add a New Investigation and Show It in Billing

## Overview

A new investigation needs three steps before billing staff can use it:

1. **Add** the investigation.
2. **Add the fees**.
3. **Map** the investigation to each billing department.

The system does not do step 3 for you, and it does not warn you when a step is missing. If you miss step 3, the investigation is saved, but a department that uses mapped items does not show it in billing.

## Before You Start

### Check for a duplicate

Look for the test in **Administration → Manage Lab Services → Manage Investigations → List Investigation**. Filter by name. Try a short part of the name, because the same test can have a longer name. Also check the **Institution**, because two laboratories can have the same test at different prices.

If the test is already there, do not add it again. Check its fees and its mapping.

### Have this information ready

- The name and the item code.
- The laboratory that does the test (your own laboratory or an outside laboratory).
- Each fee: the laboratory fee and the hospital fee.
- The list of departments that must bill the test.

### Privileges

| Menu | Privilege in the system |
|---|---|
| **Manage Lab Services** | `LabAdiministrator` |
| **Manage Items** | `AdminItems` |
| **Manage Pricing** | `AdminPrices` |

If you do not see a menu, ask your system administrator for the privilege. Privileges are given for each department.

## Step 1: Add the Investigation

1. Click **Administration** in the main menu.
2. Click **Manage Lab Services**.
3. Open the **Manage Investigations** tab on the left.
4. Click **Add Investigation**.
5. In the **Basic Details** tab, type the **Name**, **Printing Name** and **Item Code**.
6. Select the **Category**, **Sample** and **Container**.
7. Select the **Institution** and the **Department**. For a test that an outside laboratory does, select that laboratory.
8. Click **Save**.
9. Check that the message "Saved Successfully" appears.

For all the fields on this page, see [Add Investigation](Add-Investigation).

## Step 2: Add the Fees

1. Stay on the same investigation. Open the **Manage** tab.
2. Click **Manage Prices**.
3. Check that **Select Item** shows the correct investigation.
4. Click **Add New Fee**.
5. Type the **Fee Name** and select the **Fee Type**. See the table below.
6. Select the **Institution** and then the **Department** of that fee.
7. Type the **Fee**. Type the **Foreigner Fee** if it is different.
8. Click **Save**.
9. Do steps 4 to 8 again for each fee.
10. Check that **Total Fee** is the price that the patient must pay.

| Fee | Fee Type to select | Institution and Department to select |
|---|---|---|
| Hospital fee | **Hospital Fee** | Your hospital and your laboratory department |
| Outside laboratory fee | **Out Side Fee** | The outside laboratory |

> **Important:** The system lets you save an investigation with no fee. Its price is then 0. Always check **Total Fee** before you do step 3.

You can also open the fees later from **Administration → Manage Pricing**. See [Base Fees](Admin-Base-Fees).

## Step 3: Map the Investigation to the Billing Departments

1. Click **Administration** in the main menu.
2. Click **Manage Items**.
3. Open the **Item Mapping** tab on the left.
4. Click **Manage Department Item Mappings**.
5. In **Department**, type the name of the billing department and select it.
6. In the **All Items** table on the left, type the investigation name in the **Name** filter.
7. Check the **Institution** column, so that you select the correct item.
8. Tick the box of the investigation. You can tick more than one.
9. Click **Add Items to Department**. The message "All Added" appears.
10. Click **Fill Items Added For Department**.
11. Check that the investigation is in the **Items Mapped** table on the right.
12. Do steps 5 to 11 again for **each** department that must bill the investigation.

To find the correct departments, look at a similar investigation that billing already shows. Map the new one to the same departments.

If the new investigation is not in the **All Items** table, log out, log in again, and open the page again.

## Step 4: Check in Billing

1. Log in to one of the departments that you mapped.
2. Open the OPD bill page.
3. Click **Refresh** below the item list.
4. Search for the investigation.
5. Check that the price is correct.
6. Do not settle the bill. This is only a check.

Staff who already have the bill page open must also click **Refresh**. If the item is still not shown, they must log out and log in again.

## Checklist

- [ ] No duplicate of the test exists.
- [ ] The investigation is saved, with the correct institution and department.
- [ ] All fees are added, and **Total Fee** is correct and not 0.
- [ ] The investigation is mapped to every billing department.
- [ ] Billing shows the investigation with the correct price.

## Troubleshooting

| Problem | Likely cause | What to do |
|---|---|---|
| Billing does not show the investigation | It is not mapped to that department | Do step 3 for that department |
| One department shows it and another does not | It is mapped to only one of them | Do step 3 for the other department |
| It is mapped, but billing does not show it | The item list on the bill page is old | Click **Refresh**, or log out and log in again |
| It is shown with the price 0 | It has no fees | Do step 2. Do not bill it before that |
| The outside laboratory fee is in the wrong institution | A wrong **Institution** was selected for the fee | Delete that fee and add it again with the correct institution |
| The **Items Mapped** table does not show the new item | The table is not filled again | Click **Fill Items Added For Department** |

## Which Departments Need the Mapping

A department needs the mapping when its item listing is set to *Items Mapped to the Logged Department*. Other departments can list items in a different way. See [How OPD Item Listing Works](Admin-OPD-Item-Listing-Overview).

## Related Pages

- [Add Investigation](Add-Investigation)
- [List Investigations](List-Investigations)
- [Base Fees](Admin-Base-Fees)
- [Manage Department Item Mappings](Manage-Department-Item-Mappings)
- [How OPD Item Listing Works](Admin-OPD-Item-Listing-Overview)

[Back](Manage-Investigations)
