# Inpatient — Nursing Workbench

The Nursing Workbench is a dedicated interface for nursing staff. It provides a ward-centric view — showing all rooms and BHTs assigned to the current department — and quick access to the most common nursing tasks without navigating the full inpatient menu.

**Page:** `Inpatient → Nursing WorkBench` (also accessible from the Admission Profile Dashboard header button)  
**XHTML:** `/nurse/index.xhtml`  
**Controller:** `NursingWorkBenchController`  
**Privilege:** `NursingWorkBench`  
**Template:** Uses `template_without_menu.xhtml` — the full application menu is hidden, keeping the interface clean for ward terminals.

---

## Layout

The workbench is divided by a PrimeFaces Splitter:

### Left Panel — Patient List (15% width)
A compact patient browser for the current department, with two tabs:

- **Rooms tab** — lists all occupied rooms by room number (amber buttons). Click a room to load that patient in the right panel.
- **BHT tab** — lists all active BHTs by BHT number (blue buttons). Click a BHT to load that patient.

The department name is shown at the top. If no department is set in the session, a red "No Department" warning is shown.

### Right Panel — Patient Actions (85% width)

When a patient is selected, the panel shows:

- **Patient header** — name, BHT, age, gender, NIC
- **Edit** panel — Edit Admission, Room Change, Guardian Room Change
- **Service** panel — Add Services & Investigations, Add Outside Charges, Add Professional Fees, Add Estimated Professional Fee, Add Timed Services
- **Clinical Data** panel — Clinical Notes, Ward Medications, Discharge Medications, Clinical Discharge, Drug Chart, Investigations, Images, Diagnosis Card
- **Pharmacy** panel — Pharmacy BHT Request, View Pharmacy Requests, Search Direct Issues
- **Billing** panel — Interim Bill, Deposits, Room Discharge

---

## Selecting a Patient

Click any room or BHT button in the left panel. The controller calls `NursingWorkBenchController.selectAdmission(admissionId)`, which loads the selected admission into `admissionController.current`. The right panel updates via AJAX — no full page reload.

---

## Navigation

- **Inpatient Dashboard** — navigate to the full Admission Profile for the currently selected patient
- **Back to Home** — return to the main application home screen

---

## Open Issues

The Nursing Workbench functionality is under active development. Issue [#19301](https://github.com/hmislk/hmis/issues/19301) tracks the workbench roadmap.

---

## Related Articles

- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard) — full patient dashboard
- [Inpatient EHR — Ward Medications](Inpatient-EHR-Ward-Medications) — accessible from the workbench
- [Admin — Inpatient Privileges and Access](Admin-Inpatient-Privileges-and-Access) — `NursingWorkBench` privilege
