# Inpatient — Nursing Workbench

**Page**: `/nurse/index.xhtml`
**Reached from**: Inpatient → top of the [Inpatient Dashboard](Inpatient-Admission-Profile-Dashboard), or directly via the menu (Inpatient → **Nursing WorkBench**).
**Privilege**: `NursingWorkBench`
**Controller**: `NursingWorkBenchController`
**Status**: Active development — UI is functional and used in production wards; expect incremental changes. See [#19301](https://github.com/hmislk/hmis/issues/19301).

The Nursing Workbench is a single-screen "everything for this ward, right now" page designed for ward nurses. It avoids forcing the nurse to drill into the full Inpatient Dashboard for every action — common ward tasks are surfaced as buttons inline.

## Layout

The screen is split into two panes via a resizable splitter:

| Pane | Content |
|---|---|
| Left (15%) | Department name, plus a tabbed list: **Rooms** (rooms currently occupied by admissions in the user's department) and **BHT** (the same admissions listed by BHT number). Each entry is a clickable button — selecting it loads that admission into the right pane. |
| Right (85%) | The action panel for the selected admission. |

The left pane filters automatically to the **user's logged-in department**. To work across departments, change the session department first; the workbench reloads on the next selection.

## Right pane — action panels

Once an admission is selected, the right pane shows:

- A **Selected Patient** header: Name, BHT, Age, Gender, NIC.
- A grid of action panels grouped by function:

### Edit panel

- **Edit Admission** — opens [Edit Admission Details](Inpatient-Edit-Admission-Details).
- **Room Change** / **Guardian Room Change** — opens [Room Change](Inpatient-Room-Change-and-Guardian-Room-Change).
- **List Baby Admission** — list linked baby admissions (rendered conditionally).

### Service panel

- **Add Services & Investigations** — see [Add Services and Investigations](Add-services-and-Investigations).
- **Add Outside Charges** — see [Add Outside Charges](Add-Outside-Charges).
- **Add Professional Fees** / **Add Estimated Professional Fee** — see [Add Professional Fee](Add-Professional-Fee) / [Add Estimated Professional Fee](Add-Estimated-Professional-Fee).
- **Add Timed Services** — see [Add Timed Services](Add-TImed-Services-‐-Inward).

### Surgeries panel

- **Add Surgeries** (hidden if the admission is already payment-finalised).
- **Manage Surgeries**.

### Pharmaceuticals & Consumables panel

- **Pharmacy BHT Request** — nurse-initiated request to the pharmacy.
- **Direct Issue to BHTs** — for pharmacy users only (`PharmacySale`).
- **Direct Issue to Theatre Cases** — for pharmacy users only.
- **BHT Issue Requests** — for `PharmacyBHTIssueAccept` users, lists pending requests to action.
- **View Pharmacy Requests** — search view (`InwardPharmacyIssueRequestSearch`).
- **Search IP Direct Issues by Bill / by Item** — search views, pharmacy users only.
- **Search IP Direct Issue Returns by Bill / by Item** — same, for returns.

### Reports panel

- **Pharmacy Issue Summary (Entity)** — traditional entity-based pharmacy issue summary for the selected BHT.
- **Pharmacy Issue Summary (DTO - Fast)** — high-performance DTO-based version. Recommended.
- **Lab Bill Summary** — bill summary of lab investigations on the BHT.

## How selection works

Clicking a room or BHT in the left pane triggers an AJAX update of the right pane (`update=":nurseForm:patientPanel"`) so the new admission's actions appear without a full page reload. The controller calls `selectAdmission` to set `AdmissionController.current` — this means any action that depends on "current admission" picks up the right BHT automatically.

## "Back to Inpatient Dashboard"

The header has a **Inpatient Dashboard** button that opens the full [Inpatient Dashboard](Inpatient-Admission-Profile-Dashboard) for the currently selected BHT — useful when the nurse needs a feature not surfaced in the workbench (e.g., insurance details, deposits).

## What the workbench is **not**

- **Not a real-time bed map** — the room list is the user's current rooms; it does not refresh automatically when colleagues change rooms.
- **Not a CDS interface** — no alerts, no DDI / allergy checks, no critical-value flags.
- **Not a vitals charting page** — vitals are still captured through [Clinical Assessment](Inpatient-EHR-Clinical-Assessment-and-Notes).

## See also

- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard)
- [Inpatient — Room Occupancy and Vacancy](Inpatient-Room-Occupancy-and-Vacancy)
- [Inpatient EHR Overview](Inpatient-EHR-Overview)
- [Direct Issue to BHTs from Pharmacy](Direct-Issue-to-BHTs-from-Pharmacy)
