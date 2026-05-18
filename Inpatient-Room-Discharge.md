# Inpatient — Room Discharge

**Page**: `/inward/inward_discharge.xhtml`
**Menu**: Inpatient → Search / dashboard route → **Discharge** button.
**Controller**: `DischargeController`
**Privilege**: `InwardRoomDischarge`

Room discharge is the **physical-bed-release** event: it marks the moment the patient leaves the room and the bed becomes available for another admission. It does not generate a final bill on its own — that is a separate step (see [Final Bill Generation](Inpatient-Final-Bill-Generation)).

## When to do it

- The patient is medically fit (clinical discharge done — see [Clinical Discharge](Inpatient-EHR-Clinical-Discharge)).
- The patient is leaving the bed *now*, or has just left.
- Any pending bills, deposits, or pharmacy issues will be settled before the final bill is generated.

Do **not** room-discharge while the patient is still in the bed — timed services (room rent, oxygen, etc.) stop accruing the moment the room discharge timestamp is set.

## What room discharge does

1. Sets `PatientRoom.discharged = true` on the current room record, with discharge timestamp = now.
2. Sets `admission.discharged = true`.
3. Releases the bed — it now appears as vacant in [Room Occupancy and Vacancy](Inpatient-Room-Occupancy-and-Vacancy).
4. Stops all **timed services** that were accruing against the BHT (room rent, oxygen, monitoring, etc.).
5. Triggers any pending-payment / pending-transaction validation (see [#19307](https://github.com/hmislk/hmis/issues/19307) and [#19308](https://github.com/hmislk/hmis/issues/19308)) — the system warns you if there are unfinalised service bills or pending pharmacy issues that should be settled first.

## Where to do it from

Three entry points:

| Entry point | Use when |
|---|---|
| [Room Occupancy](Inpatient-Room-Occupancy-and-Vacancy) → **Discharge from Room** button | You're managing several wards from the ward-clerk view. |
| Inpatient Dashboard → Room Management → **Room Details** → discharge action | You're already in the admission. |
| Inward search → open the admission → discharge | Coming from the admissions search list. |

The underlying action is the same in all three.

## Cancel a room discharge

If you discharged the wrong patient, or the patient was wheeled back into the bed, use **Cancel Discharge from Room** on the [Room Occupancy](Inpatient-Room-Occupancy-and-Vacancy) page. This:

- Sets `PatientRoom.discharged = false` again.
- Removes the discharge timestamp.
- Sets `admission.discharged = false`.
- Resumes timed-service accrual.

This works only as long as no other patient has been admitted to the same room in the meantime.

## What room discharge does **not** do

- It does not generate the final bill — see [Final Bill Generation](Inpatient-Final-Bill-Generation).
- It does not collect any payment — see [Final Bill Payment](Inpatient-Final-Bill-Payment).
- It does not mark `clinicallyDischarged` — that flag is set only via [Clinical Discharge](Inpatient-EHR-Clinical-Discharge).
- It does not cancel pending pharmacy issue requests against the BHT. Resolve those separately.

## See also

- [Inpatient EHR — Clinical Discharge](Inpatient-EHR-Clinical-Discharge)
- [Inpatient — Final Bill Generation](Inpatient-Final-Bill-Generation)
- [Inpatient — Final Bill Payment](Inpatient-Final-Bill-Payment)
- [Inpatient — Room Occupancy and Vacancy](Inpatient-Room-Occupancy-and-Vacancy)
- [Inpatient — Discharge Summary and Diagnosis Card](Inpatient-Discharge-Summary-and-Diagnosis-Card)
