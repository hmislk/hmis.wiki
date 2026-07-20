# Search Inpatient Direct Issue Returns

## Overview

The Search Inpatient Direct Issue Returns page allows you to find pharmacy return bills that were created when medicines issued to inpatient BHTs were returned. This is the counterpart to the Direct Issue search — while the issue search finds what was dispensed, this search finds what was returned.

**Path:** Inpatient → Pharmacy → Search Inpatient Direct Issue Returns (by Bill or by Item)
**XHTML:** `/inward/pharmacy_search_return_bill_bht.xhtml`
**Controller:** `searchController`

---

## When to Use

Use this page when you need to:
- Find a specific return bill by its bill number
- Locate all returns for a particular BHT
- Review return history over a date range
- Audit pharmacy returns linked to inpatient admissions
- Verify that a return was processed correctly

---

## How to Search

1. From the main menu, go to **Inpatient** → **Pharmacy** → **Search Inpatient Direct Issue Returns**
2. Apply one or more of the following filters:

| Filter | Description |
|---|---|
| **From / To Date** | Filter returns by the date range when the return bill was created |
| **Bill No** | Search by the return bill's department-assigned number |
| **BHT No** | Search by the admission's BHT number |
| **Patient Name** | Search by the patient's name (partial match supported) |
| **Patient Phone** | Search by the patient's phone number |
| **Item Name** | Search by the name of the returned medicine or item |
| **Net Total** | Filter by the net total amount of the return bill |

3. Click **Search Bills** or **Search Items** depending on whether you want results grouped by bill or by individual item
4. The results appear in a table

---

## Search By Bill vs By Item

- **Search by Bill** — results show one row per return bill. Use this when you know the bill number or want to see the overall return transaction.
- **Search by Item** — results show one row per returned item. Use this when you want to find returns of a specific medicine or when tracking individual item movements.

---

## Understanding Results

For **bill-level** results, each row shows:
- **Bill No** — the return bill number
- **BHT No** — the linked admission
- **Patient Name** — the patient
- **Date** — when the return was processed
- **Net Total** — the value of the returned items

For **item-level** results, each row shows:
- **Item Name** — the returned medicine or consumable
- **Quantity** — how much was returned
- **Batch No** — the stock batch
- **Bill No** — the parent return bill

Cancelled return bills are displayed in **red** to distinguish them from valid returns.

---

## Related Features

- [Direct Issue Return to Pharmacy](Direct-Issue-Return-to-Pharmacy) — how to create a direct issue return (the workflow behind the bills found here)
- [Ward Medicine Request, Issue, and Return Workflow](https://github.com/hmislk/hmis/wiki/Ward-Medicine-Request-Issue-and-Return-Workflow) — the separate, pharmacy-accepted return flow for request-based issues
- [Search Inpatient Direct Issue By Bill](Search-Inpatient-Direct-Issue-By-Bill) — searching for issue bills (the counterpart to this page)
- [Direct Issue to BHTs from Pharmacy](Direct-Issue-to-BHTs-from-Pharmacy) — issuing medicines directly to BHTs
- [Inward](Inward)

[Back to Inward](https://github.com/hmislk/hmis/wiki/Inward)
