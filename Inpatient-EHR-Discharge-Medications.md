# Inpatient EHR — Discharge Medications

Discharge medications are the take-home prescriptions written for the patient at the time of discharge. They are distinct from ward medications (drugs given during the stay) and appear on the printed discharge summary.

**Page:** Admission Profile → Clinical Data → **Discharge Medications**, or from inside a Clinical Assessment → **Discharge Medicines** tab  
**XHTML:** `/inward/inward_assessment_discharge_medicines.xhtml`  
**Controller:** `InpatientClinicalDataController`  
**Field:** `dischargeMedicine` / `dischargeMedicines`  
**Privilege:** `InpatientClinicalAssessment`

---

## Adding a Discharge Medication

| Field | Required | Notes |
|---|---|---|
| Medicine | Yes | Auto-complete search across the pharmaceutical item master (minimum 4 characters) |
| Dose | No | Numeric value |
| Dose Unit | No | Selected from units available for the chosen medicine |
| Frequency | No | e.g., Once daily, Three times daily |
| Duration | No | Numeric value |
| Duration Unit | No | Days, weeks, etc. |
| Indoor / Outdoor | Auto | Discharge medications are marked `indoor = false` (outdoor prescription) |

Click **Add**. The allergy check fires — if the prescribed drug's VTM matches a recorded patient allergy, a yellow **ALLERGY ALERT** growl is shown.

The prescription is saved as a `ClinicalFindingValue` with `clinicalFindingValueType = DischargeMedicine`.

---

## Discharge Medications List

The page shows all discharge medications added so far:

| Column | Content |
|---|---|
| Medicine | Formatted prescription (drug name, dose, frequency, duration) |
| Prescribed By | Clinician who added the prescription |
| Prescribed At | Date and time |
| Action | Remove |

---

## On the Discharge Summary

Discharge medications appear in the **Discharge Summary Letter** and the printed **Diagnosis Card** under the "Discharge Rx" section. The template uses the `{drx}` placeholder which is populated by the discharge medicines list.

---

## Navigation

- **Back to Assessment** — return to the parent clinical assessment
- **Assessment List** — return to the assessment list
- **Inpatient Dashboard** — return to the Admission Profile
- **Inward Medicines** — switch to the ward medications view

---

## Related Articles

- [Inpatient EHR — Ward Medications](Inpatient-EHR-Ward-Medications) — medications during the stay
- [Inpatient EHR — Clinical Discharge](Inpatient-EHR-Clinical-Discharge) — formal clinical discharge with diagnoses
- [Inpatient — Discharge Summary and Diagnosis Card](Inpatient-Discharge-Summary-and-Diagnosis-Card) — printing the discharge summary
- [Inpatient EHR — Allergies](Inpatient-EHR-Allergies) — allergy check at prescribing
