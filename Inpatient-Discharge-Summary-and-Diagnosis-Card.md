# Inpatient — Discharge Summary and Diagnosis Card

Two related printable documents handed to the patient at discharge:

| Document | Purpose | Source page |
|---|---|---|
| **Diagnosis Card** | Short card the patient takes home — name, BHT, admission/discharge dates, final diagnoses, brief plan. | `/inward/clinical_data_diagnosis_card.xhtml` — see also [Generation of Inpatient Diagnosis Card](Generation-of-Inpatient-Diagnosis-Card). |
| **Discharge Summary Letter** | Longer narrative — admission reason, course in hospital, key investigations, treatments, discharge medications, follow-up plan. | `/inward/bht_summery_letter.xhtml`. |

Both compose data already recorded elsewhere — they do not introduce new data of their own.

## Sources of content

When the diagnosis card / summary is rendered, it pulls from:

- **Patient demographics** — name, age, sex, NIC, address.
- **Admission record** — BHT number, admission date/time, consultant, ward.
- **Clinical Discharge** — discharge condition, discharge date/time, final diagnoses, free-text summary. See [Clinical Discharge](Inpatient-EHR-Clinical-Discharge).
- **Discharge Medications** — the take-home prescription. See [Discharge Medications](Inpatient-EHR-Discharge-Medications).
- **Investigations** — selected key investigations from the admission.

If any of these are missing, the corresponding section of the printout is empty. So if you want a complete diagnosis card / summary, complete the clinical-discharge workflow first.

## Generating the card / summary

1. Complete the [Clinical Discharge](Inpatient-EHR-Clinical-Discharge) and confirm it. This populates the diagnoses, discharge condition, summary text, and date.
2. Capture [Discharge Medications](Inpatient-EHR-Discharge-Medications).
3. From the [Inpatient Dashboard](Inpatient-Admission-Profile-Dashboard) → Clinical Data, open **Diagnosis Card** or the summary letter as required.
4. Preview the printout. If anything is missing, return to the source page and add the missing data; the printout regenerates on each open.
5. Print and hand to the patient.

## Customising the layout

The XHTML templates can be customised per institution. Common changes:

- Logo / letterhead at the top.
- Wording of footer / sign-off block.
- Whether discharge medications are included on the card itself or only on the summary letter.

Customisation requires a developer / administrator with access to the deployed XHTML.

## Re-printing later

The diagnosis card / discharge summary can be re-printed any time — open the admission from [Admissions Search](Inpatient-Admissions-Search) and open the same Clinical Data → Diagnosis Card / summary page. The output is recomposed from the saved records, so re-prints are always up to date with the latest saved clinical discharge.

## See also

- [Inpatient EHR — Clinical Discharge](Inpatient-EHR-Clinical-Discharge)
- [Inpatient EHR — Discharge Medications](Inpatient-EHR-Discharge-Medications)
- [Generation of Inpatient Diagnosis Card](Generation-of-Inpatient-Diagnosis-Card)
- [Inpatient EHR — Clinical Data: Investigations, Images, Drug Chart, Diagnosis Card](Inpatient-EHR-Clinical-Data-Investigations-Images-Diagnosis-Card)
- [Inpatient — Room Discharge](Inpatient-Room-Discharge)
- [Inpatient — Final Bill Generation](Inpatient-Final-Bill-Generation)
