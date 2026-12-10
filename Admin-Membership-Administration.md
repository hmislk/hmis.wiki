# Membership Administration

## Overview

The Membership Administration module manages loyalty and welfare membership programmes. Members carry a card that entitles them to discounted rates, priority service, or welfare benefits. Memberships are linked to patients and can have fee discounts applied automatically during billing.

## When to Use

- Setting up a new loyalty or welfare membership programme
- Configuring the discount rates that apply to member bills
- Managing member enrolment and card issuance
- Reviewing membership statistics

## Required Privilege

**MembershipAdministration**

## Navigating to Membership Administration

1. Click **Administration** in the main menu
2. Click **Membership Administration**
3. The membership administration index opens

## Key Functions

| Function | Description |
|---|---|
| **Membership Schemes** | Create and manage the membership programme definitions |
| **Member Enrolment** | Register patients as members and issue cards |
| **Membership Cards** | Manage card issuance and renewal |
| **Member Benefits** | Configure what benefits each scheme includes |

## Membership Schemes

A Membership Scheme is the template for a membership type (e.g. "Gold Card", "Staff Welfare", "Senior Citizen Discount"). Each scheme defines:
- The name and description of the programme
- The validity period
- Which discounts apply (configured separately via [Discount Configuration](Admin-Discount-Configuration))

From the Membership Administration index, navigate to **Membership Schemes** to create or edit schemes.

## Discount Configuration for Members

Membership discounts are configured separately in the Discounts section:
- **OPD Discounts by Department** — percentage off OPD bills for members, per department
- **OPD Discounts by Category** — percentage off OPD service categories
- **Inward Discounts** — percentage off inpatient bills
- **Pharmacy Discounts** — percentage off pharmacy bills by category
- **Channelling Discounts** — discount on channelling booking fees

See [Discount Configuration](Admin-Discount-Configuration) for step-by-step setup.

## Integration with Billing

When a patient with an active membership card is billed, the system automatically:
1. Identifies the applicable membership scheme
2. Applies the configured discount rates to eligible services
3. Records the discount on the bill

The cashier does not need to manually enter a discount — it is applied based on the membership record.

## Technical Notes (Admin/Developer)

Membership programmes are stored as `MembershipScheme` entities. Member records link `Patient` to `MembershipScheme` with validity dates. Discount records are `OpdMemberShipDiscount` and `InwardMemberShipDiscount` entities. The `membershipController.navigateToMembershipAdministrationIndex()` method navigates to the hub.

## Manage Membersip Data and Manage Discounts tabs

The **Manage Membersip Data** tab (Change Membership) and the **Manage Discounts**
tab (Membership Schemes, Allowed Payment Methods, Channelling Discounts, Inward
Discounts for Memberships, and the three OPD Discount buttons) each navigate to a
dedicated page rendered alongside the same accordion menu:

![Membership Administration accordion with Manage Metadata, Manage Membersip Data, Manage Discounts, and Set Up tabs](images/23074-membership-admin-tabs.png)

*Membership Administration index — the accordion tabs on the left drive navigation
into the panel on the right.*

![Change Membership page reached from the Manage Membersip Data tab](images/23074-change-membership-page.png)

*Change Membership — lists members/persons so their membership scheme can be
updated in bulk.*

![Membership Schemes page reached from the Manage Discounts tab](images/23074-membership-schemes-page.png)

*Membership Schemes — add/edit membership scheme definitions (MEMBER, STAFF, VIP
MEMBER, …).*

![Pharmacy Membership Discount Matrix page reached from the Manage Discounts tab](images/23074-pharmacy-discount-matrix-page.png)

*OPD Discounts for Members by Pharmaceutical Category — one of the discount-matrix
pages under Manage Discounts.*

## Set Up — Make All Pharmacy Items Discountable

The **Set Up** tab's **Make All Pharmacy Items Discountable** button navigates to a
dedicated page rather than applying the change immediately:

1. Click **Make All Pharmacy Items Discountable** — this opens a review page listing
   every non-retired, non-Store-department pharmacy item that is not currently
   discountable.
2. Click **Process** to load the affected items into the table (shown below).
3. Review the list, then click **Update** and confirm the prompt to apply the
   change — every listed item's discount-allowed flag is set to `true`.

![Make All Pharmacy Items Discountable review page listing items not currently discountable](Admin-Membership-Administration-MakeAllPharmacyItemsDiscountable.png)

![Confirmation prompt and success message after applying the change](Admin-Membership-Administration-MakeAllPharmacyItemsDiscountable-Confirm.png)

## Related Features

- [Discount Configuration](Admin-Discount-Configuration)
- [Fee Lists and Payment Schemes](Admin-Fee-Lists-and-Payment-Schemes)
- [Configuration Overview](Admin-Configuration-Overview)

## Loyalty Points

The **Manage Discounts** tab holds **Loyalty Point Rates** and **Loyalty Point Correction**. See [Loyalty Points Setup](Admin-Loyalty-Points-Setup) and [Loyalty Points](Loyalty-Points).
