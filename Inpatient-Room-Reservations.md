# Inpatient — Room Reservations

**Page**: `/inward/inward_reservations_schedule_calendar.xhtml`
**Menu**: Inpatient → Appointment → **Room Reservations**
**Privilege**: `InwardRoomRoomOccupency`
**Controller**: `InwardReservationController`

This page shows pre-booked room reservations on a calendar so the front desk can avoid double-booking rooms when an inward appointment is converted to an admission.

## How the page is organised

The screen is a single full-width calendar (PrimeFaces `<p:schedule>`).

A toolbar at the top:

- **From / To** date-time pickers — the window to load reservations for.
- **Status** dropdown — Any Status, or one of the reservation/appointment statuses (Pending, Confirmed, Cancelled, etc.).
- **Find Reservations** button — reloads the calendar with the chosen filters.

Each calendar event represents one room reservation, drawn as a coloured block across the day(s) it covers. Clicking an event opens a popup with the patient, BHT (if already admitted), room, and reservation status.

## Where reservations come from

Reservations are created from the [Inward Appointments](Inward-Appointments) flow when a patient is pre-booked for an inpatient stay. The appointment carries a target room and a target admission date/time; that pair appears here as one calendar event.

A reservation is consumed (closed) when:

- The patient is admitted through [Appointment Admission](Inward-Appointments) — the reservation links to the new BHT.
- The appointment is cancelled — see [#20187](https://github.com/hmislk/hmis/issues/20187) for a historical issue where reservations were not showing in this calendar.

## Visibility limits

- The calendar shows only the reservations the logged-in user is allowed to see (typically scoped by department / institution).
- The status filter is the only built-in way to focus on, e.g., only Confirmed bookings.
- The calendar does **not** flag overlap conflicts — two reservations on the same room at the same time are both drawn, side by side. There is no automated overlap-blocking rule today.

## See also

- [Inward Appointments](Inward-Appointments)
- [Inpatient — Room Occupancy and Vacancy](Inpatient-Room-Occupancy-and-Vacancy)
- [Inpatient — Admit a Patient](Inpatient-Admit-a-Patient)
