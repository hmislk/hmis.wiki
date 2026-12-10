# Loyalty Points Setup

## Overview
This page tells administrators how to turn on loyalty points, set the earning rates and give the privileges. For daily use, see [Loyalty Points](Loyalty-Points).

## When to Use
- You start loyalty points in your hospital.
- You change the points a membership scheme earns.
- You give staff access to rates, corrections or the ledger report.

## How to Use

### 1. Turn on the feature
1. Go to **Administration** → **Manage Institutions** → **Preferences** → **Application Options**.
2. Find the option **Loyalty Points - Enabled**.
3. Turn it on and save. The default is off.

When the option is off, nothing changes in billing.

### 2. Give the privileges
Assign these privileges to a role. See [Assigning Privileges to a Role](Admin-Assigning-Privileges-to-a-Role). They are in the Membership group.

| Task | Privilege |
|---|---|
| See **Membership Administration** | Membership Administration |
| See the **Membership** menu and **Analytics** | Membership |
| Set earning rates | Loyalty Points - Set Earning Rates |
| Correct points | Loyalty Points - Correct Patient Points |
| Use the ledger report | Loyalty Points - Ledger and Balance Report |
| Change the mobile number of a patient who has points | Change mobile number of a patient with loyalty points |

### 3. Set the earning rates
1. Go to **Administration** → **Membership Administration**.
2. Open the **Manage Discounts** tab.
3. Click **Loyalty Point Rates**.
4. Select the **Membership Scheme**.
5. For each **Bill Type**, enter the **Rate (% of bill value)**.
6. Click **Save**.

- A rate of 0.1 gives 1 point for each 1000. A rate of 0 gives no points.
- The rate can be from 0 to 100.
- Today the OPD bill type earns points.
- Set a rate for each membership scheme. A scheme with no rate earns nothing.

### 4. Use an SMS code (optional)
You can ask the cashier to send a code to the patient before points are spent. Turn on the option **Loyalty Points - SMS code before redeem** in the same **Application Options** page. The default is off. The code goes only to the saved mobile number of the patient.

These options set the limits. Defaults are in brackets.
- **Loyalty Points - SMS code resend wait seconds** (60)
- **Loyalty Points - SMS code max SMS per patient per hour** (5)
- **Loyalty Points - SMS code tries per code** (5)
- **Loyalty Points - SMS code bad codes before patient lock** (3)
- **Loyalty Points - SMS code patient lock minutes** (30)
- **Loyalty Points - SMS code max SMS per hour** (100)

## Understanding Messages
See [Loyalty Points](Loyalty-Points#understanding-messages).

## Best Practices
- Test with one member and one small OPD bill before you tell all staff.
- Keep the correction privilege for supervisors only.
- Set rates before you turn on the feature, so the first bills earn points.

## Troubleshooting
- Staff do not see **Loyalty Point Rates**: they lack the privilege **Loyalty Points - Set Earning Rates**.
- Staff do not see **Membership Administration**: they lack the privilege **Membership Administration**.
- Members earn no points: check that the feature is on, the scheme has a rate above 0, and the bill is not a credit bill.
- No **Patient Points** payment method: check that the feature is on.

## Configuration (Admin)
All settings are on this page. The options are in **Administration** → **Manage Institutions** → **Preferences** → **Application Options**.

## FAQ
**Do points use Multiple Payment Methods?** No. **Patient Points** is a single payment method.

**Can I run points for inpatient or pharmacy bills?** Not yet.
