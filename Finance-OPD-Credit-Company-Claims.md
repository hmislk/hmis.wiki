# OPD Credit Company Claims

## Overview

A claim groups the unpaid credit bills of one credit company into a batch with its own claim number. You record when the claim is sent to the company, when the company rejects it, and when it is sent again. Two reports show claims by status and how long submitted claims have been outstanding.

## When to Use

- You bill OPD, package or pharmacy sales to a credit company and need to track what was sent and what is still unpaid.
- A company rejected a claim and you must correct and send it again.
- Management wants to see overdue claims per company.

Pharmacy GRN wholesale bills cannot be claimed.

## Who Can Do What

An administrator gives these in the privilege screen.

| Privilege | Allows |
|---|---|
| **OPD Credit Claim - Create** | Create Claim on OPD Due Search; Cancel Claim |
| **OPD Credit Claim - Submit** | Submit Claim |
| **OPD Credit Claim - Record Rejection** | Record Rejection |
| **OPD Credit Claim - Resubmit** | Resubmit Claim |
| **OPD Credit Claim - Reports** | Claims by Status and Claim Ageing reports |

The **Credit Company Claims** button shows if you have any of the first four.

## How to Use

### Create a claim

1. Go to **Payments → Credit Company Payments → Outpatient Credit Management** tab → **OPD Due Search**.
2. Choose the credit company and dates, then click **Process Due**.
3. Tick the bills to claim. All bills must belong to one company. A bill needs a due amount above 0.10, and cannot already be in an open claim. The **Claim No** column shows the claim a bill is already in.
4. Click **Create Claim**.

The claim is saved as **Draft** and gets a number from its own counter for your department and year.

### Find and open a claim

1. Go to **Payments → Credit Company Payments → Outpatient Credit Management** tab → **Credit Company Claims**.
2. Set **From Date**, **To Date**, **Credit Company** and **Status**, then click **Process**.
3. Click the eye button on a row. The claim shows its details, the last rejection reason, and the **Bills in this claim** table (**Bill No**, **Client Name**, **Bill Date**, **Billed Amount**, **Claimed Amount**, **Due Now**).

Click **Back to Claims** to return to the list.

### Submit a claim

1. Open a **Draft** claim.
2. Enter **Date Submitted** and the credit company's **Company Reference**.
3. Click **Submit Claim**.

### Record a rejection

1. Open a **Submitted** or **Resubmitted** claim.
2. Type the company's reason in **Reason the company rejected the claim**.
3. Click **Record Rejection**. The status becomes **Rejected**. The reason, user and time are saved.

### Resubmit a rejected claim

1. Open the **Rejected** claim. It keeps its bills and its claim number.
2. Enter the new **Date Submitted** and **Company Reference**.
3. Click **Resubmit Claim**. The status becomes **Resubmitted** and **Resubmitted Times** goes up by one.

### Cancel a claim

Only a **Draft** or **Rejected** claim can be cancelled. Open it and click **Cancel Claim**, then confirm. Its bills become free to put in a new claim.

### Claim statuses

**Draft**, **Submitted**, **Rejected**, **Resubmitted**, **Partially Settled**, **Settled**, **Closed**, **Cancelled**. **Settled**, **Closed** and **Cancelled** are final.

## Receiving Payment

Record the company's payment per bill through **Payments → Credit Company Payments → Outpatient Credit Management** tab → **Outpatient Credit Collection**, or **Settle Selected Bills** on OPD Due Search. See [Credit Company Bill Settlement](Finance-Credit-Company-Bill-Settlement). Payment Vouchers are not part of claims.

Not yet available in the screens: moving a claim to **Partially Settled** or **Settled** automatically, closing a part-paid claim, and write-off (a request by one user, approved by a different user, which reduces the due). The statuses exist, but no button sets them yet.

## Rules for Bills in a Claim

- A bill in an open claim (not Cancelled, Settled or Closed) cannot be refunded, returned or cancelled. Cancel the claim first if it is a **Draft** or **Rejected**.
- A **Submitted** or **Resubmitted** claim keeps its bills locked until it is rejected and then cancelled.
- A bill with an approved write-off cannot be refunded or cancelled until the write-off is cancelled.
- A bill can be in only one open claim at a time.

## Reports

Both are under **Payments → Credit Company Payments → Outpatient Credit Management** tab, and need **OPD Credit Claim - Reports**.

### Claims by Status

Set **From Date (claim created)** and **To Date (claim created)**; **Credit Company** and **Status** are optional. Click **Process**, or **Excel** to download. Columns: **Claim No**, **Credit Company**, **Department**, **Created**, **Submitted**, **Status**, **Resubmits**, **Claimed**, **Outstanding**, **Received / closed**. The footer row is **Total (excluding cancelled claims)**.

- **Outstanding** is what is still due on the claim's bills now, not on the claim date.
- **Received / closed** is **Claimed** less **Outstanding**.
- A cancelled claim shows 0 for both.

### Claim Ageing

Pick a **Credit Company** (optional) and click **Process** or **Excel**. It lists claims that are Submitted, Resubmitted or Partially Settled with an outstanding above 0.10, per company: **Claims**, **0-30 days**, **31-60 days**, **61-90 days**, **Over 90 days**, **Total**. Age counts days since the submit date. For a resubmitted claim it counts from the latest resubmission.

## Understanding Messages

| Message | Meaning |
|---|---|
| Claim (number) created. | The draft claim was saved. |
| Claim submitted. / Rejection recorded. / Claim resubmitted. | The action was saved. |
| Claim cancelled. Its bills are free again. | The claim is cancelled. |
| You do not have the privilege for this action. | Ask an administrator for the privilege. |
| This page is out of date. Open the claim again. | Another user changed the claim. Reopen it from the list. |

Other refusals (mixed companies, a bill already in an open claim, a status that does not allow the action) show as error messages with the reason.

## Best Practices

- Enter the company's reference at submit so you can match their replies.
- Always record the rejection reason.
- Review **Claim Ageing** weekly.

## Troubleshooting

- **No Create Claim button:** you lack **OPD Credit Claim - Create**.
- **A bill cannot be refunded or cancelled:** it is in an open claim. Find its claim in the **Claim No** column of OPD Due Search.
- **Bill missing from OPD Due Search selection for a claim:** its due is 0.10 or less, or it is a Pharmacy GRN wholesale bill.

## Configuration (Admin)

Give the five privileges above to the staff who work claims. There are no other settings.

## FAQ

**Can I add a bill to an existing claim?** No. Cancel a Draft or Rejected claim and create a new one.

**Does a resubmit change the claim number?** No.

Related: [Credit Company Payment Management](Finance-Credit-Company-Payment-Management).
