# Channelling Booking Count Adjustment

The **Editing Appointment Count** screen (titled *Change Starting Time, Starting No, Max Row No In Channel Schedule*) lets administrators change, for one dated session of a consultant, its start time, its starting appointment number and its maximum number of appointments.

## When to Use This

- A doctor will start a particular day's session at a different time
- Numbering for a day's session must start from a number other than 1
- The maximum number of patients for a particular day's session must be raised or lowered

The change applies to that one dated session only. To change the doctor's regular weekly schedule, edit the schedule itself. See [Channel Session Instances](Channel-Session-Instances).

## Navigation

**Menu → Channelling → Management → Channeling → Editing Appointment Count**

Path: `/channel/channel_booking_editing_appoinment_count`

> Requires appropriate administrative access.

## How to Use

1. In **Specialities**, select the speciality. Type in the box above the list to filter it.
2. In **Consultants**, select the consultant. This list can be filtered the same way.
3. Set **Date From** to the first day you want to see, and click **Search**. The sessions from that date onwards are listed (the doctor's advance-booking window, 30 days by default).
   - If **Date From** is in the past, only past sessions that already exist are shown; no new sessions are created for past days.
4. Click the pencil icon on the session's row.
5. Change **Time**, **Starting No** or **Max** as needed.
6. Click the tick to save, or the cross to cancel. Cancel leaves the session unchanged.

When **Max** is changed, the user and time of the change are recorded and shown in **Last Editor**.

## Caution

Lowering **Max** below the number of patients already booked does not cancel any bookings. Check the booked count (shown in the session row) before reducing it.

## Related Articles

- [Channel Session Instances](Channel-Session-Instances)
- [Channel Bill Search](Channel-Bill-Search)
- [Channel Scheduling Overview](Channel-Scheduling-Overview)
