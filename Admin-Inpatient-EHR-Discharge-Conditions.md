# Admin — Inpatient EHR Discharge Conditions

**Page**: `/emr/admin/discharge_conditions.xhtml`
**Controller**: `DischargeConditionController`
**Privilege**: `InpatientClinicalDischarge`

The list of **clinical discharge conditions** that consultants pick from on the [Clinical Discharge](Inpatient-EHR-Clinical-Discharge) page (e.g., "Stable", "Improved", "Deceased", "Transferred Out", "DAMA").

## Page layout

Left pane:

- **Add** — start a new condition.
- **Delete** — remove the selected condition (only allowed if no clinical discharge has ever used it).
- **Download as Excel** — export the current list.
- A filterable list of all conditions.

Right pane:

- The detail form for the selected condition.

## Per-condition fields

| Field | Notes |
|---|---|
| **Name** | The label shown in the consultant's discharge-condition autocomplete. Keep it short — typical labels are 1–3 words. |
| **Description / Note** | Internal note for administrators (optional). |
| **Retired** | Soft delete. Retired conditions disappear from the consultant's picker but remain on historical records. |

## A starter list

Most hospitals end up with a list close to:

- Stable.
- Improved.
- Recovered.
- Unchanged.
- Worsened.
- Discharged Against Medical Advice (DAMA).
- Transferred Out — to another hospital.
- Transferred Out — to higher care.
- Absconded.
- Deceased.

Pick the wording your medical records department uses; do not invent new wording here that breaks downstream reporting.

## Where the conditions appear

- [Clinical Discharge](Inpatient-EHR-Clinical-Discharge) — the **Discharge Condition** autocomplete on the form.
- Diagnosis card / discharge summary print — displayed alongside the discharge date.
- Inpatient analytics / reports that group by discharge condition.

## Privilege

The page is gated by `InpatientClinicalDischarge` — only users who can clinically discharge patients can also manage the list. This is intentional: the list is medical content, not pure admin metadata.

## See also

- [Inpatient EHR — Clinical Discharge](Inpatient-EHR-Clinical-Discharge)
- [Inpatient — Discharge Summary and Diagnosis Card](Inpatient-Discharge-Summary-and-Diagnosis-Card)
- [Admin — Inpatient Privileges and Access](Admin-Inpatient-Privileges-and-Access)
