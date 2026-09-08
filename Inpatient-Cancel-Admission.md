# Inpatient — Cancel Admission

Cancelling an admission voids the BHT and removes the patient from the active admission list. This is used when an admission was created in error and no clinical or financial activity has occurred against it.

**Entry point:** Admission Profile Dashboard → Edit Admission → Cancel Admission  
**Controller:** `BhtEditController.navigateToCancelAdmission()`  
**Privilege:** `InwardAdmissionsEditAdmission`

---

## When Cancellation Is Allowed

An admission can only be cancelled if:

- No service bills have been posted against the BHT
- No pharmacy issues have been made to the BHT
- No final bill has been generated
- No deposit payments have been collected

If any of these conditions are not met, the system will block the cancellation and display an appropriate message. Reverse or cancel the dependent transactions first before attempting to cancel the admission.

**Automatic admission charges are the exception.** Charges billed automatically at admission (see [Admin — Inpatient Automatic Admission Charges](Admin-Inpatient-Automatic-Admission-Charges)) do not have to be cancelled by hand first — cancelling the admission reverses them for you.

One of those charge bills can still block the cancellation if it genuinely may not be reversed: it has been checked, it has already been returned, or a doctor payment has been made against it. The message names the bill and the reason. Resolve that first, then cancel the admission.

---

## What Cancellation Does

- Reverses any automatic admission charges with contra-bills, before anything else is touched
- Sets the admission (`PatientEncounter`) status to cancelled
- Releases the room back to vacancy
- Removes the patient from the room occupancy board
- The BHT number is retired and will not be reused

The BHT record itself is retained in the database for audit purposes — cancellation does not delete data.

---

## Reason for Cancellation

The system prompts for a reason before completing the cancellation. The reason is recorded in the audit log along with the user's identity and timestamp.

---

## Related Articles

- [Inpatient — Edit Admission Details](Inpatient-Edit-Admission-Details) — correct admission fields without cancelling
- [Inpatient — Admit a Patient](Inpatient-Admit-a-Patient) — create a new admission after cancelling an erroneous one
- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard) — central dashboard for the BHT
- [Admin — Inpatient Automatic Admission Charges](Admin-Inpatient-Automatic-Admission-Charges) — charges reversed automatically when an admission is cancelled
