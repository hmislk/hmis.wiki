# Flat Rate Discount Scheme

## Overview

A flat rate discount scheme gives one discount rate that depends on a total of the bill. This page calls it the **range total**. The system finds the range that holds the range total. It then gives the rate of that range to every item that can have a discount. You set the ranges for each payment method.

An option sets what the range total is:

| **Discount Schemes - Flat Rate Range by Discountable Items Total** | Range total |
| --- | --- |
| No (default) | The gross total of the whole bill |
| Yes | The gross total of only the items that have **Discount Allowed** |

> **Note:** This option is available after your hospital's system is updated. Before the update, the system works as with **No**.

The scheme works at OPD billing and at pharmacy retail sale.

## When to Use

- You want a bigger discount for a bigger bill, or for a bigger value of items that can have a discount.
- You do not want to set a rate for each item, category or department.

## Before You Start

You need the privilege **Membership Schemes**.

## How to Use

### 1. Switch on the option

1. Click **Administration** → **Manage Institutions** → **Preferences** → **Application Options**.
2. In the table, type **Discount Schemes - Flat Rate Enabled** in the filter box of the **Key** column.
3. In the row, click the edit button ("Edit Option"). The **Edit Option** window opens.
4. In **Key Value**, select Yes (on).
5. Click **Save**.

The default is off. While it is off, all schemes work as before and the flat rate parts do not show.

### 2. Choose what picks the range

1. Stay in **Application Options**.
2. Filter the **Key** column for **Discount Schemes - Flat Rate Range by Discountable Items Total**.
3. Click the edit button ("Edit Option").
4. In **Key Value**, select No to use the whole bill. Select Yes to use only the items that have **Discount Allowed**.
5. Click **Save**.

The default is No. The option applies to all flat rate schemes.

If the option is not in the list after the update, make one bill with a flat rate scheme and a payment method. Do not settle it. Then open **Application Options** again.

### 3. Tick the scheme as Flat Rate

1. Click **Administration** → **Manage Pricing** → the **Manage Discount Schemes** tab → **Discount Schemes**.
2. Select a scheme, or click **Add** to make a new one.
3. On the **Main Details** tab, tick **Flat Rate**.
4. Click **Save**.
5. Select the scheme again in the list.

The section **Flat Rate Ranges of** (scheme name) shows below the scheme details.

### 4. Enter the ranges

Do these steps for each payment method of the scheme.

1. In **Payment Method**, select the payment method.
2. In **From (above)**, enter the lower limit.
3. In **To (empty: no limit)**, enter the upper limit. Leave it empty if there is no upper limit.
4. In **Discount %**, enter the rate.
5. Click **Add Range**.

The table shows the columns **Payment Method**, **From (above)**, **To (up to and including)**, **Discount %** and **Actions**. A range with no upper limit shows **No upper limit**.

- To change a range, click the edit button in **Actions**. Change the values. Click **Update Range**.
- To remove a range, click the remove button in **Actions**. Click OK to confirm.
- Click **Clear** to empty the entry fields.

A range covers a range total that is above **From (above)**, up to and including the upper limit. So the next range starts at the upper limit of the one before it.

Example of ranges for one scheme and the payment method Cash:

| From (above) | To | Discount % |
| --- | --- | --- |
| 0 | 1,000 | 0 |
| 1,000 | 3,000 | 2 |
| 3,000 | 5,000 | 3 |
| 5,000 | (empty) | 4 |

Rules:

- **From (above)** cannot be below 0.
- The upper limit must be above **From (above)**.
- **Discount %** must be from 0 to 100.
- A new range cannot overlap a saved range of the same scheme and payment method. The system shows a message and saves nothing.
- If no range of the payment method covers the range total, the bill gets no discount.
- If a payment method has no ranges, bills of that payment method get no discount.

### 5. Remove the Flat Rate tick

1. Remove the tick of **Flat Rate**.
2. Click **Save**.

The system removes all ranges of the scheme at the same time. You do not need to remove them one by one. If you tick **Flat Rate** again later, you must enter the ranges again.

## What Happens at the Bill

Bills in **OPD** billing (also OPD billing for the cashier) and pharmacy retail sale (also the cashier settle) use the flat rate when all of these are true:

- The option **Discount Schemes - Flat Rate Enabled** is on.
- The user selects a scheme that has **Flat Rate** ticked.
- A payment method is selected.

Then:

1. The system finds the range total.
   - Option **No**: it adds the gross value of all lines of the bill. This includes lines that cannot have a discount.
   - Option **Yes**: it adds the gross value of only the items that have **Discount Allowed**. All fees of such an item count, also doctor fees.
2. The system finds the range of the payment method that covers the range total.
3. The system gives the rate of that range to each line that can have a discount.
4. Lines that cannot have a discount get no discount. Doctor fees get no discount with both settings.

The bill is not split between ranges. One range gives one rate.

The rate is calculated again when the bill changes, when the payment method changes and when the cashier clicks Settle. The value at Settle is final.

### Worked example

Use the ranges above with the payment method Cash. The range above 3,000 and up to 5,000 gives 3%. The range above 5,000 gives 4%.

The bill has these lines:

| Line | Gross value | Can have a discount |
| --- | --- | --- |
| Item A | 2,500 | Yes |
| Item B | 1,500 | Yes |
| Item C | 2,000 | No |

The items with a discount total 4,000. The whole bill is 6,000.

| | Option **No** | Option **Yes** |
| --- | --- | --- |
| Range total | 6,000 | 4,000 |
| Rate | 4% | 3% |
| Item A discount | 100 | 75 |
| Item B discount | 60 | 45 |
| Item C discount | 0 | 0 |
| Total discount | **160** | **120** |
| Net total | 5,840 | 5,880 |

Doctor fees with option **Yes**: an item with **Discount Allowed** has a hospital fee of 3,000 and a doctor fee of 1,000. The range total is 4,000, so the rate is 3%. Only the hospital fee gets the discount: 3% of 3,000 = 90.

## Flat Rate Scheme and Item Based Scheme

| | Item based scheme | Flat rate scheme, option **No** | Flat rate scheme, option **Yes** |
| --- | --- | --- | --- |
| What gives the rate | The item, category, parent category, department, site or credit company | The gross total of the whole bill and the payment method | The gross total of the items with **Discount Allowed** and the payment method |
| Items without **Discount Allowed** | No discount | No discount, but their value counts for the range | No discount, and their value does not count for the range |
| Rates per line | Can be different | The same for all lines that can have a discount | The same for all lines that can have a discount |
| Tick **Flat Rate** | No | Yes | Yes |

A scheme with **Flat Rate** ticked does not use item, category, parent category, department, site and credit company rates. A scheme without the tick works as before. If **Discount Schemes - Flat Rate Enabled** is off, all schemes work as item based schemes.

## Minimum Bill Value to Qualify

**Minimum Bill Value to Qualify** is a field on the **Main Details** tab of the scheme. It is for OPD billing and pharmacy retail sale. It works for flat rate schemes and for item based schemes.

- If the gross total of the bill is less than this value, the bill gets no discount.
- If the field is empty or 0, there is no minimum.
- The same rule works at OPD billing and at pharmacy retail sale. The messages are the same.
- The minimum always uses the gross total of the whole bill. The option **Discount Schemes - Flat Rate Range by Discountable Items Total** does not change this.
- The system checks the minimum first. If the bill does not qualify, the flat rate is not used.
- When the cashier clicks Settle and the bill is below the minimum, the system removes the discount. It shows the message "The bill total is less than the minimum for the discount scheme. The discount is removed. New net total: (amount)."
- If the payment already entered no longer covers the new net total, the system does not settle the bill. It shows the warning "The bill total is less than the minimum for the discount scheme. The discount is removed. The new net total is (amount). Enter the payment again and click Settle." Enter the payment again and click **Settle**.

Example: the minimum is 500. A bill with a gross total of 400 gets no discount. A bill with a gross total of 500 qualifies.

## Understanding Messages

| Message | What to do |
| --- | --- |
| Range added. / Range updated. / Range removed. | The change is saved. |
| This range overlaps the saved range ... Nothing was saved. | Change the limits so that they do not overlap. |
| The From amount cannot be below 0. | Enter 0 or more. |
| The To amount must be above the From amount. Leave it empty for no upper limit. | Enter a higher To amount or leave it empty. |
| You cannot change Flat Rate ranges. Check your privilege and the application option. | Ask an administrator to give you the privilege or switch on the option. |
| The selected Discount Scheme changed. Check the ranges and try again. | Select the scheme again and repeat the action. |
| The bill total is less than the minimum for the discount scheme. The discount is removed. ... Enter the payment again and click Settle. | The bill is below **Minimum Bill Value to Qualify**. |

## Troubleshooting

- **The Flat Rate tick does not show.** Switch on the option **Discount Schemes - Flat Rate Enabled**. Check that you have the privilege **Membership Schemes**.
- **The ranges do not show.** Tick **Flat Rate**, click **Save**, then select the scheme again.
- **A bill gets no discount.** Check that the payment method has a range that covers the range total. If the option **Discount Schemes - Flat Rate Range by Discountable Items Total** is Yes, only items with **Discount Allowed** count. Check **Minimum Bill Value to Qualify**.

## Related Pages

- [Discount Schemes](Discount-Scheme)
- [OPD Discount Rules](Finance-OPD-Discount-Rules)
- [Payment Schemes](Finance-Payment-Schemes)
