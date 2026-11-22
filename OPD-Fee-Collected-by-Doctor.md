# OPD Bill — Fee Collected by the Doctor

**Video:** [Mark a doctor fee as collected by the doctor on an OPD bill](https://youtu.be/e9yC2RAOaU8) (about 2 min). More videos are in the [Video Library](Video-Library).

Sometimes the doctor takes the professional fee from the patient directly. Mark that doctor fee as **Collected by Doctor** on the OPD bill, and HMIS leaves it out of what the patient pays at the cashier and out of what the hospital pays the doctor.

A fee marked **Collected by Doctor**:

- is left out of the bill **Net Total**, the payment, and the cashier drawer;
- never appears in the doctor's payment due list, so the hospital does not pay it again;
- is not printed as an amount. The bill shows the note **Fees Collected by the Doctor**;
- is not refunded when the bill is cancelled. Only the hospital fee is refunded.

The option is off by default. When it is off, nothing changes.

## Switch the option on (administrator)

1. Go to **Administration → Manage Institutions → Preferences → Application Options**.
2. In the **Key** filter, type `Collected By Doctor`.
3. On the row **OPD Billing - Allow Fee Collected By Doctor**, click **Edit Option** (the pencil button).
4. Switch the **Key Value** on, and click **Save**. The **Value** column shows **Yes**.

Switching it off later only hides the tick for new bills. Fees already marked stay left out.

## Mark a fee on an OPD bill

1. Go to **OPD → Billing → OPD Billing**.
2. Enter or select the patient, and add the service.
3. Select the doctor under **Doctor Details**, if your hospital asks for it.
4. Open the **Fees** tab. Each doctor fee has a **Collected by Doctor** tick.
5. Tick **Collected by Doctor** on the fee the doctor took. The **Net Total** in **Bill Details** drops by that fee.
6. Enter the tendered amount and click **Settle**.

Only doctor (staff) fees have the tick. Hospital fees cannot be marked.

**Example.** A service has a hospital fee of 5,000 and a doctor fee of 4,000. With the doctor fee ticked, the net total is 5,000, the patient pays 5,000 at the cashier, and the drawer goes up by 5,000.

## What the bill and the reports show

- **Bill print:** the doctor fee is not on the bill, and the note **Fees Collected by the Doctor** appears.
- **Doctor payments:** at **OPD → Doctors → Pay → Initiate Professional Payments**, the fee is not listed as due.
- **Cancellation:** cancelling the bill refunds only the hospital fee.

## Inpatients

Inpatient professional fees have their own option, **Inward Professional Fee - Allow Fee Collected By Doctor**, set the same way. With it on, the page for adding a professional fee to an admission shows a **Collected by Doctor** switch.

## Related

- [Creating an OPD Bill](Finance-Creating-OPD-Bill)
- [OPD Doctor Payments](Finance-OPD-Doctor-Payments)
- [OPD Bill Cancellation and Refunds](Finance-OPD-Bill-Cancellation-and-Refunds)
