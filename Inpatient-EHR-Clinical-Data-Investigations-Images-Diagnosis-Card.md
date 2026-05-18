# Inpatient EHR — Clinical Data: Investigations, Images, Drug Chart, Diagnosis Card

A small family of read-only / lightly-editable pages that aggregate clinical data already captured elsewhere on the BHT, so a clinician can review everything for one admission without hopping between modules.

| Page | URL | Purpose |
|---|---|---|
| Investigations | `/inward/clinical_data_investigations.xhtml` | All laboratory and radiology investigations ordered or done on this admission, with results where available. |
| Images | `/inward/clinical_data_images.xhtml` | Uploaded images and scanned documents attached to the admission (X-ray jpegs, CT report PDFs, etc.). |
| Drug Chart | `/inward/clinical_data_drug_chart.xhtml` | Timeline / chart of medications the patient has been on during the admission. |
| Diagnosis Card | `/inward/clinical_data_diagnosis_card.xhtml` | The final diagnosis card composition — see also [Generation of Inpatient Diagnosis Card](Generation-of-Inpatient-Diagnosis-Card). |

All are reached from the [Inpatient Dashboard](Inpatient-Admission-Profile-Dashboard) → Clinical Data panel. Privilege: `InpatientClinicalAssessment` for editable parts, read-only otherwise.

## Investigations

Aggregates `PatientInvestigation` records for the BHT — both inpatient lab tests and radiology orders. Each row shows:

- Order date.
- Investigation name.
- Status (Pending Sample / Sample Received / Reported / etc.).
- Result, where reported (numeric or text).
- Reference range, where applicable.

You can drill into a row to see the full report. Editing is done through the **Lab** or **Radiology** modules, not here — this page is a consolidated view.

> **Critical-value alerts are not active.** Even when an investigation result is outside its critical threshold, no automatic alert / banner is generated on this page or the dashboard. Clinical decision support of this kind is a planned improvement.

## Images

Lists files attached to the admission (`Upload` entity).

- Each row shows the file name, upload timestamp, uploader, and a thumbnail / view link.
- Supported types: images (jpg / png), PDFs, and other binary attachments.
- Upload is done from the dashboard or the patient profile; this page is primarily a browse view.

## Drug Chart

A condensed view of the patient's medication timeline — combining:

- Ward Medications captured against this admission (see [Ward Medications](Inpatient-EHR-Ward-Medications)).
- Pharmacy issue history (what was actually dispensed and when).

This makes it easier to see "what is the patient currently on?" at a glance.

> The chart shows **what was prescribed** and **what was issued**, not **what was administered at the bedside** — that level of detail is not separately captured (no MAR yet — see [Inpatient EHR Overview](Inpatient-EHR-Overview)).

## Diagnosis Card

The diagnosis card is the document the patient takes away from the hospital. It includes patient identifiers, admission and discharge dates, final diagnoses, and a brief summary. It is composed from:

- Patient demographics.
- Admission record (BHT, dates, consultant).
- Clinical discharge record — diagnoses + summary.
- Discharge medications (when included).

A dedicated wiki article — [Generation of Inpatient Diagnosis Card](Generation-of-Inpatient-Diagnosis-Card) — covers the print template and how to customise it. See also [Inpatient — Discharge Summary and Diagnosis Card](Inpatient-Discharge-Summary-and-Diagnosis-Card) for the end-user workflow.

## See also

- [Inpatient EHR Overview](Inpatient-EHR-Overview)
- [Inpatient EHR — Clinical Discharge](Inpatient-EHR-Clinical-Discharge)
- [Inpatient — Discharge Summary and Diagnosis Card](Inpatient-Discharge-Summary-and-Diagnosis-Card)
- [Generation of Inpatient Diagnosis Card](Generation-of-Inpatient-Diagnosis-Card)
- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard)
