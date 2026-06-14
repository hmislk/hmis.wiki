# Inpatient Admission Profile (Dashboard)

The **Admission Profile** is the central dashboard for a single BHT (admission episode). It brings together patient information, clinical actions, billing controls, room management, pharmacy, and reports in one screen. Almost every inpatient workflow is launched from or returns to this page.

**Page:** `Inpatient → Admissions Search → select patient` or navigated to automatically after admitting a patient  
**XHTML:** `/inward/admission_profile.xhtml`  
**Controller:** `BhtSummeryController.navigateToInpatientProfile()`

---

## Layout Overview

The dashboard is organised into four columns:

| Column | Contents |
|---|---|
| 1 — Patient | Patient details, admission details, allergies panel |
| 2 — Admission / Billing / Services / Room | Admission actions, billing actions, service ordering, room management |
| 3 — Surgeries / Clinical Data | Surgery list, clinical notes and EHR navigation |
| 4 — Pharmaceuticals / Reports / Discharge | Pharmacy actions, lab/radiology, report generation, deposit and discharge controls |

---

## Column 1 — Patient Details

- **Patient name, gender, age, mobile, phone, NIC** — demographics at a glance
- **Admission details panel** — admission type, BHT number, consultant, medical officer, payment mode, admission time
- **Allergies panel** — lists all recorded allergies as amber alert badges. If no allergies are recorded, displays "No known allergies". See [Inpatient EHR — Allergies](Inpatient-EHR-Allergies)

---

## Column 2 — Admission, Billing, Services, Room

### Admission Panel
- **Edit Admission** — correct admission details ([Inpatient — Edit Admission Details](Inpatient-Edit-Admission-Details))
- **Edit Patient Details** — update patient demographics
- **Edit Payment Details** — change payment mode or credit company
- **Manage Allergies** — add/remove allergy records ([Inpatient EHR — Allergies](Inpatient-EHR-Allergies))
- **Cancel Admission** — void the admission ([Inpatient — Cancel Admission](Inpatient-Cancel-Admission))
- **Add Baby Admission** — create a linked newborn admission ([Inpatient — Baby Admission](Inpatient-Baby-Admission)) — only shown when the current BHT is not a baby admission itself
- **Mother's Inpatient Profile** — navigate to the mother's dashboard — only shown when the current BHT has a parent admission

### Billing Panel (hidden for baby admissions that have a parent BHT)
- **Interim Bill** — view the running total of all charges ([Inpatient — Final Bill Generation](Inpatient-Final-Bill-Generation))
- **Provisional Bill** — shown instead of Interim Bill when a provisional bill exists
- **Final Bill** — shown after discharge and payment finalisation
- **Payments** — view payment history
- **Estimated Bill** — view an estimate including professional fees

### Services Panel
- **Add Services & Investigations** — order procedures and diagnostics
- **Add Outside Charges** — enter external charges
- **Add Professional Fees** — record consultant fees
- **Add Estimated Professional Fee** — record fee estimates
- **Add Timed Services** — record ongoing time-based charges (room rent, oxygen)

### Room Management Panel
- **Room Details** — view current room assignment and history ([Inpatient — Patient Room Details](Inpatient-Patient-Room-Details))
- **Room Change** — move patient to a different room ([Inpatient — Room Change and Guardian Room Change](Inpatient-Room-Change-and-Guardian-Room-Change))
- **Guardian Room Change** — move the patient's guardian
- **Initiate Transfer** — transfer the patient to another ward or department ([Inpatient — Patient Transfer Between Wards](Inpatient-Patient-Transfer-Between-Wards)) — visible only with `InwardRoomTransferInitiate` privilege
- **Accept Patients** — accept incoming transfer requests — visible only with `InwardRoomPatientAccept` privilege; disabled when no pending requests exist

---

## Column 3 — Surgeries and Clinical Data

### Surgeries Panel
- Lists all surgery bills linked to this BHT
- **Add Surgeries** — create a new surgery record on the theatre workbench (disabled after payment is finalised)
- **Manage Surgeries** — view and manage the surgery list

### Clinical Data Panel
- **Patient History** — open the patient's OPD history profile
- **Clinical Notes** — view the list of clinical assessments ([Inpatient EHR — Clinical Assessment and Notes](Inpatient-EHR-Clinical-Assessment-and-Notes))
- **Ward Medications** — prescribe and view inpatient ward medications ([Inpatient EHR — Ward Medications](Inpatient-EHR-Ward-Medications))
- **Medicine Timeline** — colour-coded timeline of ward medications (Active = green, Expired = grey, Omitted = red); requires `InpatientClinicalAssessment` privilege
- **Discharge Medications** — manage take-home prescriptions ([Inpatient EHR — Discharge Medications](Inpatient-EHR-Discharge-Medications))
- **Clinical Discharge** — record the doctor's clinical discharge decision; button turns green when done, amber when pending; requires `InpatientClinicalDischarge` privilege ([Inpatient EHR — Clinical Discharge](Inpatient-EHR-Clinical-Discharge))
- **Drug Chart** — view the medication administration record
- **Investigations** — view lab investigation results linked to this BHT
- **Images** — view radiology and clinical images
- **Diagnosis Card** — view/print the diagnosis card ([Inpatient EHR — Clinical Data](Inpatient-EHR-Clinical-Data-Investigations-Images-Diagnosis-Card))
- **Documents** — upload, view, download, and remove documents (consent forms, insurance letters, referral letters) attached to this admission ([Inpatient — Document Upload](Inpatient-Document-Upload)); requires `InwardDocumentUpload` privilege
- **Letters** — generate, edit, save, print, and download covering letters using templates or AI ([Inpatient Covering Letters](Inpatient-Covering-Letters)); requires `InpatientLetter` privilege
- **Forms** — fill, edit and delete the hospital's custom dynamic forms for this admission ([Inpatient Dynamic Forms](Inpatient-Dynamic-Forms)); requires `InwardFormFill` privilege

---

## Column 4 — Pharmaceuticals, Reports, Deposits, Discharge

### Pharmaceuticals & Consumables Panel
- **Pharmacy BHT Request** — nurse raises a medicine request to the pharmacy
- **Receive Medicines from Pharmacy** — ward confirms receipt of medicines issued by the pharmacy and brought by a porter ([Ward Medicine Request, Issue, and Return Workflow](https://github.com/hmislk/hmis/wiki/Ward-Medicine-Request-Issue-and-Return-Workflow))
- **Return Medicines to Pharmacy** — ward returns unused medicines back to the pharmacy via a porter ([Ward Medicine Request, Issue, and Return Workflow](https://github.com/hmislk/hmis/wiki/Ward-Medicine-Request-Issue-and-Return-Workflow))
- **Direct Issue to BHTs** — pharmacist issues medicines directly (requires `PharmacySale`)
- **Direct Issue to Theatre Cases** — pharmacy issues to the theatre
- **BHT Issue Requests** — pharmacist views pending requests (requires `PharmacyBHTIssueAccept`)
- **View Pharmacy Requests** — search/view request history (requires `InwardPharmacyIssueRequestSearch`)
- **Search Direct Issues by Bill / by Item** — locate pharmacy issue bills
- **Search Issue Returns by Bill** — find pharmacy return records

### Reports Panel
- **Discharge Summary** — generate the discharge summary letter ([Inpatient — Discharge Summary and Diagnosis Card](Inpatient-Discharge-Summary-and-Diagnosis-Card))
- **Inpatient Analytics** — BHT-level analytics

### Deposits Panel
- **Collect Deposit** — record a deposit payment against the BHT ([Inpatient — Patient Deposits](Inpatient-Patient-Deposits))
- **Deposit Summary** — view all deposits collected

### Discharge Panel
- **Room Discharge** — formally discharge the patient from the room ([Inpatient — Room Discharge](Inpatient-Room-Discharge))
- Navigation to final bill and payment is available from the Billing panel once discharge is complete

---

## Provisional Emergency Banner

When a BHT was admitted as a **Provisional Emergency Admission** (demographics were incomplete at the time of admission), an amber warning banner is displayed at the top of the profile:

> *Provisional Emergency Admission — patient demographics may be incomplete. Please add the patient data, or change to the correct patient if this is a duplicate record.*

Four action buttons are shown in the banner:

| Button | Purpose |
|---|---|
| **Add Patient Data** | Navigate to the Patient Edit page to fill in NIC, name, address, date of birth, and contact details |
| **Edit Admission Details** | Navigate to the Admission Edit page to add consultant, medical officer, payment method, room, and referral details |
| **Change Patient** | Reassign this BHT to a different (existing) patient record — used when the provisional patient turns out to be a duplicate. Goes directly to the change-patient form with this admission pre-selected |
| **Mark as Verified** | Clear the Provisional Emergency flag once all details have been confirmed. The banner disappears and the admission becomes a standard admission |

The banner is hidden automatically once **Mark as Verified** is clicked. See [Provisional Emergency Admission](Provisional-Emergency-Admission) for the full workflow.

---

## Navigation Buttons (Header)

- **Back to Search Admission** — return to the admissions search (requires `InwardSearch`)
- **Nursing WorkBench** — jump to the nursing workbench for this patient (requires `NursingWorkBench`)

---

## Related Articles

- [Inpatient Module — Overview](Inpatient-Module-Overview) — module-level orientation
- [Inpatient — Admissions Search](Inpatient-Admissions-Search) — finding a BHT
- [Inpatient EHR — Overview](Inpatient-EHR-Overview) — overview of EHR sections
- [Inpatient Dynamic Forms](Inpatient-Dynamic-Forms) — creating and filling custom forms
