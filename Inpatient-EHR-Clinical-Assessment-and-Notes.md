# Inpatient EHR — Clinical Assessment and Notes

**List page**: `/inward/inward_clinical_assessment_list.xhtml`
**Capture page**: `/inward/inward_clinical_assessment.xhtml`
**Reached from**: [Inpatient Dashboard](Inpatient-Admission-Profile-Dashboard) → Clinical Data → **Clinical Notes**.
**Privilege**: `InpatientClinicalAssessment`
**Controller**: `InpatientClinicalDataController`

Each ward round / clinician visit creates one **clinical assessment** record against the admission. The list page shows them in chronological order; the capture page is where you record a new one.

## The list page

The Assessment List shows every assessment recorded against the current BHT:

| Column | Meaning |
|---|---|
| Date / Time | When the assessment was recorded. |
| Department | Where the assessment was made (the user's logged-in department). |
| BP | Blood pressure as captured (free text, e.g., "120/80"). |
| Temp (°C) | Temperature. |
| PR | Pulse rate. |
| SpO₂ (%) | Oxygen saturation. |
| Summary | First 80 characters of the notes. |
| Actions | **View** opens the assessment in read-only mode. |

Header buttons:

- **Back to Inpatient Dashboard** — returns to the BHT dashboard.
- **New Clinical Assessment** — opens a blank capture page for a fresh assessment.

## The capture page

A single form that records:

- **Vitals** — BP, temperature, pulse rate, SpO₂, weight, height, respiratory rate (where fields exist on the form).
- **Notes** — free-text clinical findings, examination, plan. There is no required structure — write the way your service writes ward-round notes.
- **Linked diagnoses** — diagnoses captured during this assessment (autocomplete against the diagnosis vocabulary).

Header buttons on the capture page:

- **Save** — persists the assessment (disabled if you opened the page in read-only / `viewOnly` mode).
- **Back to Assessment List** — return to the list.
- **Inpatient Dashboard** — quick return to the dashboard.
- **Patient History** — opens the EHR patient profile.
- **Inward Medicines** — opens [Ward Medications](Inpatient-EHR-Ward-Medications) for the *current assessment*. Disabled until the assessment is saved (the medications need an existing assessment to attach to).
- **Discharge Medicines** — same, for [Discharge Medications](Inpatient-EHR-Discharge-Medications). Also disabled until the assessment is saved.

## How "Save" behaves

- Saving a new assessment creates a `PatientEncounter` of type `Clinical_Assessment` linked to the parent admission.
- The created-by user, department, and timestamp are recorded automatically — you don't type those.
- Editing an existing assessment updates the same record; an audit trail of who saved last is kept.

## Read-only mode

When you open an assessment from the list as **View**, the controller sets `viewOnly = true`. The **Save** button is disabled. Use this mode to inspect older assessments without risk of accidentally overwriting them.

## What you can do *from* an assessment

The assessment page is a hub:

- Add ward medications (linked to this assessment) — see [Ward Medications](Inpatient-EHR-Ward-Medications).
- Add discharge medications — see [Discharge Medications](Inpatient-EHR-Discharge-Medications).

## What is **not** captured here

- A formal Glasgow-coma-scale / pain-score / structured nursing template — the assessment is single vital-signs + free-text.
- A medication administration record (which doses were given, by whom, at what time) — that is currently not separately captured. See [Inpatient EHR Overview](Inpatient-EHR-Overview).
- An allergy check on any medications added — see [Allergies](Inpatient-EHR-Allergies).

## See also

- [Inpatient EHR Overview](Inpatient-EHR-Overview)
- [Inpatient EHR — Ward Medications](Inpatient-EHR-Ward-Medications)
- [Inpatient EHR — Discharge Medications](Inpatient-EHR-Discharge-Medications)
- [Inpatient EHR — Clinical Discharge](Inpatient-EHR-Clinical-Discharge)
- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard)
