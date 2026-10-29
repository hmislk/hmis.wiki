# Ordering Requirement Report

**Path:** Pharmacy → Pharmacy Analytics → **Ordering** tab → **Ordering Requirement Report**

## Overview

A read-only report that answers a single question for a pharmacy buyer: **what do I need to order, and how much?**

For every item in the selected scope it works out how fast the item is being consumed, how long the stock on hand will last, how much stock you should be holding, and therefore how much to order — with an estimated cost and a plain recommendation.

The report does not create purchase orders. Raise the order through the normal [Purchase Orders](Pharmacy-Procurement-Purchase-Orders) flow once you have decided what to buy.

![Ordering tab in Pharmacy Analytics](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/22466-ordering-tab.png)

## Columns

| Column | Meaning |
|---|---|
| **Drug Name** | The item |
| **Current Balance** | Stock on hand right now, in the selected scope |
| **Consumption (Period)** | How much actually left stock over the window you selected — the raw quantity, not a rate |
| **Avg Monthly Consumption** | The same consumption expressed as a monthly rate, so windows of different lengths can be compared |
| **Stock Cover (Months)** | How many months the current balance will last at that rate. Shows `-` when there was no consumption in the window, because the figure is undefined rather than infinite |
| **Target Stock** | How much you should be holding — average monthly consumption × target cover |
| **Qty to Order** | Target Stock − Current Balance, never below zero |
| **Est. Cost (Rs.)** | Qty to Order × the most recent purchase rate for that item in the selected scope |
| **Decision** | Urgent Order / Order / No Order |
| **Last Supplier** | Who the item was most recently purchased from |

Three tiles above the table summarise the run: how many items are **Urgent Order**, how many are **Order**, and the **total estimated cost** of everything the report says to buy.

## How the figures are worked out

```
Consumption (Period)    = everything that left stock in the window, net of returns
Avg Monthly Consumption = Consumption (Period) ÷ days in the window × 30.4375
Stock Cover             = Current Balance ÷ Avg Monthly Consumption
Target Stock            = Avg Monthly Consumption × Target Stock Cover
Qty to Order            = Target Stock − Current Balance   (never below zero)
Estimated Cost          = Qty to Order × last purchase rate
```

`30.4375` is the average length of a month (365.25 ÷ 12), so a window of any length converts to a comparable monthly figure.

**Consumption is already net of returns.** Cancellations and returns are counted alongside the issues they reverse, so an item that was dispensed and then returned does not inflate its own demand.

**Consumption means stock actually leaving the department** — retail sales, inpatient and theatre issues, transfers issued to other departments, and disposals. Goods received, purchases, transfers received and stock-taking adjustments change your balance but are **not** demand, so they never affect the average, the target or the quantity to order.

## Decision

| Decision | When |
|---|---|
| **Urgent Order** | Stock Cover is below the *Urgent Below* threshold |
| **Order** | Stock Cover is below the *Target Stock Cover* but above the urgent threshold |
| **No Order** | Stock Cover already meets or exceeds the target |

An item with no consumption in the window is **No Order** — there is no evidence it is needed.

## Filters

![Report filters and inputs](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/22466-filters.png)

**Scope** — Institution, Site and Department, plus Category, Dosage Form and Department Types. These behave exactly as they do on the [Batch Stock](Pharmacy-Analytics) report.

**Window and thresholds:**

| Input | Purpose |
|---|---|
| **Consumption Window (Months)** | How far back to measure demand. Changing this moves the **From** date relative to **To** |
| **From** / **To** | The exact window. Set these directly if you want a specific period rather than a round number of months |
| **Target Stock Cover (Months)** | How many months of stock you want to hold. Drives Target Stock and the Order threshold |
| **Urgent Below (Months)** | Cover below this many months is flagged **Urgent Order** |

The three numeric inputs start from values an administrator sets once (see [Configuration](#configuration)); you can change them for a single run without affecting anyone else.

> **Pick a department.** The report is designed to be run for one department at a time, because that is the unit you order for. If you leave Department as *All*, transfers between departments inside the scope are counted as consumption, which inflates demand — the report shows a notice on screen when this applies.

## Which items appear

An item is listed if it **currently holds stock** in the selected scope **or** had any movement during the window.

The second half matters: it surfaces items sitting at zero today that were selling well recently. Those are exactly the items you most need to order, and a report showing only current stock would hide them.

## Running the report

1. Choose the Institution, Site and **Department** you are ordering for.
2. Narrow by Category, Dosage Form or Department Type if you want.
3. Set the consumption window, or the From/To dates directly.
4. Adjust Target Stock Cover and Urgent Below if this run needs different thresholds.
5. Click **Process**.

![Report results](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/22466-results.png)

Sort by any column, filter by Drug Name or Decision, and export the whole result with **Excel** or **PDF**. The exports carry the active filters in the header so a saved copy stays self-explanatory.

## Reading the report sensibly

**A dash in Stock Cover** means the item did not move at all in the window. It is not a fault — there is simply nothing to base a cover figure on.

**Estimated Cost of zero on an item you do need to order** means no purchase of that item was recorded in the selected scope during the window, so no rate is available to price it. A small marker appears next to the cell. Widen the window or check the item's purchase history.

**A very high Stock Cover** points at overstock or a lapsed item — worth reviewing even though the report says No Order.

**A blank Last Supplier** means no purchase of that item has ever been recorded, so there is no supplier to name. It is not restricted to your selected window: the column shows who you last bought from even if that purchase was long before the period you are looking at, because that is who you would most likely order from again.

**If a warning appears** saying some stock movements could not be classified, the figures may understate movement. Report it rather than working around it.

## Configuration

Administrators can set the starting values for every user under Administration → Manage Institutions → Preferences → Application Options:

| Option | Default |
|---|---|
| `Pharmacy Ordering - Default Consumption Window Months` | 3 |
| `Pharmacy Ordering - Default Target Cover Months` | 3 |
| `Pharmacy Ordering - Urgent Order Threshold Months` | 1 |

Visibility of the tab and the report is controlled by:

| Option | Default |
|---|---|
| `Pharmacy Analytics - Show Pharmacy Analytics Ordering Tab` | On |
| `Pharmacy Analytics - Show Ordering Requirement Report` | On |

## Related

- [Pharmacy Analytics](Pharmacy-Analytics) — full report index
- [Pharmacy Ordering](Pharmacy-Ordering) — purchase order workflows
- [Slow / Fast / Non Movement Report](Pharmacy-Slow-Fast-Non-Movement-Report) — ranking items by movement
- [Managing Expiring Items in Pharmacy Inventory](Managing-Expiring-Items-in-Pharmacy-Inventory)

[Back](https://github.com/hmislk/hmis/wiki/Pharmacy-Analytics)
