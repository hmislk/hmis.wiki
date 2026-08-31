# Manage Appointments

**Path:** Inward > Appointment > Manage Appointment

Use this page to find an existing inward appointment and either **admit** the patient
against it or **edit** its details. Appointments are created on
[Inward Appointments](https://github.com/hmislk/hmis/wiki/Inward-Appointments).

![Appointment Search list, showing a pending room appointment with the Admit and Manage actions](Inward-Manage-Appointments-list.png)

## Searching

| Filter | Notes |
|---|---|
| From Date / To Date | Applied only when both **Appointment No** and **Patient Name** are left empty |
| Appointment No | Partial match; searches across all dates |
| Patient Name | Partial match; searches across all dates |
| Appointment Status | Pending, Complete or Cancel. Leave as **Any Status** to include all |

Click **Search** to load the list. **Download** exports the current list to Excel.
**To Appointment Calendar** opens the room reservation calendar.

The list shows the appointment number, the reserved from/to date and time, the room,
the patient's name, age and gender, the mobile number, and the appointment status.

## Admit

**Admit** opens the *Admit a Patient* screen with the appointment's patient, room
reservation and appointment bill already loaded, so the admission continues from the
booking rather than starting over.

The button requires the `InwardAppointmentAdmission` privilege, and is disabled for
appointments that are already **Cancelled** or **Complete**.

Admission is only offered for room reservations. If the appointment has no room
reservation the page reports *Admission is only applicable for Room Reservations.*

The reservation must also still be current — if the reserved period does not include
today, the page reports *Reservation Expired*. Extend the reservation via **Manage**
before admitting.

## Manage

**Manage** opens the appointment for editing. From there you can change the room,
the reserved from and to date and time, and the referring doctor, then save with
**Update Appointment**. The reserved from date must be in the future and the
reserved to date must be after it.

The same screen carries **Cancel Appointment**, which requires a cancellation reason,
and **Print Appointment** for the reservation receipt.

---

[Back](https://github.com/hmislk/hmis/wiki/Inward)
