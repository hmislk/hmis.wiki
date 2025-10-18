The History view shows movements and balances for a single selected pharmaceutical item. The item name appears at the top.

Set the **From Date** and **To Date** to define the period. Click **View Detail** to refresh all sub-tabs. The same date range applies across every sub-tab.

Figures reflect transactions posted within the selected period. All quantities use the item’s base unit unless specified.

Navigation tabs segment the same item and date range by transaction type. Switching tabs does not change the item or dates.

The logged department transactions are listed by default. It can be configured to show all department transaction from configuration options.

The history is available *ONLY* for AMPs and AMPPs. It is *NOT* available for VMPs and VMPPs.

## Stock Tab

Shows the **current stock** of the selected item, expressed **in base units**.

**Department Level Stocks** lists one row per holding department. Columns: Department Name, Institution Name, Site Name, Stock Quantity.

**Institution Level Stocks** aggregates by institution. Columns: Institution Name, Total Stock Quantity.

**Site Level Stocks** aggregates by site. Columns: Site Name, Total Stock Quantity.

The **Total Stock** banner displays the grand total across all departments.
<img width="1821" height="353" alt="image" src="https://github.com/user-attachments/assets/e53d4a65-0b06-4881-b6b6-a3317452d6c9" />

# Sale Tab

Shows quantities sold and returned for the selected item, in base units, grouped by **Bill Type**. The **Quantity** column displays the signed total per bill type within the date range: sales appear as negative numbers (stock out), returns as positive numbers (stock in). The **Total** row is the net movement across all sale-related bills. Typical bill types include Pharmacy Retail Sale, Pre-Bill to Settle at Cashier, Retail Sale Return (Items Only), and Retail Sale Return (Items and Payments).


<img width="1821" height="353" alt="image" src="https://github.com/user-attachments/assets/a37b054e-cb13-44ab-be41-d31001e7c054" />


# BHT Issue Tab

Shows **issues to inpatients** for the selected item within the period.

Columns:
Department Name. **Qty** (units, issued as negative). **Value** (issue value for the quantity).

Grouping:
Rows are listed by department under the institution.
**Total** sums the department. **Total Institution** shows the institution-wide sum.

Interpretation:
Negative Qty indicates stock issued to inpatients. Values express the monetary amount for those issues.


<img width="1821" height="353" alt="image" src="https://github.com/user-attachments/assets/7d936030-1af5-4d06-8819-99aed51ef34e" />


# Transfer Issue Tab

Shows **inter-department stock issued out**, in base units.

Columns: **Transferred out department** and **Quantity**.
Quantities are negative to indicate stock leaving the source department.
**Total** is the net quantity transferred out within the date range.

<img width="1821" height="353" alt="image" src="https://github.com/user-attachments/assets/070d26cd-8789-4def-ace8-702727d2fed7" />

# Transfer Receive Tab

Shows **inter-department stock received**, in base units.

Columns: **Sent from** and **Quantity**.
Quantities are positive to indicate stock received into the current department.
**Total** is the net quantity received within the date range.


<img width="1821" height="353" alt="image" src="https://github.com/user-attachments/assets/fb015669-eec3-4568-a2b4-9e413023f826" />

# Consumption Tab

Shows **non-sale internal consumption** of the item, in base units.

Columns: **Consumed department** and **Quantity**.
Quantities are **positive** and represent stock used/consumed by the listed department.
**Total** is the sum of consumption within the date range.


<img width="1821" height="353" alt="image" src="https://github.com/user-attachments/assets/dcc6dbf9-77e0-4837-9dca-66dc6698d2f2" />

# GRN Tab

Lists posted **Goods Received Notes** for the selected item.

Columns: **GRN No**, **Department**, **Date**, **PO No**, **Supplier**, **Item**, **Qty**, **Free Qty**, **Unit Purchase Rate**, **Unit Cost Rate**, **Sale Rate**, **Value at Cost Rate**.

**Item** shows the purchased catalogue entry: **AMPP** entries are in packs; **AMP** entries are in units.
**Qty** is recorded in the purchased unit (packs for AMPP, units for AMP). **Free Qty** records free-of-charge quantities.
**Unit Purchase Rate** is the price per purchased unit. **Unit Cost Rate** is the cost per base unit after pack conversion.
**Value at Cost Rate** equals total base-unit quantity × Unit Cost Rate.

<img width="1385" height="267" alt="image" src="https://github.com/user-attachments/assets/b3fa239b-535d-413c-8038-691c83278a95" />

# Pending GRN Tab

Displays **Goods Received Notes (GRNs)** that have been **entered and saved** by the pharmacist but **not yet approved** by the authorised officer.

Columns: **PO Number**, **Department**, **GRN Date**, **Supplier**, **Item**, **Qty**, **Free Qty**, **Status**.

Items may appear as **AMP** (units) or **AMPP** (packs).
**Qty** and **Free Qty** show the quantities entered.
**Status** indicates the current workflow stage (*Saved* = pending finalization, *Finalized* = pending approval).
<img width="1385" height="267" alt="image" src="https://github.com/user-attachments/assets/3db0c98c-c4dc-47b6-9569-2be4b45524b2" />



# Pending POs
There are the finalised Purchase Orders (PO), usually by a pharmacist, to be approved by the accounting team. All quantities are listed in Units, not packs. 
<img width="1477" height="292" alt="image" src="https://github.com/user-attachments/assets/a367d4bb-0279-4ff4-9263-be1ece16fb45" />


# POs
These are approved Purchase orders. The quantities of items are listed as requested. In units of in packs. THe ordered qty, received qty, and remaining quantities are given in columns.
<img width="1821" height="269" alt="image" src="https://github.com/user-attachments/assets/c73f6500-947b-4be4-99d7-e21b903956d5" />

# GRNs
There are approved GRNs with PO and Return details
<img width="1821" height="336" alt="image" src="https://github.com/user-attachments/assets/3a75480e-2bc5-4eb6-9939-b0ad11b587c4" />
