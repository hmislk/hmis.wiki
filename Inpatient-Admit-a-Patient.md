# Inpatient — Admit a Patient

**Page**: `/inward/inward_admission.xhtml`
**Menu**: Inpatient → Admissions → **Patient Admit**
**Privilege**: `InwardAdmissions`

This page creates a new admission and generates a unique **BHT (Bed Head Ticket)** number for the stay.

## Header actions

| Button | What it does |
|---|---|
| Admit | Validates the form and saves the admission. The next page is the print preview of the ward admission slip. |
| Patient Lookup | Search and select an existing patient before filling in the rest of the form. |
| Patient Profile | Open the selected patient's OPD/EHR profile in another tab. |
| Config | (Admin only) Opens the admission configuration panel. |

## Step-by-step

### 1. Pick the Admission Type

Top-left dropdown. The list is maintained in **Admin → Manage Inpatient Services → Admission Types** (see [Admin — Inpatient Admission Types](Admin-Inpatient-Admission-Types)).

Selecting an admission type:

- Recalculates the suggested BHT number, with the prefix and sequence configured for that type.
- Disables the **Room No** field if the admission type has its own pre-set room/facility charge (e.g., a day case that always uses one specific room).

### 2. Confirm or edit the BHT number

The BHT field is editable only if the configuration key **"BHT Number can be edited at the time of admission"** is `true`. Otherwise it is read-only and shows the system-generated number.

### 3. Select the Room

Type to search. The autocomplete is driven by `RoomFacilityCharge` records — only rooms with at least one matching facility-charge entry appear. See [Admin — Room Categories, Rooms and Fees](Admin-Inpatient-Room-Categories-Rooms-Fees).

If the admission type already has a room locked in, this field is disabled.

### 4. Comments / reference number (optional)

Free text — typically used for a referral letter number or short remark.

### 5. Patient details (left panel)

You can either:

- **Search and pick** an existing patient (phone number, name, or PHN), or
- **Register a new patient** inline: title, name, sex, date of birth (or estimated age), NIC/passport, address, mobile, phone.

If the patient already exists in the system, picking them auto-fills every field. Editing fields after selecting an existing patient updates the saved patient record on Admit.

### 6. Admission details (centre panel)

- **Admitted Time** (`dateOfAdmission`) — date + time picker, defaults to now.
- **Consultant** *(required)* — the consultant under whose care the patient is admitted.
- **Medical Officer** *(required)* — the on-duty doctor or OPD doctor.
- **Doctor / Staff / Person who referred the patient** — optional referrer trail.
- **Referral Institution** — outside hospital or clinic that referred the patient.
- **Workplace** — the patient's employer, where relevant (e.g., scheme-linked admissions).
- **Referral Number** — free text.

### 7. Guardian details (right panel, "Other" tab)

Title, name, NIC, address, mobile, home phone, **relationship to patient**. Two paste-buttons copy the patient's address and mobile across.

### 8. Appointment tab (right panel)

If an inward appointment has already been booked for this patient, search and pick it here. Many demographic fields auto-fill from the appointment. See [Inward Appointments](Inward-Appointments).

### 9. Additional info

- **Primary reason** — autocomplete against the symptoms vocabulary.
- **Referred From** — appears only if `Patient Admit - Enable Referred From in Patient Admission` is enabled in admin. The options come from the custom list `Patient Admit - Referred From Methods`.

### 10. Payment details (bottom panel)

- **Mark as Foreigner** — switches pricing to the foreigner fee plan where one is defined.
- **Claimable** — toggles whether this admission is claimable against a credit company / scheme. Visible only when `Inward Admission - Show Claimable Field` = true. See [Inward Admission Claimable Configuration](Inward-Admission-Claimable-Configuration).
- **Payment Method** — Cash, Card, Cheque, Credit Company, Staff, Scheme, etc. See [Allowed Payment Methods](Allowed-Payment-Methods).
- **Credit Company / Scheme / Policy details** — appear conditionally when the payment method requires them. See [Inward Admission Insurance and Credit Company Details](Inward-Admission-Insurance-and-Credit-Company-Details).

### 11. Allergies

You can add patient allergies inline at admission. They appear immediately on the Inpatient Dashboard and remain on the patient record for future visits. See [Inpatient EHR — Allergies](Inpatient-EHR-Allergies).

### 12. Admit

Pressing **Admit** runs validation (`checkBeforeAdmit`) and, if everything is valid:

1. Persists the patient (creating or updating).
2. Creates the `Admission` record with the generated BHT number.
3. Creates the `PatientRoom` link to the chosen room (unless the room is assigned later — see "Admission vs room assignment" below).
4. Renders the **print preview** of the ward admission slip. From there you can re-print or close.

If validation fails (missing required fields, BHT conflict, room not available), a red message appears at the top of the form and nothing is saved.

## Admission vs room assignment

These can be one step or two, controlled by the configuration key:

> **"Patient admission and room assignment are simultaneous processes."**

- **True (default)** — the room is picked on this page and assigned immediately.
- **False** — the room field is hidden / not required here, and a separate **Inpatient → Room → Admit Room** menu item is used to assign the bed after admission. Useful when admission and bed allocation are done by different desks.

## Baby admissions

Babies born during the mother's admission are added through a separate page that links the baby's BHT to the mother's. See [Inpatient — Baby Admission](Inpatient-Baby-Admission).

## After admission

The natural next steps from the Inpatient Dashboard are:

- Confirm / change the room — [Room Change](Inpatient-Room-Change-and-Guardian-Room-Change).
- Add the first set of charges — see the linked billing articles below.
- Record allergies and clinical assessments — [EHR overview](Inpatient-EHR-Overview).
- Open the interim bill — [Interim Bill](Intrim-Bill).

## See also

- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard)
- [Inpatient — Edit Admission Details](Inpatient-Edit-Admission-Details)
- [Inpatient — Cancel Admission](Inpatient-Cancel-Admission)
- [Inpatient — Baby Admission](Inpatient-Baby-Admission)
- [Admin — Inpatient Admission Types](Admin-Inpatient-Admission-Types)
- [Admin — Inpatient Admission Items and Fees](Admin-Inpatient-Admission-Items-and-Fees)
- [Admin — Inpatient Module Behaviour (Config Keys)](Admin-Inpatient-Module-Behaviour-Config-Keys)
