# Pharmacy Bill Search

Use these screens to find any pharmacy bill raised in your department: GRNs, direct purchases, purchase orders, transfers, issues, sales, adjustments, disposals, inpatient medicine issues and more.

There are three ways to search:

| Screen | Menu path | Use it to |
|---|---|---|
| Pharmacy Bill Search by Bill Type | Pharmacy → Pharmacy Bill Search by Bill Type | List bills of one bill type (for example all GRNs). Also finds older bills that were saved before detailed bill types existed. |
| Pharmacy Bill Search by Bill Type Atomic | Pharmacy → Pharmacy Bill Search by Bill Type Atomic | List bills of one exact kind (for example only **cancelled** GRNs, or only **inpatient direct issues**). |
| Pharmacy Bill Search by Item | Pharmacy Analytics → Procurement Reports → Pharmacy Bill Search by Item | List bills of one exact kind **that contain a particular item** (for example every GRN that received a given medicine). |

All three show bills of the department you are logged in to.

## Searching

The filters sit in one row at the top of the screen:

1. **From Date / To Date** – the period in which the bill was created.
2. **Bill Type** – the kind of bill to list. You can type in the box to filter the list.
3. **Item** (Search by Item only) – type at least 3 letters of the item name and pick the item.
4. **Item Name / Item Code** (Search by Bill Type Atomic only) – optional. Type any part of an item's name or code to list only bills that contain a matching item. A pack also matches on the name or code of its medicine.
5. **List Count** – the maximum number of bills to bring back (newest first).
6. Click **Search** (or press Enter).

### Item name suggestions (Search by Bill Type Atomic)

When the option **Pharmacy Bill Search by Bill Type Atomic - Suggest Item Names** is switched on, typing at least 4 letters in **Item Name** shows up to 20 matching medicine and pack names. The letters can be anywhere in the name. Pick a name to search for that item, or ignore the list and search with the letters you typed.

![Item Name suggestions after typing "para"](images/24635-item-name-suggestions.png)

*Item Name suggestions: every medicine or pack whose name contains "para".*

The option is off by default, so Item Name stays a plain text box. An administrator can switch it on at *Administration → Manage Institutions → Preferences → Application Options*: search for the option, click **Edit Option**, switch it on and click **Save**.

![Pharmacy Bill Search by Item – GRNs that contain the selected item](images/24250-bill-search-by-item.png)

*Pharmacy Bill Search by Item: every GRN in the period that contains the selected item, shown in the same GRN table as the other bill searches (bill details blurred).*

Inpatient medicine **request** bills can be listed by their own kind too: *Issue of Medicines for Request for Inpatients*, *Cancel Issue of Medicines for Request for Inpatients*, *Returning Medicines on Request for Inpatients*, and the ward receive / return-to-pharmacy kinds.

![Pharmacy Bill Search by Bill Type Atomic listing cancelled request issues](images/24694-atomic-search-request-cancellations.png)

*Bill type "Cancel Issue of Medicines for Request for Inpatients": each cancelled issue against a ward request is listed (bill details blurred).*

## The results table

Each bill type has its own table with the columns that matter for it (for example GRN No, PO No, Invoice No and Dealer for GRNs). Bill types without a special table use a common table showing bill number, type, date, from / to department or institution, patient and BHT (for inpatient issues), billed by, net value and status.

In every table you can:

* Filter a column by typing in the box under its heading, or sort by clicking the heading.
* Change the number of rows per page (25, 50, 100 or 200) at the bottom.
* Click **Download** to export the table to Excel.
* Click the eye button to open the bill.

## Opening the Search by Item report

The report is on the **Pharmacy Analytics** page, under **Procurement Reports**. Click the star next to it to add it to your **⭐ Favorites** tab.

![Pharmacy Bill Search by Item pinned on the Pharmacy Analytics Favorites tab](images/24250-analytics-favorites.png)

*Pharmacy Analytics with "Pharmacy Bill Search by Item" added to Favorites.*

### Who can see it

* The user needs the **Pharmacy Bill Search by Item** privilege (Privileges for All Sections → Pharmacy Analytics Reports → Procurement Reports).
* An administrator can hide the button for the whole system with the configuration option **Pharmacy Analytics - Show Pharmacy Bill Search by Item** (on by default).
