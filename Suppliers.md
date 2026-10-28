# Suppliers, Manufacturers and Importers

Pharmacy keeps three kinds of outside institutions:

| Kind | Used for |
|---|---|
| **Supplier** (dealer) | The company you buy from. Purchase orders, GRNs, supplier payments and supplier reports all use it. |
| **Manufacturer** | The company that makes a medicine. It is recorded on each AMP (brand). |
| **Importer** | The company that imports a medicine. It is recorded on each AMP. |

**Path:** Administration → **Pharmaceutical Management** → **Institutions** tab (needs the `PharmacyAdministration` privilege)

The tab has four buttons: **Manufacturers**, **Importers**, **Supplier** and **Item Suppliers**.

## Add or edit a supplier

1. Click **Supplier**.
2. Click **Add**, or pick an existing supplier from the list.
3. Fill in the details:
   - **Name** and **Code**. **Generate Code** creates a code for you.
   - **Address**, **Phone**, **Mobile No**, **Fax**, **Email**, **Website** and **Contact Person Name**.
   - **Bank Name**, **Branch Name**, **Account No** and **Payment Company Name**, used when paying the supplier.
   - **Legal Company** and **Institution Code**.
   - **QB Supplier Name**: the supplier's name in QuickBooks, when the accounting export is used.
   - **Status**: set a supplier you no longer buy from to **Inactive** instead of deleting it.
4. Click **Save**.

To add many suppliers at once, see [Upload Suppliers](Upload-Supplier).

## Manufacturers and importers

1. Click **Manufacturers** or **Importers**.
2. Click **Add** and enter the **Name**, **Code**, **Address** and **Phone**.
3. Click **Save**.

You then choose the manufacturer and importer on each AMP. General stores keeps its own manufacturer list: Administration → **Manage Store** → **Manufacturers**.

## Item suppliers: which supplier supplies which item

Link each item to the suppliers that supply it. Purchase order requests use these links: after you select the supplier, **Add supplier Items** brings in that supplier's items, and the reorder-level option adds only the supplier's items that are below their reorder level.

1. Click **Item Suppliers**.
2. **Select Supplier**.
3. Search for an **Item** and click **Add Item to Supplier**.
4. **List Items Supplied by the Supplier** shows the current list. Click **Remove** to take an item off it.

To review the links already entered, use the **Check Entered Data** tab → **Item Distributor** on the same page.

## Related

- [Supplier Management (Stores)](Stores-Supplier-Management)
- [Supplier Payments](Pharmacy-Procurement-Supplier-Payments)
- [Supplier Payment Management](Supplier-Payment-Management)
