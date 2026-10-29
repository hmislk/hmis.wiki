# Pharmacy and Channelling Discount Rules

## Introduction

Pharmacy and channelling have their own distinct discount configurations separate from general OPD discounts. **Pharmacy discount rules** govern automatic reductions applied at the pharmacy counter, while **channelling discount rules** apply to appointment fees and channel session billing. Both integrate with the payment scheme system to apply context-appropriate discounts.

## Navigation

Both discount matrices are under **Administration → Manage Pricing → Manage Discount Schemes** tab:

- **Pharmacy Discounts**: pharmacy discounts by discount scheme, payment method and category
- **Discount for Channelling**: channelling discounts by discount scheme, payment method and category

Membership-based discounts are also under **Administration → Membership Administration → Manage Discounts** tab.

## Pharmacy Discount Rules

### How Pharmacy Discounts Work

Pharmacy discounts are applied on drug sales based on:

- **Membership** — patient has an active membership that includes pharmacy discounts
- **Staff** — staff members receive a configured % discount on pharmacy purchases
- **Payment Scheme** — specific scheme triggers a pharmacy discount
- **Item Category** — discounts on specific drug categories or brands

### Configuring Pharmacy Discounts

1. Open **Administration → Manage Pricing → Manage Discount Schemes** tab → **Pharmacy Discounts** (the Pharmacy Membership Discount Matrix).
2. Under **Add New Matrix**, choose the **Discount Scheme**, **Payment Method** and **Category/Subcategory**, and enter the **Discount** percentage.
3. Click **Add**. The row appears in the **Price Matrix** below, where you can **Update** or **Delete** it.

### Pharmacy Discount at POS

When a pharmacist creates a sale:

1. Patient's scheme or membership is identified.
2. Eligible discount rules are evaluated.
3. Discount is applied per item or on the total.
4. The cashier can see the applied discount; override requires privilege.

## Channelling Discount Rules

### How Channelling Discounts Work

Channelling discounts apply to appointment booking fees and session consultation fees:

- **Membership Discount** — members get a reduced channel fee
- **Staff Discount** — staff members channel at a reduced rate
- **Online Booking Discount** — appointments booked online may carry a reduced fee
- **Agent Discount** — fees for agent-collected bookings

### Configuring Channelling Discounts

1. Open **Administration → Manage Pricing → Manage Discount Schemes** tab → **Discount for Channelling** (the Channel Discount Matrix).
2. Under **Add New Matrix**, choose the **Discount Scheme**, **Payment Method** and **Category**, and enter the **Discount** percentage.
3. Click **Add**. Edit or remove rows in the **Price Matrix** with **Update** or **Delete**.

### Channel Session Billing and Discounts

When the channel cashier collects payment:

1. The patient's membership or staff status is checked.
2. Applicable discount rules are evaluated.
3. The discount appears on the channel receipt.

## Technical Reference

| Item | Detail |
|---|---|
| Pharmacy discount entity | `DiscountScheme` (pharmacy context) |
| Channelling discount | Configured per session/appointment type |
| Membership integration | `MembershipController` → discount lookup |
| Related | [OPD Discount Rules](Finance-OPD-Discount-Rules.md), [Membership Scheme Payment Methods](Finance-Membership-Scheme-Payment-Methods.md) |
