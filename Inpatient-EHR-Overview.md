# Inpatient EHR — Overview

The Inpatient EHR (Electronic Health Record) section captures clinical information on an admitted patient: allergies, vital signs, clinical assessments / progress notes, prescriptions (ward medications), discharge medications, the clinical discharge record, and supporting clinical data (investigations, images, drug chart, diagnosis card).

All EHR pages here are scoped to one admission (one BHT). They are reached from the **Clinical Data** panel of the [Inpatient Dashboard](Inpatient-Admission-Profile-Dashboard).

## What's stored where

| EHR record | Underlying entity | Created from |
|---|---|---|
| Allergies | `ClinicalFindingValue` on the patient (not the admission) | Admission form, dashboard "Manage Allergies", or the patient's EHR profile |
| Clinical assessment (vitals + notes) | `PatientEncounter` of type `Clinical_Assessment` linked to the parent admission | [Clinical Assessment](Inpatient-EHR-Clinical-Assessment-and-Notes) page |
| Ward medications | `Prescription` rows linked to a clinical assessment | [Ward Medications](Inpatient-EHR-Ward-Medications) page |
| Discharge medications | `Prescription` rows linked to the clinical-discharge record | [Discharge Medications](Inpatient-EHR-Discharge-Medications) page |
| Clinical discharge | One `PatientEncounter` of type `Clinical_Discharge` plus diagnoses + summary text | [Clinical Discharge](Inpatient-EHR-Clinical-Discharge) page |
| Investigations, images, drug chart, diagnosis card | Generated views over existing bills / orders / EHR entities | [Clinical Data — Investigations, Images, Diagnosis Card](Inpatient-EHR-Clinical-Data-Investigations-Images-Diagnosis-Card) page |

The same patient's longitudinal record (across all admissions and visits) is the **EMR / EHR patient profile** — see [Electronic Health Record (EHR)](Electronic-Health-Record-(EHR)) and [EHR — Introduction](EHR-‐-Introduction).

## Privileges

| Privilege | Gates |
|---|---|
| `InpatientClinicalAssessment` | Creating / editing clinical assessments, ward medications, discharge medications |
| `InpatientClinicalDischarge` | Recording / confirming clinical discharge ([PR #19658](https://github.com/hmislk/hmis/pull/19658)) |
| `NursingWorkBench` | Nursing workbench (a single page that surfaces several of the above) |

Read-only viewing of the same pages is implicitly available to anyone with the Inpatient privileges (`Inward`, `InwardAdmissions`) — they will see the data but the **Save** button is disabled (`viewOnly` mode in `InpatientClinicalDataController`).

## Typical EHR flow during a stay

```
On admission   →  Allergies, primary reason, initial assessment.
During stay    →  New Clinical Assessment per ward round (vitals + notes).
                 Ward Medications attached to each assessment when prescribed.
                 Investigation orders + results captured (see Clinical Data view).
Approaching    →  Discharge Medications drafted.
discharge      →  Clinical Discharge record: condition, diagnoses, summary.
                 Once saved, admission.clinicallyDischarged = true.
After discharge→  Room Discharge → Final Bill (see Inpatient-Room-Discharge).
                 Diagnosis Card / Discharge Summary print
                 (see Inpatient-Discharge-Summary-and-Diagnosis-Card).
```

## What is **not** in the EHR today

These appear in inpatient-EHR product brochures elsewhere but are **not** present in HMIS as working features. Do not promise them to end users.

- **Drug-drug interaction (DDI) checking** — adding a medication does not look up interactions against the patient's current medication list.
- **Allergy auto-check** — the allergy list is shown to clinicians but the system does not block or warn when a prescribed drug overlaps with a recorded allergy.
- **Critical value alerts** — investigations carry results, but there is no automatic flag/alert when a result is outside a critical threshold.
- **Care protocol reminders** — there is no protocol-library / decision-support layer that pushes reminders to the user.
- **Structured Medication Administration Record (MAR)** — prescriptions exist; per-dose-administered timestamps are not separately captured.
- **Structured nursing care plan** — assessments accept free-text and basic vitals, but there is no formal nursing care-plan template.

A user-friendly way to describe the current state: HMIS captures clinical *records* but does not yet perform clinical *checks*. The clinician remains the gatekeeper.

## See also

- [Inpatient EHR — Allergies](Inpatient-EHR-Allergies)
- [Inpatient EHR — Clinical Assessment and Notes](Inpatient-EHR-Clinical-Assessment-and-Notes)
- [Inpatient EHR — Ward Medications](Inpatient-EHR-Ward-Medications)
- [Inpatient EHR — Discharge Medications](Inpatient-EHR-Discharge-Medications)
- [Inpatient EHR — Clinical Discharge](Inpatient-EHR-Clinical-Discharge)
- [Inpatient EHR — Clinical Data (Investigations / Images / Diagnosis Card)](Inpatient-EHR-Clinical-Data-Investigations-Images-Diagnosis-Card)
- [Inpatient Nursing Workbench](Inpatient-Nursing-Workbench)
- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard)
