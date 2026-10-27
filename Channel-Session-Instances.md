# Channel Session Instances — Creating, Editing, and Cancelling

A **session instance** is a single occurrence of a session on a specific calendar date. When a recurring session (e.g., "Dr. Perera, every Monday") generates its schedule, it creates one session instance for each occurrence. You can also create one-off session instances manually.

This article covers managing session instances — changing their details, cancelling individual occurrences, and generating new instances.

## Navigation

**Menu → Channelling → Channel Scheduling → Channel Session Management**

> Requires the **ChannelSessionManagement** privilege.

## Selecting a Session

1. Type the speciality in the **Speciality** autocomplete and select it.
2. Type the consultant's name in the **Doctor** autocomplete and select them.
3. The **Sessions** list on the left shows all service session templates for this consultant.
4. Click a session template — the **Session Instances** list below it loads all instances for that session.

## Session Instance Details

Each instance row in the list shows:
- Instance name (includes date)
- Session date
- Start time
- Max patient count
- Status badges: Cancelled, Holiday, Completed, Arrived

Click an instance to load its details in the right-hand panel.

## Editing a Session Instance

Select the instance and modify any of the following fields:

| Field | Description |
|---|---|
| Session Date | The date of this specific occurrence |
| Start Time | Start time for this occurrence (overrides the template) |
| End Time | End time for this occurrence |
| Max No | Maximum patients for this specific date |
| Room No | Room number for this occurrence |
| Special Notice | A one-time notice shown in red on the booking screen |

Click **Save** to apply changes. Only this instance is affected — the master session template and other instances are unchanged.

## Editing Time or Online Booking from the Channel Booking View

The **Channel Session Management** screen above does not expose an online-booking toggle. To change a dated instance's **Accept Online Bookings** setting — or to edit its time from the same screen where you can see existing bookings — use the Channel Booking View instead.

> Requires the **ChannellingChannelBooking** privilege to reach the Booking View.

### Navigation

**Menu → Channelling → Channel Booking View**

1. Select the doctor's speciality, then the doctor.
2. In the Sessions column, click the row for the specific date you want to change.
3. Click **View Session** in the header bar.

### Editable Fields

On the **Session Details** panel (Details tab), the following fields apply to this dated instance only:

| Field | Effect |
|---|---|
| Start Time / End Time | Overrides the recurring template's time for this date only |
| Max Number | Overrides the patient cap for this date only |
| Room Number | Overrides the room for this date only |
| Refundable | Per-instance refund eligibility |
| **Accept Online Bookings** | Unchecked = this date is hidden from the online booking API / patient portal (shown as "Hold"); in-person and counter bookings are unaffected. Checked = normal online availability. |
| Doctor on Holiday | Marks this date as a holiday without cancelling the instance outright |
| Special Notice For Session | One-time red notice on the booking screen |

Click **Save**. Only this instance is affected.

### Applying the Change to the Recurring Template

The Session Details panel also has a **To Edit Originating Session** button, which opens **Channel Schedule Management** (requires the separate **ChannelSheduleManagement** privilege) for the recurring template behind this instance.

Saving a change on the template automatically pushes the new Start Time, End Time, Max Number, and Room Number to every already-generated future instance of that session. **Accept Online Bookings is the exception** — a template-level change only applies to instances generated *after* the change; it is not pushed to instances that already exist. To disable online booking on dates that were already generated, edit each of those instances individually as described above.

### Patient Notification on Time Changes

If the changed instance already has bookings, saving triggers an automatic SMS to notify those patients of the new time. Confirm affected patients were actually notified — some booking records (for example, agent-paid bookings without a linked patient mobile number) can fail to send the SMS. If in doubt, notify the patient by phone.

## Cancelling a Session Instance

To cancel a single occurrence (e.g., the doctor is unavailable on one specific date):

1. Select the session instance.
2. Click **Cancel Instance** (or the equivalent cancel button).
3. Confirm the cancellation.

The instance is marked as **Cancelled** (shown with a red Cancelled badge). Existing bookings in the cancelled instance are not automatically moved — staff must reschedule or transfer them manually.

A cancelled session cannot be started. On **Manage Booking** the **Start Session** button is disabled for it. If another user cancels the session while you have the page open, clicking **Start Session** shows *"This session has been cancelled and cannot be started."* and the session stays not started. Likewise, a session that has already started cannot be cancelled.

> To cancel multiple instances at once, use the **Multiple Session Cancellation** option available from the Channel Booking View's Management gear menu (requires **ChannelSessionMultipleDeletion** privilege and the configuration option to be enabled).

## Generating Session Instances

Session instances are normally generated automatically when a recurring session template is saved for a given date range. If instances need to be generated for a new date range:

1. Select the session template.
2. Use the **Generate Instances** or **Add Session Instance** control.
3. Specify the date range or the specific date.
4. Click **Generate / Save**.

New instances are created for each occurrence within the range according to the session's recurrence rule (weekday-based or specific date).

## Reopening a Cancelled Instance

If a cancelled instance needs to be reinstated:

1. Select the cancelled instance.
2. Click **Re-Open** (or the equivalent reactivation button).
3. Confirm. The instance status reverts to Scheduled.

## Session Instance Status Flow

```
Scheduled → (Doctor arrives) → Arrived → (Session starts) → On Going → Completed
              At any point:  → Cancelled
```

Status transitions are triggered from the Channel Booking View (Arrived/Not Arrived) and the Channel Queue (Ongoing/Completed).

## Bulk Multiple Session Cancellation

For cancelling several instances of one doctor's sessions at once (e.g., during a doctor's leave period), use:

**Channel Booking View → Management menu (gear icon) → Multiple Session Cancellation**

A dialog lists all session instances for the selected consultant. Select the instances to cancel and click **Cancel**. This is faster than cancelling instances one by one in Session Management.

See also [Channel Doctor Leave Management](Channel-Doctor-Leave-Management) for marking leave periods.

## Related Articles

- [Channel Recurring Sessions — Weekday-Based](Channel-Recurring-Sessions-Weekday)
- [Channel Specific-Date Session Scheduling](Channel-Specific-Date-Sessions)
- [Channel Doctor Leave Management](Channel-Doctor-Leave-Management)
- [Channel Scheduling Overview](Channel-Scheduling-Overview)
- [Channel Session Type: Slot-Based](Channel-Session-Type-Slot-Based)
- [Channel Session Type: Token / Unlimited](Channel-Session-Type-Token-Unlimited)
