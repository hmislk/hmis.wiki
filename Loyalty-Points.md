# Loyalty Points

## Overview
Loyalty points reward patients who have a membership. A member earns points when the member pays an OPD bill. The member can then pay a later OPD bill with points. The membership is the loyalty card. There is no other card.

This page is for cashiers and supervisors. For setup, see [Loyalty Points Setup](Admin-Loyalty-Points-Setup).

**Scope:** points work on OPD billing only. Inpatient bills never earn points. Pharmacy sales do not earn points yet.

## When to Use
- A member pays an OPD bill and you want to know if the member earns points.
- A member wants to pay an OPD bill with points.
- You cancel or return an OPD bill that earned or used points.
- You must see the points balance of a patient.
- A supervisor must fix a wrong balance.

## How to Use

### How a patient earns points
1. The patient must have a membership scheme.
2. An administrator must set an earning rate for that scheme. See [Loyalty Points Setup](Admin-Loyalty-Points-Setup).
3. Bill the patient in OPD and settle the bill with a payment method that is not credit.
4. The system adds the points when the bill is settled.

- The rate is a percent of the bill value. A rate of 0.1 gives 1 point for each 1000.
- The system rounds down to a whole number of points.
- Points are earned on the full bill value, also when points pay part of the bill.
- Credit and Staff Credit bills never earn points.

### How a patient spends points
1. Go to **OPD** and start the OPD bill.
2. Select the patient. The **Patient Points balance** shows on the bill screen.
3. Select **Patient Points** as the payment method.
4. If your hospital uses an SMS code, click **Send code**. The code goes to the saved mobile number of the patient.
5. Ask the patient for the code. Enter it in the box **SMS code from the patient**.
6. Settle the bill.

- 1 point pays 1 unit of money. The system rounds the points up to a whole number.
- The patient must have enough points. There is no minimum or maximum.
- Points never expire. You cannot transfer points to another patient.
- **Patient Points** is a single payment method. You cannot use it inside Multiple Payment Methods.
- The code works for 5 minutes and one time only. Too many wrong codes close the code. Several closed codes lock the patient for a time.
- A patient with no saved mobile number cannot spend points when the SMS code is on.

### What cancel and return do to points
- **Cancel** a bill (whole bill only): the system takes back the points the bill earned. If the patient has too few points now, the system refuses the cancel and shows a message.
- **Return or refund**: the system takes back earned points in proportion to the value returned, rounded down. If the patient has too few points, the system refuses it.
- If the bill was paid with points, the points go back to the patient only when you choose **Patient Points** as the cancel or refund method. Another method gives no points back.

### See the balance of a patient
There is no separate balance screen. Use the ledger report.
1. Go to **Membership** → **Analytics**.
2. Click **Loyalty Points Ledger**. You can also use the **Favorites** tab.
3. Enter **From** and **To**. Use a date range that starts before the first bill of the patient.
4. Select the **Patient (optional)**.
5. Click **Process**.
6. Read **Total points of the rows shown** at the bottom. This is the balance for the range.

You can filter by **Entry type (optional)**. The report shows the newest rows first, up to 5000 rows. If the range is short, the total is not the full balance.

Each row is one movement: earn, earn cancel, earn return, redeem, redeem cancel, redeem return or adjustment. The columns are **Date and Time**, **Patient Code**, **Patient**, **Entry Type**, **Bill No**, **Points**, **Comments** and **User**.

### Correct the points of a patient
Use this only to fix a mistake. You need the privilege **Loyalty Points - Correct Patient Points**.
1. Go to **Administration** → **Membership Administration**.
2. Open the **Manage Discounts** tab.
3. Click **Loyalty Point Correction**.
4. Select the **Patient**. The screen shows **Current balance (points)**.
5. Under **Correction**, choose to add or to remove points.
6. Enter the **Points**.
7. Enter the **Reason (required)**.
8. Click **Save Correction**.

- The correction is a new row in the ledger. Old rows do not change.
- The balance cannot go below zero. The system refuses a larger removal.
- If the patient was merged into another patient after you selected the patient, select the patient again.

## Understanding Messages
- "You have no privilege to correct loyalty points." You need the correction privilege.
- "You have no privilege to view this report." You need the report privilege.
- "Select a patient." Select a patient before you save a correction.
- "The correction is saved. The new balance is ... points." The save worked.
- A message that says the points need a check: the system could not finish a points step. Ask a supervisor to check the ledger.

## Best Practices
- Check the patient mobile number before you use the SMS code.
- Read the balance before you promise a patient a discount with points.
- Write a clear reason for every correction. Do not use corrections for normal bills.

## Troubleshooting
| Problem | Cause and fix |
|---|---|
| No **Patient Points** payment method, no balance panel, no points earned | The feature is off, or the patient has no membership scheme or rate. Ask an administrator. See [Loyalty Points Setup](Admin-Loyalty-Points-Setup). |
| You do not see **Loyalty Point Rates**, **Loyalty Point Correction** or **Loyalty Points Ledger** | You lack the privilege. Ask an administrator. |
| The bill does not settle with **Patient Points** | The patient has too few points, the code is wrong or old, or the patient is locked. Check the balance. Send a new code. |
| A cancel or return is refused | The patient has spent the points that the bill earned. Add points with a correction only if a supervisor agrees. |
| **Send code** gives no code | The patient has no saved mobile number, or you must wait before you send a new code. |

## Configuration (Admin)
See [Loyalty Points Setup](Admin-Loyalty-Points-Setup).

## FAQ
**Do credit bills earn points?** No.

**Do inpatient or pharmacy bills earn points?** No. Only OPD bills earn points now.

**Can a patient with no membership earn points?** No. The patient needs a membership scheme with a rate.

**Do points expire?** No.

**Where is the balance?** In the **Loyalty Points Ledger** report, and on the OPD bill screen when you select a patient.
