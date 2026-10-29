# Membership Scheme Payment Methods

## Introduction

A **membership scheme** grants enrolled patients preferential treatment — reduced consultation fees, pharmacy discounts, priority appointments, or access to specific wards. The payment method configuration within a membership scheme controls how members can pay and what discounts are applied automatically when their membership is active.

## Navigation

Administration → Manage Pricing → Manage Discount Schemes tab → **Membership Schemes**

## What a Membership Scheme Configures

On the **Manage Membership Schemes** page, click **Add** and fill in the **Details of the Membership Scheme**, then click **Save**:

| Field | Description |
|---|---|
| **Name**, **Code** | The scheme's name and short code |
| **Company (blank = personal scheme)** | The company for a corporate scheme. Leave it blank for a personal scheme |
| **Discount Scheme** | The discount scheme members get |
| **Pointes for 1000** | Patient points earned for every 1000 spent |

The discounts themselves are set on the **Manage Membership Schemes** tab of **Administration → Manage Pricing** (OPD, channelling, inward and pharmacy-category discounts for members).

## Configuring Payment Methods for a Membership Scheme

1. Go to **Administration → Manage Pricing → Manage Membership Schemes** tab → **Allowed Payment Methods**.
2. Choose the **Discount Scheme** and the **Payment Method** and click **Add**.
3. **Delete** removes an allowed method.

## PatientPoints Integration

When the membership scheme enables PatientPoints:

- Members earn points on eligible transactions, at the **Pointes for 1000** rate set on the scheme.
- Points accumulate in the patient's account.
- At billing, the cashier selects **PatientPoints** as the (full or partial) payment method.
- The system deducts the equivalent value from the patient's point balance.

## Membership Discount at Billing

When a patient with an active membership visits:

1. The billing system detects the active membership from the patient record.
2. Applicable discount rules for the scheme are loaded automatically.
3. Discounts are applied before the total is presented to the cashier.

If the patient has no membership scheme, membership discounts are not applied.

## Enrolling a Patient in a Membership Scheme

1. Go to **Membership → Add Member** (or **Add Family** for a family membership).
2. Choose the **Personal Membership Scheme** and enter the **Membership Card No** and any **Comments**.
3. Click **Save Member & Manage**, or **Save & Clear for a new Membership** to add the next one.

Memberships have no expiry or renewal date in HMIS.
