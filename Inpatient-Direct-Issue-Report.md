# Inpatient Direct Issue Report

## Overview
The **Inpatient Direct Issue** report lists every item issued directly to an inpatient (BHT) through Direct Issue, including the discharge-medicine version. It groups the rows by department and by BHT, with totals for each BHT, each department and the whole report.

Returns and cancellations appear as negative rows, so a cancelled bill nets to zero.

## When to Use
- Check what a pharmacy or store issued to a BHT in a period.
- Reconcile direct issues, returns and cancellations for a department.
- Review the retail value (and cost value, if costing is on) of issues to inpatients.
- Export the data to Excel.

See also [Direct Issue to BHTs from Pharmacy](Direct-Issue-to-BHTs-from-Pharmacy), [Inpatient Issue Discharge Medicines](Inpatient-Issue-Discharge-Medicines) and [Direct Issue Return to Pharmacy](Direct-Issue-Return-to-Pharmacy).

## How to Use
1. Click **Reports** in the menu bar, then open **Inventory Reports** and click **3.1 Inpatient Direct Issue**. (You can also use the star next to the button to add it to your **Favorites** tab. See [Report Favorites](Report-Favorites).)
2. Set **From** and **To** (date and time).
3. Optionally choose an **Institution** (default **All Institutions**).
4. Optionally choose a **Site** (default **All Sites**).
5. Optionally choose a **Store/Department** (default **All Departments**). The list narrows to the institution and site you chose.
6. Optionally fill **BHT No**. Type at least 3 characters of the BHT, patient name or PHN, then pick the BHT from the list.
7. Optionally fill **Item**. Type at least 3 characters of the item name or code, then pick the item.
8. Click **Process**.
9. To save the result as a spreadsheet, click **Download**.

## Reading the Report
- Totals at the top: **Grand Qty:**, **Grand Retail Value:** and, when costing is on, **Grand Cost Value:**.
- Each department has a heading and a **<department> Total** line.
- Under each department, one table per BHT is titled "BHT: number - patient name". Columns: **Date**, **Bill No**, **Type**, **Item**, **Qty**, **Retail Value** and **Cost Value** (only when costing is on). The table footer shows the BHT total.
- Return and cancellation rows show negative quantity and value.

## Understanding Messages
- **No items**: no issues match your filters. Widen the dates or clear filters.

## Best Practices
- Filter by department and a short date range for faster results.
- Use the BHT filter to answer questions about a single patient.

## Troubleshooting
- **Button 3.1 Inpatient Direct Issue is missing**: you lack the privilege. Ask an administrator.
- **No Cost Value column**: costing is not enabled (see Configuration).
- **BHT or item list stays empty**: type at least 3 characters.
- **A cancelled bill still shows**: it should appear twice, as a positive and a negative row, netting to zero.

## Configuration (Admin)
- **Privilege**: go to **Administration**, open the staff user, click **Manage Privileges**, then **Reports** → **Inventory Reports** and tick **3.1 Inpatient Direct Issue**. Or grant it to a role (see [Assigning Privileges to a Role](Admin-Assigning-Privileges-to-a-Role)).
- **Cost Value**: shown only when the application option **Manage Costing** is enabled.

## FAQ
**Does it include discharge medicines?** Yes.

**Why are some values negative?** They are returns or cancellations.

**Are retail and cost both shown?** Retail always; cost only with **Manage Costing** on.
