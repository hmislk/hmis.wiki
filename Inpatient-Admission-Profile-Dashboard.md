# Inpatient Admission Profile (Dashboard)

**Page**: `/inward/admission_profile.xhtml`
**Reached from**: any page that selects a BHT (room occupancy, admission search, baby admission link, etc.), or directly via the URL after picking an admission.
**Controller method**: `BhtSummeryController.navigateToInpatientProfile()`.

This is the **central hub** for one admission. From here the user navigates out to every action that can be taken on the BHT — clinical, financial, pharmacy, surgical, reporting. After most workflows the user is returned to this page.

## Header

- **Back to Search Admission** (privilege `InwardSearch`) — back to the admissions search list.
- **Nursing WorkBench** (privilege `NursingWorkBench`) — opens the nursing workbench prefilled with this admission.

## Panels

The dashboard is a grid of panels. They are not all visible to every role; rendering depends on privileges, payment method, and discharge state.

### Column 1 — Patient context

| Panel | Contents |
|---|---|
| Patient Details | Name with title, gender, age, mobile, phone, NIC. |
| Admission Details | BHT number, admission date/time, admission type, consultant, MO, room, payment method, claimable flag. |
| Allergies | Banner list. "No known allergies" if empty. Manage with the **Manage Allergies** button (see [Allergies](Inpatient-EHR-Allergies)). |

### Column 2 — Admission, Billing, Services, Rooms

**Admission panel**

- Edit Admission — see [Edit Admission Details](Inpatient-Edit-Admission-Details).
- Edit Patient Details — opens the patient edit page.
- Edit Payment Details — payment method / credit company / claimable.
- Manage Allergies — see [Allergies](Inpatient-EHR-Allergies).
- Cancel Admission — see [Cancel Admission](Inpatient-Cancel-Admission).
- Add Baby Admission (only on mother admissions where the mother is not yet discharged) — see [Baby Admission](Inpatient-Baby-Admission). If baby admissions already exist, each one is listed and clickable here.
- Mother's Inpatient Profile (only on baby admissions).

**Billing panel** (hidden for baby admissions whose parent has not been billed)

- Interim Bill / Provisional Bill (depending on stage) — see [Interim Bill](Intrim-Bill).
- Final Bill — appears once the admission is discharged **and** payment finalised.
- Payments — opens the inward payment page.
- Estimated Bill — see Interim Bill estimate page.

**Services panel**

- Add Services & Investigations — see [Add Services and Investigations](Add-services-and-Investigations).
- Add Outside Charges — see [Add Outside Charges](Add-Outside-Charges).
- Add Professional Fees — see [Add Professional Fee](Add-Professional-Fee).
- Add Estimated Professional Fee — see [Add Estimated Professional Fee](Add-Estimated-Professional-Fee).
- Add Timed Services — see [Add Timed Services](Add-TImed-Services-‐-Inward).

**Room Management panel**

- Room Details — current room and history of room moves.
- Room Change — see [Room Change](Inpatient-Room-Change-and-Guardian-Room-Change).
- Guardian Room Change — same article.
- Initiate Transfer (privilege `InwardRoomTransferInitiate`) — start a transfer to another ward / department. See [Patient Transfer Between Wards](Inpatient-Patient-Transfer-Between-Wards).
- Accept Patients (privilege `InwardRoomPatientAccept`) — accept patients transferred in to the current user's department.

### Column 3 — Surgeries, Clinical Data

**Surgeries panel**

- Lists existing surgeries on the BHT, each with a "View" eye icon that opens the theatre [surgery workbench](https://github.com/hmislk/hmis/wiki/) for that surgery.
- Add Surgeries — visible only while the admission is not finalised.
- Manage Surgeries — opens the surgery list.

**Clinical Data panel**

- Patient History — opens the patient's longitudinal record.
- Clinical Notes — opens the [Clinical Assessment list](Inpatient-EHR-Clinical-Assessment-and-Notes).
- Ward Medications — [Ward Medications](Inpatient-EHR-Ward-Medications).
- Plus jump-offs to the [Clinical Discharge](Inpatient-EHR-Clinical-Discharge), [Investigations / Images / Drug Chart / Diagnosis Card](Inpatient-EHR-Clinical-Data-Investigations-Images-Diagnosis-Card).

## Field meanings

A few fields on the dashboard are signal-bearing and not just display:

- **`discharged`** — true once the patient is discharged from the room. Drives the "Final Bill" vs "Interim Bill" button toggle.
- **`paymentFinalized`** — true once the final bill payment has been settled. Once true, most "Add …" buttons disable themselves.
- **`clinicallyDischarged`** — true once the consultant has clinically discharged the patient (see [Clinical Discharge](Inpatient-EHR-Clinical-Discharge)). Independent from `discharged`.
- **`parentEncounter`** — set on baby admissions; links them back to the mother's admission.

## What's intentionally not on this page

- A real-time bed-map view with colors — not available; bed visibility is provided by the [Room Occupancy and Vacancy](Inpatient-Room-Occupancy-and-Vacancy) tables instead.
- A MAR (medication administration record). Ward medications are recorded as prescriptions; per-dose-given timestamps are not captured.
- A clinical decision support alert area (drug-drug interaction, lab critical values, protocol reminders). The Allergies panel is purely display.

## See also

- [Inpatient Module Overview](Inpatient-Module-Overview)
- [Inpatient — Admit a Patient](Inpatient-Admit-a-Patient)
- [Inpatient EHR Overview](Inpatient-EHR-Overview)
- [Inpatient — Room Discharge](Inpatient-Room-Discharge)
- [Inpatient — Final Bill Generation](Inpatient-Final-Bill-Generation)
