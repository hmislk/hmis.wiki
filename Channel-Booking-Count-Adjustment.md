# Channelling Booking Count Adjustment

The Booking Count Adjustment tool allows administrators to manually correct the appointment count for a session instance. This is used to resolve data inconsistencies where the stored count does not match the actual number of bookings.

## When to Use This

- A session shows an incorrect booked patient count due to a system issue
- Booking counts need to be adjusted after a bulk import or data correction
- An instance was partially populated and the count needs to reflect the actual bookings

This is an **administrative correction tool**, not a routine operation. For managing the number of allowed bookings, update the **Max No** field on the session instance instead. See [Channel Session Instances](Channel-Session-Instances).

## Navigation

**Menu → Channelling → Management → Channeling → Editing Appointment Count**

Path: `/channel/channel_booking_editing_appoinment_count`

> Requires appropriate administrative access.

## How to Use

1. Select the speciality and consultant.
2. Select the session instance whose count needs adjustment.
3. The current stored count is displayed.
4. Enter the corrected appointment count.
5. Click **Save / Update**.

The session instance's booked count is updated to the entered value.

## Caution

Manually adjusting booking counts bypasses the normal booking workflow. Use this tool only when directed by a system administrator or after confirming the correct count from actual booking records (e.g., via Channel Bill Search).

## Related Articles

- [Channel Session Instances](Channel-Session-Instances)
- [Channel Bill Search](Channel-Bill-Search)
- [Channel Scheduling Overview](Channel-Scheduling-Overview)
