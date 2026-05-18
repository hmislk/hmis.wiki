# Inpatient EHR — Ward Medications

**Capture page**: `/inward/inward_ward_medicines.xhtml` (also: `/inward/inward_assessment_inward_medicines.xhtml` for the assessment-linked view)
**Timeline view**: `/inward/inward_ward_medicines_timeline.xhtml`
**Reached from**: [Inpatient Dashboard](Inpatient-Admission-Profile-Dashboard) → Clinical Data → **Ward Medications**, or from inside a [Clinical Assessment](Inpatient-EHR-Clinical-Assessment-and-Notes) using the **Inward Medicines** button.
**Privilege**: `InpatientClinicalAssessment`
**Controller**: `InpatientClinicalDataController`

This is where ward medications (the patient's inpatient prescription list) are recorded.

## Add a medication

The capture form has one row of inputs:

| Field | Notes |
|---|---|
| Medicine | Autocomplete against the pharmaceutical item list (`pharmaceuticalItemController.completeItem`). Minimum 4 characters; up to 10 results. |
| Dose | Numeric. The value as the clinician wrote it (e.g., 500, 10, 1). |
| Dose unit | mg / ml / tablet / drop / etc. — populated based on the selected medicine where defined. |
| Route | Oral / IV / IM / SC / PR / Inhaled / etc. (where present in the form). |
| Frequency | bd / tds / qid / prn / specific times, depending on what the form supports. |
| Duration / Quantity | Total days or total quantity to issue. |
| Comments | Free text — "after food", "withhold if BP < 100/60", etc. |

Press **Add Medicine** to append the row to the medication list. The new row appears in the medications table below.

## Editing and removing

- Each row in the medication table has an inline remove (×) link to take it out of the prescription.
- To change a dose / frequency / duration, remove the row and add a fresh one — there is no in-place edit of an existing prescribed medicine.

## Save

The ward medication list is part of the parent clinical assessment / admission encounter, so it persists when you save the surrounding assessment (or when you press the explicit Save button on the medications page).

## Timeline view

The timeline page (`inward_ward_medicines_timeline.xhtml`) gives a chronological view of all ward medications across the admission — useful for handover, ward rounds, or pre-discharge review. It is read-only and lists each medication with the date/time first prescribed.

## Issuing to the patient (pharmacy)

Recording a ward medication on this page is **only the prescription** — the drug is not deducted from pharmacy stock until it is issued.

Two issue flows are available:

- **Nurse-initiated request to pharmacy** — see [Request Medicine from Pharmacy](Request-Medicine-from-Pharmacy) (ward staff raise the request; pharmacy issues against it).
- **Pharmacy direct issue to BHT** — see [Direct Issue to BHTs from Pharmacy](Direct-Issue-to-BHTs-from-Pharmacy).

Both add a billable line to the BHT and reduce stock.

## What is **not** captured

- **A Medication Administration Record (MAR)** — when each dose is actually given to the patient. The ward medication list says "Frusemide 40 mg bd"; the system does **not** then track that the 8am dose was given by nurse X at 08:05 and the 8pm dose by nurse Y at 20:10.
- **Allergy / interaction checks** — adding a medicine here does not check against the patient's allergy list or against existing medications.
- **Stop dates / auto-archive** — there is no automatic "drug stopped on day N" timer; you remove rows manually when the order is discontinued.

These are planned improvements — see [Inpatient EHR Overview](Inpatient-EHR-Overview).

## See also

- [Inpatient EHR Overview](Inpatient-EHR-Overview)
- [Inpatient EHR — Clinical Assessment and Notes](Inpatient-EHR-Clinical-Assessment-and-Notes)
- [Inpatient EHR — Discharge Medications](Inpatient-EHR-Discharge-Medications)
- [Inpatient EHR — Allergies](Inpatient-EHR-Allergies)
- [Direct Issue to BHTs from Pharmacy](Direct-Issue-to-BHTs-from-Pharmacy)
- [Request Medicine from Pharmacy](Request-Medicine-from-Pharmacy)
