# Session Fees and Different Rates

Each channel session carries a fee structure that determines what patients are charged. The system supports different rates for different patient categories, foreign patients, and special arrangements.

## Standard Fee Fields

When creating or editing a session in **Channel Schedule Management**, the following fee fields are available:

| Field | Description |
|---|---|
| Hospital Fee | The portion of the total fee retained by the hospital |
| Doctor Fee | The portion paid to the consultant |
| **Total** | Hospital Fee + Doctor Fee — this is the amount charged to the patient and shown on the booking receipt |
| Foreign Patient Fee | An alternate total for patients who are not local residents (charged instead of the standard total) |

The **Total** field is what appears on the Channel Booking screen next to each session in the Fee column.

## Multi-Category Fees (Fee Types)

The system supports configuring different rates for different patient categories using **Fee Types**. Common fee types include:

| Fee Type | When Applied |
|---|---|
| Outpatient | Standard rate for regular outpatients |
| Staff | Reduced or waived fee for hospital staff |
| Member | Discounted rate for scheme/loyalty members |
| OwnInstitution | Rate for patients from within the same institution group |
| OtherInstitution | Rate for patients referred from another institution |
| CollectingCentre | Rate applicable via a collecting centre |
| Referral | Fee structure for referred patients |
| Tax | Tax component added to the base fee |
| Additional | Supplementary charge added on top of the base |

Fee types are configured per session by authorised administrators. During booking, the system selects the applicable fee based on the patient's category or the payment method selected.

## Configuring Fees for a Session

You add the normal fees of a session in the same screen where you create the session. You do not need to save the session first.

### New session

1. Open **Channelling → Channel Scheduling → Channel Schedule Management**.
2. Select the **Speciality** and the **Doctor**.
3. Click **New**.
4. On the **Details** tab, enter the session name, the weekday or date, the department, the start and end time, and the **Max Number**.
5. Open the **Fee Details** tab. The list shows five default fees (Doctor Fee, Hospital Fee, Agency Fee, Scan Fee, On-Call Fee), all with value 0. Type the **Local Fee** and **Foreign Fee** for each one you use.
6. To add one more fee, click **Add New Fee**. Enter **Fee Name**, **Fee Type**, **Fee** and **Foreign Fee**, then click **Save** in the dialog. The fee joins the list and **Session Value** updates at once. Nothing is stored yet.
7. To drop a fee that you added by mistake, click **Remove** on its row.
8. Click **Save** at the top of **Session Details**. The system stores the session and all its fees together.

### Existing session

1. Open **Channelling → Channel Scheduling → Channel Schedule Management**.
2. Select the speciality, the doctor and the session.
3. Open the **Fee Details** tab.
4. Change the **Local Fee** and **Foreign Fee** values in the list, or click **Add New Fee** to add a fee. A fee added here is stored at once. **Remove** also acts at once.
5. Click **Save** to store the changed values in the list.

## Changing Fees for Existing Sessions

Updating fees in the session template affects new session instances generated after the change. Existing session instances retain the fees they were created with unless individually updated.

To update fees for an existing session instance, open that instance in **Channel Session Management** and edit its fee fields directly.

For mass fee updates across many sessions, use [Channel Bulk Hospital Fee Editing](Channel-Bulk-Hospital-Fee-Editing).

## Fee Display on the Booking Screen

The **Channel Booking View** shows the session's total fee in the Sessions list (Column 3). When a booking is being created, the **Add Booking** screen shows the fee breakdown and the amount to be collected.

## Membership Discounts

If channelling membership discounts are configured (`ChannellingMemberShipDiscount`), members may be charged a reduced fee automatically when their membership is applied during booking.

## Related Articles

- [Channel Session Type: Slot-Based](Channel-Session-Type-Slot-Based)
- [Channel Session Type: Token / Unlimited](Channel-Session-Type-Token-Unlimited)
- [Channel Bulk Hospital Fee Editing](Channel-Bulk-Hospital-Fee-Editing)
- [Channel Scheduling Overview](Channel-Scheduling-Overview)
