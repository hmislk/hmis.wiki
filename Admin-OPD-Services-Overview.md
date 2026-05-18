# OPD Services Overview

## Overview

The OPD Services module is where all billable services — consultations, procedures, investigations — are defined, categorised, and made available to billing departments. Setting up services correctly is foundational: the service record is what appears on bills, drives fee calculations, and controls billing behaviour for each item.

## Navigating to Item/Service Management

1. Click **Administration** in the main menu
2. Click **Manage Items**
3. The item management index opens with a left-side navigation panel

> **Required privilege:** AdminItems

## What Is an "Item"?

In HMIS, the word *Item* is the general term for anything that can appear on a bill. Items have a type (DTYPE) that determines which module uses them:

| Item Type | Used For |
|---|---|
| **Service** | OPD consultation fees, procedures, packaged services |
| **Investigation** | Lab tests and imaging studies |
| **InwardService** | Inpatient/IPD charges |
| **Package** | Grouped services sold as a bundle |
| **PharmacyItem** | Drugs and consumables |

When you navigate to **Manage Items**, you can work with Services and Investigations. Pharmacy items are managed under Pharmaceutical Management.

## How OPD Item Listing Works — The Three Controls

When a cashier opens a new OPD bill, the system determines which items to show based on three configurable controls that work in combination:

1. **Item is active** — only non-retired, non-inactive items appear
2. **Institution mapping** — the item must be mapped to the cashier's institution (or no institution restriction applies)
3. **Department mapping** — the item must be mapped to the cashier's department (or no department restriction applies)

The full detail is in [How OPD Item Listing Works — Overview](Admin-OPD-Item-Listing-Overview).

## Fee Resolution Order

For each item shown in an OPD bill, the system resolves the price in this priority order:
1. **Department fee** — a fee specifically set for this department
2. **Site fee** — a fee set for the physical site
3. **Base fee** — the default price for all departments

This means different departments can charge different prices for the same service without duplicating the service record. Details in [Fee Configuration Overview](Admin-Fee-Configuration-Overview).

## Key Administration Tasks

| Task | Navigation |
|---|---|
| Create a new OPD service | Item management → OPD Services → Add |
| Create service categories | Item management → OPD Service Categories |
| Map services to an institution | Item management → Manage Institution Item Mappings |
| Map services to a department | Item management → Manage Department Item Mappings |
| Set base fees | Administration → Manage Pricing |
| Set department-specific fees | Administration → Manage Pricing → Department Fees |
| Define packages | Item management → Packages |

## Related Features

- [Creating and Managing OPD Services](Admin-Creating-OPD-Services)
- [How OPD Item Listing Works — Overview](Admin-OPD-Item-Listing-Overview)
- [Mapping Items to an Institution](Admin-Mapping-Items-to-Institution)
- [Mapping Items to a Department](Admin-Mapping-Items-to-Department)
- [Fee Configuration Overview](Admin-Fee-Configuration-Overview)
