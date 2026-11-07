# Receive Free Items Not on the Purchase Order (GRN)

## Overview

Suppliers sometimes include a free promotional item with a delivery that is a *different product* from anything you ordered — for example, your purchase order contains Tooth Brushes, and the supplier ships a carton of free Tooth Paste with it. This feature lets you add that free item directly on the Goods Receive (GRN) screen, so it enters your stock with its own batch and a selling price, while nothing is added to the amount payable to the supplier.

## When to Use

Use **Add Free Item (not in PO)** when:

- The supplier's delivery includes a free item that does **not** appear on the purchase order
- The free item should be sold, so it needs a retail price and a batch with an expiry date
- The supplier invoice value must stay unchanged — the free item costs the hospital nothing

> **Note:** If the supplier gives extra free units of an item that is *already on the purchase order*, simply enter that amount in the **Received Free Qty** column of the ordered line. This feature is only for free items that are a different product.

## How to Use

### Accessing the Feature

1. Navigate to **Pharmacy** → **Procurement** → **GRN** tab → **Create GRN from PO** (approved POs ready for GRN)
2. Find the purchase order for the delivery and click **Create GRN**
3. The Goods Receive with Save/Approve screen opens, listing the ordered items

If the feature is enabled (see [Configuration](#configuration-admin)), an **Add Free Item (not in PO)** panel appears below the item list.

![Add Free Item panel on the GRN screen](images/22120_01_grn_page_add_free_item_panel.png)

### Adding the Free Item

1. In the **Add Free Item (not in PO)** panel, type at least 3 letters of the item name in the **Item** box
2. Select the item from the suggestion list
3. Click **Add Free Item**
4. A new line appears at the bottom of the item list with the message *"Free item added. Enter the received free quantity."*

### Completing the Free Item Line

On the new line:

1. Enter the number of free units received in **Received Free Qty**
2. Check the **Retail Rate** — it is pre-filled from the item's last known selling price; adjust it if needed
3. Enter the **Purchase Rate** if you know it. It is not required, but without it the line has a free value of zero in reports. If you leave it at 0, **Finalize** shows a reminder naming the item and still goes ahead
4. Enter the **Batch No** and **Date Of Expiry** — these are required, just like ordered items

The following columns are locked on a free item line, because nothing is payable for it:

- **Receiving Qty** — always 0
- **Discount Rate** — always 0

A purchase rate on a free item only sets its value. The **Line Net Total** of the free item stays 0.00, so the bill's **Net Total** and the **Invoice Total** you enter remain exactly the supplier's invoice value.

![GRN with a free Toothpick pack line — quantity locked at zero, retail rate editable](images/22120_02_grn_saved_with_free_line.png)

### Saving and Approving

Continue the GRN exactly as usual:

1. Fill in **Invoice No**, **Invoice Date**, and **Invoice Total** (the supplier's invoice value — the free item adds nothing to it)
2. Click **Save**, then **Finalize**
3. Approve the GRN from **To Approve GRNs** as normal

On approval the free item enters stock with its own batch: the stock quantity increases by the free quantity, the batch cost rate is zero, the batch purchase rate is the rate you entered, and the item can be sold at the retail rate you entered.

![Approved GRN including the free item](images/22120_03_grn_approved_free_line.png)

## Understanding Messages

- **"Free item added. Enter the received free quantity."** — The line was added successfully; type the free quantity in the new row.
- **"Please select an item"** — Click **Add Free Item** only after picking an item from the suggestion list.
- **"Adding free items not in the purchase order is not enabled."** — The feature is switched off; ask your administrator to enable it (see Configuration below).
- **"Please Fill Batch deatail and Sale Price to All Item"** — Every line that receives stock, including free item lines, needs a batch number and expiry date before finalizing.
- **"Cannot duplicate an ad-hoc free item line"** — The duplicate (＋) row action is not available for free item lines; add another free item from the panel instead.

## Best Practices

- **Tip:** Verify the pre-filled retail rate before approving — it comes from the item's most recent batch and may be out of date for promotional stock.
- **Tip:** Use a batch number that identifies the stock as a free issue (for example, adding `-FREE` to the supplier's batch) so it is easy to recognise in stock reports later.
- Add the free item on the same GRN as the delivery it arrived with, so the goods receive record matches the physical delivery.

## Troubleshooting

### The Add Free Item panel does not appear

**Symptoms:** The GRN screen looks the same as before, with no panel below the item list.
**Cause:** The feature is disabled, which is the default.
**Solution:** Ask an administrator to enable the option **GRN - Allow Free Items Not in Purchase Order** (see Configuration below), then reload the GRN screen.

### The free quantity or batch will not accept input on ordered lines

**Symptoms:** Fields are locked on the free item line.
**Cause:** Only **Received Free Qty**, **Purchase Rate**, **Retail Rate**, **Wholesale Rate**, **Date Of Expiry**, **Batch No**, and **Comments** are editable on a free item line — **Receiving Qty** and **Discount Rate** are intentionally locked at zero. **Purchase Rate** is also locked if **Allow Editing the Purchase Rate during Goods Receipt** is turned off.
**Solution:** This is expected. If you need to receive *purchased* units of the same item, it must be ordered on a purchase order.

## Configuration (Admin)

The feature is controlled by a single application option, **disabled by default**:

| Option Key | Type | Default |
|---|---|---|
| GRN - Allow Free Items Not in Purchase Order | Boolean | No |

To enable it:

1. Navigate to **Administration** → **Manage Institutions** → **Preferences** → **Application Options**
2. Click **List Application Options** and filter the **Key** column by `Free Items Not in`
3. Click **Edit Option**, switch the value to **On**, and click **Save**

![Enabling the option in Manage Application Options](images/22120_00_config_option_dialog.png)

> **Note:** The option takes effect immediately — no restart is needed. When it is off, the GRN screen behaves exactly as before.

## FAQ

**Q: Does the free item change what we owe the supplier?**
A: No. Even with a purchase rate entered, the free item line does not change the GRN net total, the invoice total, or the supplier payable.

**Q: Can I add more than one free item to a GRN?**
A: Yes. Repeat the Add Free Item steps for each different free product.

**Q: The supplier gave free units of an item that IS on the purchase order. Should I use this feature?**
A: No — enter those units in the **Received Free Qty** column of that item's ordered line instead.

**Q: How is the free stock valued?**
A: The batch is created with a zero cost rate and the retail rate you entered. If you entered a purchase rate, the batch and the free-item reports use it, so the Free Value is the free quantity multiplied by that rate. With no purchase rate, the Free Value is zero.

**Q: Which GRN screen supports this?**
A: The costing-based Goods Receive with Save/Approve screen (used when costing management is on). The classic non-costing GRN screen does not have this panel.

## Related Features

- [Add To Stock](Add-To-Stock)
- [Add to Stock Bills Configuration](Add-to-Stock-Bills-Configuration)
