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
| Comment | No | Free-text note / special instruction (e.g. "with food", "withhold if BP low"). Shown on the Active and Past lists. |

Click **Add**. Before saving, the system runs an allergy check — if the prescribed drug matches any recorded patient allergy, a yellow **ALLERGY ALERT** message appears at the top of the page. The prescriber can still proceed. Whether the medication was added (or why it was not) is now shown as a single clear message.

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
| Comment | Any note entered when the medication was added |
| Action | Edit (change dose/frequency) · Omit (stop the medication) |

You can also **tick** one or more rows in this list to request them from a pharmacy — see [Requesting Selected Medicines from Pharmacy](#requesting-selected-medicines-from-pharmacy) below.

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

The **Past Ward Medications** panel is shown expanded with a **count** in its header (e.g. "Past Ward Medications (Omitted / Completed) - 3"), so stopped medicines are clearly listed rather than appearing to "disappear". It shows all stopped/omitted medications for the admission with:
- Medicine name and prescription details
- Prescribed By / At
- Omitted At / By
- Omission reason (a medication that was dose/frequency-changed is marked accordingly, with a pointer to the active list for the updated prescription)
- Comment

---

## Requesting Selected Medicines from Pharmacy

Nurses can request the medicines a patient needs directly from this page instead of re-keying them on the pharmacy request form.

1. In the **Active Ward Medications** list, **tick** the medicines to be requested (one, several, or all).
2. Click **Request Selected from Pharmacy** (in the Active panel header).
3. The system opens the **Request from Pharmacy** page with the ticked medicines already added as request lines — the dispensable item and quantity are worked out from each prescription's dose, frequency and duration.
4. Choose the **requesting pharmacy** and review/adjust quantities, then settle the request as usual.

**Pharmacy quick-pick:** the request page remembers the **last pharmacy** you requested from for that ward and pre-offers it, and shows up to **5 recent pharmacies** as one-click chips — so repeat requests from the same ward are fast. The choice always stays changeable.

See [Request Medicine from Pharmacy](Request-Medicine-from-Pharmacy) for the full request-page workflow.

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

Ward medication prescriptions are **clinical records** — they represent what the doctor has ordered. Pharmacy dispensing (what was actually issued) is tracked separately through the Pharmacy BHT Issue workflow. Both records are visible on the Admission Profile and contribute to the full medication history, but they are managed by different teams (clinical vs pharmacy). The **Request Selected from Pharmacy** action above is the bridge between the two — it turns the clinical order into a pharmacy request without re-typing.

---

## Note on the old Drug Chart

A separate **Drug Chart** button used to appear in the Clinical Data section of the Inpatient Dashboard. It was an unused copy of the OPD visit drug chart and has been **removed**. Ward prescriptions are now managed entirely through **Ward Medications** (this page) and viewed over time on the **Medicine Timeline** — together these replace the old Drug Chart.

---

## Related Articles

- [Inpatient EHR — Allergies](Inpatient-EHR-Allergies) — allergy check fires when adding a ward medication
- [Inpatient EHR — Discharge Medications](Inpatient-EHR-Discharge-Medications) — take-home prescriptions at discharge
- [Inpatient EHR — Clinical Assessment and Notes](Inpatient-EHR-Clinical-Assessment-and-Notes) — ward medications can also be added per assessment
- [Request Medicine from Pharmacy](Request-Medicine-from-Pharmacy) — the pharmacy request page the "Request Selected" action opens
- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard) — entry point
