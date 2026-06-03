# Rapid Temporary A&E Admission

## Overview

A **Rapid / Temporary A&E Admission** allows emergency staff to get a patient into the system immediately, even when full demographic details (NIC, address, full name, date of birth) are not yet available. The admission is saved with a `RAPID_TEMP_AE` flag, which signals to other staff that the patient record is incomplete and needs to be followed up.

The patient's Registration Source is recorded as **Walk-in** (they physically arrived at the facility). The `RAPID_TEMP_AE` flag is at the encounter level — it describes the state of the registration, not the identity of the patient.

---

## When to Use This

Use the Rapid Temp A&E workflow when:

- A patient arrives at the Emergency / A&E department and needs to be admitted immediately
- Full patient identification is not available at the time of admission (e.g. unconscious patient, unknown person)
- Staff need a BHT number and a system record created without delay
- Complete demographic details will be filled in once the patient is stabilised or identified

Do **not** use this as a routine shortcut to skip entering known patient details.

---

## How to Create a Rapid Temp A&E Admission

**Path:** Main Menu → Inward → Admit a Patient

1. Open the admission form as normal
2. Enter whatever patient details are available (even a partial name or approximate age)
3. Fill in the clinical admission details (consultant, date/time, ward)
4. Click the secondary **"Rapid / Temp Admit (A&E)"** button (separate from the primary Admit button)
5. The admission is saved with the `RAPID_TEMP_AE` flag and a BHT number is generated

> A warning banner will be displayed on the resulting admission profile: **"Temporary A&E admission — demographics incomplete. Please update patient details."**

---

## Completing the Registration

Once the patient is identified and demographics are available:

1. Open the admission profile
2. Click the **"Complete Registration"** button in the warning banner
3. The system navigates to the Patient Edit page with a contextual reminder to fill in NIC, full name, address, and date of birth
4. Enter the complete details and save the patient record
5. Return to the admission profile and click **"Mark as Complete"**
6. The `RAPID_TEMP_AE` flag is replaced with `STANDARD` and the warning banner disappears

---

## If the Patient Turns Out to Be a Duplicate

If, after creating a temporary registration, you find that the patient already exists in the system:

1. Use the **Change Patient for Admission** feature to reassign the admission to the existing patient record
2. Retire the temporary patient record using the standard patient retire mechanism
3. The admission is now correctly linked to the real patient and the flag can be updated to `STANDARD`

See [Change Patient for Admission](https://github.com/hmislk/hmis/wiki/Inward/Change-Patient-for-Admission) for step-by-step instructions.

---

## How It Appears in the System

### Admission Profile page

- A prominent **amber/yellow warning banner** is displayed stating that demographics are incomplete
- **"Complete Registration"** and **"Mark as Complete"** action buttons are shown
- A **"Temp A&E"** badge is shown in the patient summary panel

### Admissions Search

- A **"Temp A&E"** badge appears in the search results list
- Supervisors can filter admissions by the `encounterRegistrationFlag` field to find all pending temporary registrations and track follow-up completion

### Patient Profile

- The patient's Registration Source badge shows **"Walk-in"** (they arrived physically at the facility)
- No special patient-level flag is set — the incomplete-demographics state is tracked at the encounter level

---

## Administrator Notes

- The `encounterRegistrationFlag` field on `patientencounter` stores `RAPID_TEMP_AE` for these admissions
- The enum class is `com.divudi.core.data.inward.EncounterRegistrationFlag`
- Filtering by `encounterRegistrationFlag` in admissions search is available to all users with admissions search access
- No configuration key is required — the feature is always available
- `patient.registrationSource` is set to `WALK_IN` for patients created via this workflow (they physically walked/arrived)

---

## Related Articles

- [Admit a Patient](https://github.com/hmislk/hmis/wiki/Admit-a-Patient)
- [Change Patient for Admission](https://github.com/hmislk/hmis/wiki/Inward/Change-Patient-for-Admission)
- [Patient Registration Source](https://github.com/hmislk/hmis/wiki/Patient-Registration-Source)
- [On Admission Death](https://github.com/hmislk/hmis/wiki/On-Admission-Death)
- [Preventing Duplicate Patient Records](https://github.com/hmislk/hmis/wiki/Preventing-Duplicate-Patient-Records)
- [Inpatient Admission Profile Dashboard](https://github.com/hmislk/hmis/wiki/Inpatient-Admission-Profile-Dashboard)
