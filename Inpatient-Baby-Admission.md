# Inpatient — Baby Admission

Baby admission creates a **child BHT** linked to the mother's existing admission. It is used when a newborn needs to be formally admitted as a separate patient (with their own BHT, clinical record, and final bill) while remaining associated with the mother's admission episode.

**Page:** `Inpatient Admission Profile → Admit Baby`  
**XHTML:** `/inward/inward_admission_child.xhtml`  
**Controller:** `AdmissionController.navigateToAddBabyAdmission()`  
**Entry point:** Button on the mother's Admission Profile Dashboard

---

## When to Use

Use this flow when a newborn requires:

- Their own BHT and billing record (e.g., NICU admission, paediatric specialist care)
- Separate pharmacy dispensing (e.g., neonatal medications billed to the baby's account)
- A distinct discharge date from the mother

For a routine delivery where the baby shares the mother's room and has no independent charges, a separate baby admission may not be necessary.

---

## Relationship to the Mother's Admission

The baby's `PatientEncounter` record carries a `parentEncounter` reference pointing to the mother's BHT. This link:

- Is visible on the mother's Admission Profile as a "Baby Admissions" panel
- Allows staff to navigate between the mother's and baby's dashboards
- Ties both admissions together in clinical reporting

---

## Baby Admission Form Fields

The form is identical to the standard admission form with the following differences:

| Field | Notes |
|---|---|
| Patient | Select or register the baby as a separate patient record |
| Admission Type | Usually a paediatric or neonatal type |
| BHT | Auto-generated per the selected admission type's sequence |
| Consultant | The paediatrician or neonatologist in charge |
| Medical Officer | Admitting officer |
| Room | **Optional** — leave blank to have the baby stay in the mother's room (the default for a routine delivery); select a room only when the baby needs one of their own (e.g. NICU) |
| Parent Admission | Pre-populated from the mother's BHT — links the records |

---

## Birth Time Capture

> **Note:** Explicit birth time capture for the baby admission is a known pending improvement (Issue [#19297](https://github.com/hmislk/hmis/issues/19297)). Currently, the admission date/time field serves as the proxy for birth time.

---

## Submitting the Baby Admission

Click **Admit**. The controller calls `AdmissionController.saveSelected()`, which:

1. Validates all required fields
2. Creates the baby's `PatientEncounter` with `parentEncounter` set to the mother's BHT
3. Assigns a room only if one was selected; otherwise the baby's `currentPatientRoom` stays unset and the baby is understood to be staying in the mother's room
4. Redirects to the baby's **Admission Profile Dashboard**

The **Inpatient Dashboard** button on the form returns to the mother's profile without creating a baby admission.

![Admit a Baby form, room field left blank](images/23509-baby-admission-form.png)

*A room-less baby admission — "Room No" is marked optional and left blank; the baby stays in the mother's room.*

---

## Opening the Baby's Dashboard

The baby has its own **Admission Profile Dashboard**, reached the same way as any other BHT:

- **From the mother** — the "Baby Admissions" panel on her Admission Profile lists every baby linked
  to her BHT; click one to open it. The baby's dashboard carries a **Baby Admission — Mother: …**
  tag at the top and a **Mother's Inpatient Profile** button to go back.
  The panel appears however the mother's dashboard is opened, including from her Interim Bill's
  **Inpatient Dashboard** button.

  ![Baby Admissions panel on the mother's Inpatient Dashboard](images/24749-mother-dashboard-baby-admissions.png)

  *The mother's dashboard lists her baby admission; click it to open the baby's dashboard. Baby BHT
  number redacted.*
- **From Admissions Search** — *Inpatient → Search → Admissions*, search the baby's BHT number, then
  click the bed icon in the **Actions** column.

![Baby's Inpatient Dashboard opened from Admissions Search](images/23577-baby-dashboard-from-search.png)

*The baby's dashboard: the "Baby Admission — Mother: …" tag names the mother's BHT, and Room
Management correctly shows "Not admitted to any room".*

A room-less baby reaches its dashboard by both routes regardless of how the option "Patient
admission and room assignment are simultaneous processes." is set — the room-assignment step that
other admissions are sent through first does not apply to a baby, because the baby stays in the
mother's room. See [Inpatient — Admissions Search](Inpatient-Admissions-Search).

---

## NIC and Phone Number Are Not Required for a Baby

If your hospital has turned on "Patient NIC is Required in Patient Admission" or "Patient Phone Number is Required in Patient Admission" (**Administration → Manage Institutions → Preferences → Application Options**) so that adult admissions must have these details, a baby admission is exempted from both — a newborn has no NIC of their own yet, and a phone number can be filled in later once staff use **Copy Address & Phone to Baby** with the mother's number, or filled in from the baby's own admission-profile edit page. Both checks still apply normally to non-baby admissions.

![Printed baby admission confirmation with Room and Mobile No left blank](images/23509-baby-admission-no-phone-required.png)

*Baby admission confirmation: Room and Mobile No are both blank, and the admission still went through even with "Patient Phone Number is Required in Patient Admission" turned on.*

---

## Adding Services and Settling the Bill for a Room-less Baby

A baby admitted with no room of their own (the common case above) can still have services and investigations added and the bill settled normally from **Inward Add Services**, exactly like any other BHT — the billing department falls back to the baby's own admitting department instead of a room's when no room is assigned. (Prior to issue [#23509](https://github.com/hmislk/hmis/issues/23509), adding a service to a room-less baby admission incorrectly failed with "Please Set Room or Bed For This Patient".)

![Service added to a room-less baby admission with no error](images/23509-baby-service-added-no-room.png)

*X RAY added to a room-less baby's BHT — no room-required error.*

![Settled bill for a room-less baby admission](images/23509-baby-bill-settled.png)

*The baby's bill settles normally, billed to the RADIOLOGY department resolved from the encounter rather than a room.*

## Discharging the Mother While a Baby Admission Is Open

The baby's charges are billed on the mother's interim and final bill. The mother's administrative discharge (the **Discharge** button on her [Interim Bill](Finance-Inpatient-Interim-Bills)) is therefore blocked until every baby admission under her has been **nursing discharged**:

> *Cannot discharge the mother: baby admission BHT/... has not been nursing discharged. Complete the baby's nursing discharge first.*

![Discharge on the mother's interim bill blocked because her baby admission has not been nursing discharged](images/24743-mother-discharge-blocked-by-baby.png)

*The mother's discharge is refused and the baby's BHT is named. Baby BHT number redacted.*

To proceed:

1. Open the baby's dashboard from the mother's **Baby Admissions** panel (or **Inward → Admissions → Edit Admission Details** → baby → **Inpatient Dashboard**).
2. Click **Nursing Discharge** and confirm it. A room-less baby needs no room discharge.
3. Return to the mother's interim bill and click **Discharge** again.

The baby's physical discharge still follows the mother's administrative discharge, as before.

## Related Articles

- [Inpatient — Admit a Patient](Inpatient-Admit-a-Patient) — standard adult/paediatric admission flow
- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard) — the dashboard opened after admission
- [Inpatient — Admissions Search](Inpatient-Admissions-Search) — finding the baby's BHT and opening its dashboard
