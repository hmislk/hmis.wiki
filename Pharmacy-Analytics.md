* Summary Reports 
> * Pharmacy Income Reports 
> * Daily stock balance 
> * Bill Types

* Financial Reports 
> * Cash In/Out Report
> * Cashier Report
> * Cashier Summary
> * All Cashier Report
> * All Cashier Summary
> * Cashier Detailed Report by Department
> * Pharmacy Sale Summary
> * Pharmacy Sale Summary Date
> * All Department Sale Summary
> * Sale Summary - By Bill Type
> * Sale Summary - By Payment Method
> * Sale Summary - By Payment Method (By Bill)

* Stock Reports 
> * Stock Report by Batch
> * Expiring Stock Report by Batch
> * Stock Report by Expiry
> * Suppliers Expiring Stocks
> * Stock Report by Item
> * Stock Report by Product
> * Stock Report of Single Product
> * Supplier Stock Report
> * Suppliers Stock Summary
> * Category Stock Report
> * Category Stock Summary
> * All Staff Stock
> * Stock History
> * Before Stock Taking Report
> * After Stock Taking Report
> * Stock Taking Report(New)
> * Stock With Movement

* Item Reports
> * Bin Card
> * Items (AMP) List
> * Medicine (VTM,ATM,VMP,AMP,VMPP & AMPP) List
> * Single Items Summary
> * All Items Summary
> * Items Without Distributor
> * Items With Suppliers and Prices
> * Items With Distributor
> * Items With Multiple Distributor(Items Only)
> * Item With Multiple Distributor
> * ROL & ROQ Management
> * Reorder Analysis
> * [Movement Report Stock By Date](https://github.com/hmislk/hmis/wiki/Movement-Report-Stock-By-Date)
> * Movement Report Stock By Date - By Batch
> * Pharmacy All Report

* Ordering
> * [Ordering Requirement Report](https://github.com/hmislk/hmis/wiki/Ordering-Requirement-Report)

* Retail Sale Reports 
> * Sale Report
> * Prescription Report
> * Institution Item Movement
> * Fast Moving
> * Slow Moving
> * Non Moving
> * [Referring Doctor Wise Sale Report](https://github.com/hmislk/hmis/wiki/Pharmacy-Referring-Doctor-Wise-Sale-Report)
> * Prescription Summary (Legacy)
> * [Prescription List](https://github.com/hmislk/hmis/wiki/Pharmacy-Prescription-List)
> * List of Pharmacy Bills
> * Retail Sale Bill List
> * Sale Detail - By Bill
> * Sale Detail - By Bill Items
> * Sale Detail - By Discount Scheme
> * Sale Summary By Discount Scheme Summary
> * Sale Detail - By Payment Method
> * Pharmacy Sale Report

* Wholesale reports 
> * Pharmacy Wholesale report 
> * Pharmacy wholesale credit bills 

* Inpatient Reports
> * BHT Issue - By Bill
> * BHT Issue - By Bill Item
> * BHT Issue - By Item
> * BHT Issue - Staff
> * BHT Issue With Margin Report

* Procurement Reports
> * Department Stock By Batch
> * [Purchase Order Status](Purchase-Order-Status-Report)
> * Department Stock By Batch to Upload
> * Item - wise Purchase/Good Receive
> * Purcharse Bill with Supplier
> * Pharmacy GRN Report
> * Pharmacy GRN and purchase Report
> * [Pharmacy Bill Search by Item](Pharmacy-Bill-Search)
> * [Free Items Received (GRN / Direct Purchase)](Free-Items-Received-Report)
> * GRN Summary
> * GRN Summary By Supplier
> * GRN Bill Item Report
> * GRN Registry
> * GRN Return List
> * Purchase Order Summary
> * Purchase Bills by Department
> * Purchase Summary By Supplier
> * Purchase Summary (Credit / Cash )
> * Purchase & GRN Summary (Credit / Cash )
> * Purchase Summary By Supplier (Credit / Cash)
> * Purchase Bill Item
> * GRN Payment Summary
> * GRN Payment Summary By Supplier
> * Pharmacy Return Without Traising
> * Procurement Bill Item List

* Disbursement Reports
> * Transfer Issue By Bill Item
> * Transfer Receive By Bill Item
> * Transfer Issue by Bill
> * Transfer Receive by Bill
> * Transfer Issue by Bill(Summary)
> * Transfer Receive by Bill(Summary)
> * Report Transfer Issued not Recieved
> * Staff Stock Report
> * Transfer Report Summart
> * Transfer Issue Summary Report By Date
> * Transfer Receive Vs BHT Issue Quntity Totals By Item

#### Cancelled receives in the Transfer Receive reports

**Pharmacy → Disbursement → Reports → Transfer Reports → Disbursement Reports → Transfer Receive By Bill Item / Transfer Receive by Bill / Transfer Receive Summary**

When a transfer receive is cancelled, the reports deduct it:

* **Transfer Receive By Bill Item**: the cancellation is its own row (cancellation bill number). Its Quantity, Retail Value, Purchase Value and Transfer Value are shown as minus. Rates stay positive.
* **Transfer Receive by Bill**: the cancellation is its own row with Purchase Value and Sale Value shown as minus.
* **Transfer Receive Summary**: each From/To department row is already net, with cancelled receives deducted.

The original receive still appears with positive values and is marked **Cancelled**, so the receive and its cancellation cancel each other out. The totals at the bottom are net: they deduct cancelled receives, and all three reports show the same totals for the same dates and departments. Receive requests that were saved but not yet received are not counted.


* Adjustment Reports
> * Item-vice adjustments

* Consumption Reports _(labeled "Disposal Reports" prior to July 2026)_
> * Unit Issue by bill
> * Unit Issue by Department
> * Unit Issue by Item (Batch)
> * Unit Issue by Item

[Back](https://github.com/hmislk/hmis/wiki/Pharmacy)

