# Inpatient EHR — Ward Medications

Ward medications are the prescriptions written for a patient during their inpatient stay — the drugs they receive while admitted in the ward. They are distinct from discharge medications (take-home) and from pharmacy direct-issue records (which are the dispensing events).

**Page (admission-wide):** Admission Profile → Clinical Data → **Ward Medications**  
**Page (per-assessment):** Clinical Assessment → **Inward Medicines**  
**Page (timeline):** Admission Profile → Clinical Data → **Medicine Timeline**  
**XHTML:** `/inward/inward_ward_medicines.xhtml`, `/inward/inward_assessment_inward_medicines.xhtml`, `/inward/inward_ward_medicines_timeline.xhtml`  
**Controller:** `InpatientClinicalDataController`  
**Field:** `admissionWardMedicine` / `admissionWardMedicines`  
**Privilege:** `InpatientClinicalAssessment`

---

## Adding a Ward Medication

From the Ward Medications page:

| Field | Required | Notes |
|---|---|---|
| Medicine | Yes | Auto-complete search across the pharmaceutical item master (minimum 4 characters). Search returns VMP/AMP/generic items. |
| Dose | No | Numeric value |
| Dose Unit | No | Selected from units available for the chosen medicine |
| Frequency | No | e.g., Once daily, Twice daily, 8-hourly |
| Duration | No | Numeric value |
| Duration Unit | No | Days, weeks, etc. |

Click **Add**. Before saving, the system runs `getAllergyWarning()` — if the prescribed drug's VTM matches any recorded patient allergy, a yellow **ALLERGY ALERT** growl message is shown. The prescriber can still proceed.

The prescription is saved as a `ClinicalFindingValue` with:
- `clinicalFindingValueType = WardMedicine`
- `prescription.indoor = true` (marks it as an inpatient ward prescription)
- `prescription.prescribedBy` = current user
- `prescription.prescribedAt` = current timestamp

---

## Active Ward Medications List

The **Active Ward Medications** panel shows all current prescriptions:

| Column | Content |
|---|---|
| Medicine | Formatted prescription string (drug name, dose, frequency, duration) |
| Prescribed By | Clinician who wrote the prescription |
| Prescribed At | Date and time of prescribing |
| Changed From | If this prescription replaced a previous one, the original is noted |
| Action | Edit (change dose/frequency) · Omit (stop the medication) |

---

## Changing Dose or Frequency

Click the **Edit** (pencil) icon on an active medication. A dialog opens to enter the new dose and/or frequency. On save:

- The original prescription is marked omitted with reason "Dose/frequency changed" and `omittedAt` / `omittedBy` timestamps
- A new prescription is created with the updated values and a `parent` reference pointing to the original
- The active list shows the new prescription; the past list shows the original with a note to "see active list for updated prescription"

---

## Omitting a Medication

Click the **Omit** (×) icon on an active medication. A dialog prompts for an omission reason. On confirm:

- `prescription.omittedAt` = current timestamp
- `prescription.omittedBy` = current user
- `prescription.omissionReason` = reason entered
- The medication moves from the Active list to the Past Ward Medications list

---

## Past Ward Medications List

The **Past Ward Medications** panel (collapsed by default) shows all stopped/omitted medications for the admission with:
- Medicine name and prescription details
- Prescribed By / At
- Omitted At / By
- Omission reason

---

## Medicine Timeline

The **Medicine Timeline** view (`inward_ward_medicines_timeline.xhtml`) shows all ward medications for the admission on a PrimeFaces Timeline component. Medications are colour-coded:

| Colour | Status |
|---|---|
| Green | Active (currently prescribed) |
| Grey | Expired (duration elapsed) |
| Red | Omitted (manually stopped) |

Each timeline event is selectable to view the full prescription details.

---

## Relationship to Pharmacy Dispensing

Ward medication prescriptions are **clinical records** — they represent what the doctor has ordered. Pharmacy dispensing (what was actually issued) is tracked separately through the Pharmacy BHT Issue workflow. Both records are visible on the Admission Profile and contribute to the full medication history, but they are managed by different teams (clinical vs pharmacy).

---

## Related Articles

- [Inpatient EHR — Allergies](Inpatient-EHR-Allergies) — allergy check fires when adding a ward medication
- [Inpatient EHR — Discharge Medications](Inpatient-EHR-Discharge-Medications) — take-home prescriptions at discharge
- [Inpatient EHR — Clinical Assessment and Notes](Inpatient-EHR-Clinical-Assessment-and-Notes) — ward medications can also be added per assessment
- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard) — entry point
