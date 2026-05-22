# Inpatient — Room Discharge

Room discharge formally ends the patient's room occupancy. It is performed by ward/nursing staff after the doctor has recorded a clinical discharge. Once room discharge is complete, the patient is no longer shown on the room occupancy board and the final bill can be generated.

**Page:** Admission Profile → Discharge panel → **Room Discharge**  
**XHTML:** `/inward/inward_discharge.xhtml`  
**Controller:** `DischargeController` / `RoomOccupancyController.dischargeFromRoom()`  
**Privilege:** `InwardRoom` (or equivalent discharge privilege)

---

## Prerequisites

Before room discharge is allowed, the system may check (depending on configuration):

- Clinical discharge has been recorded by the doctor (Issue [#19307](https://github.com/hmislk/hmis/issues/19307))
- No pending pharmacy requests are outstanding (Issue [#19308](https://github.com/hmislk/hmis/issues/19308))
- No pending financial transactions

---

## Discharge Form

| Field | Notes |
|---|---|
| Discharge Date/Time | Defaults to current timestamp; can be adjusted |
| Discharge Condition | Optional — state in which patient left (if not already set in clinical discharge) |

---

## What Happens on Discharge

- `patientEncounter.discharged = true`
- `patientEncounter.dateOfDischarge` = discharge timestamp
- The current `PatientRoom` record's end time is set to the discharge timestamp
- The room moves from Occupied to Vacant on the Room Occupancy board
- Timed services (room rent, oxygen, etc.) stop accruing at the discharge timestamp

---

## After Room Discharge

Once room discharge is recorded:

- **Final Bill Generation** becomes available from the Admission Profile
- The BHT status on the billing screens shows as "Discharged"
- The Admission Profile **Clinical Discharge** and **Room Discharge** buttons both reflect completed status

---

## Related Articles

- [Inpatient EHR — Clinical Discharge](Inpatient-EHR-Clinical-Discharge) — clinical discharge precedes room discharge
- [Inpatient — Final Bill Generation](Inpatient-Final-Bill-Generation) — next step after discharge
- [Inpatient — Room Occupancy and Vacancy](Inpatient-Room-Occupancy-and-Vacancy) — room returns to vacancy after discharge
- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard) — discharge controls
