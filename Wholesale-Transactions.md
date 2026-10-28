# Wholesale Transactions

Wholesale transactions sell medicines in bulk, for example to another pharmacy or an institution. They work like a retail sale, but items are charged at their **wholesale rate** instead of the retail rate.

**Path:** Pharmacy → **Wholesale Transactions** (needs the `PharmacyWholeSaleTransactionMenue` privilege)

| Menu item | What it does | Privilege |
|---|---|---|
| **Sale** | Create a wholesale sale bill | `PharmacyWholesaleSale` |
| **Search Sale Bill** | Find, view and reprint wholesale sale bills | `PharmacyWholesaleSearchSaleBill` |
| **Search Sale Bill to Pay** | Find wholesale bills that are waiting for payment at the cashier | `PharmacyWholesaleSearchSaleBillToPay` |
| **Search Sale Bill Items** | Search wholesale sales item by item | `PharmacyWholesaleSearchSaleBillItems` |
| **Return - Items Only** | Take back items without refunding money | `PharmacyWholesaleReturnItemsOnly` |
| **Return - Items and Payments** | Take back items and refund the payment | `PharmacyWholesaleWholeSaleAddToStock` |
| **Search Return Bill (Item)** | Find return bills by item | `PharmacySearchReturnBillItems` |
| **Add To Stock** | Put the stock of an unpaid bill back into stock | `PharmacyWholesaleWholeSaleAddToStock` |
| **Wholesale Purchase** | Record a direct purchase for wholesale stock | `PharmacyWholeSalePurchase` |

## Make a wholesale sale

1. Go to Pharmacy → Wholesale Transactions → **Sale**.
2. Select or add the customer (patient) using the name, phone number or NIC search, or **Add New Patient**.
3. Search for an item. The stock list shows each batch with its **Expiry**, **Stock** and wholesale **Rate**.
4. Enter the **Qty** and click **Add**. Repeat for each item. **Show Alternatives** lists substitutes for the selected item.
5. Apply a **Discount Scheme** if one applies.
6. Choose the payment method and enter the payment details. For cash, enter **Tendered** to see the **Balance**.
7. Click **Settle**, then **Print Bill**. Click **New Sale** to start the next bill.

The printer and paper format (POS paper, 5.5 inch paper or a custom format) are set under **Settings** on the sale page.

## Bills that are not paid: Add To Stock

If a bill was prepared for the customer to pay at the cashier and it was never paid, its items are still held. **Add To Stock** lists these unpaid bills (**Pharmacy Bills Not Paid**) for a date range. Select a bill and click **Add To Stock** to return its items to stock.

See [Add to Stock Bills Configuration](Add-to-Stock-Bills-Configuration) for the related settings.

## Wholesale rates

Each batch's wholesale rate is set when stock is received. To change it later, see [Wholesale Rate Adjustments](Wholesale-Rate-Adjustments).

## Related

- [Pharmacy Retail Sale](Pharmacy-Retail-Sale)
- [Wholesale Rate Adjustments](Wholesale-Rate-Adjustments)
- [Pharmacy](Pharmacy)
