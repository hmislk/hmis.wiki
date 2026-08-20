# Inpatient — Sending a Patient to Theatre

Sending a patient to theatre moves them through a five-step workflow — sent, received in theatre, in theatre (procedure active), procedure completed, and returned to ward — tracked against the admission without changing the patient's ward room assignment. Every step can be viewed and progressed either from a page scoped to that one patient, or from a hospital-wide dashboard that lists every patient currently in the theatre workflow. Both views read and write the same underlying records, so progressing a step from either one keeps the other in sync automatically.

---

## Send to Theatre

**Page:** Admission Profile / Nursing WorkBench → Operation Theatre panel → **Send to Theatre**
**XHTML:** `/inward/inward_send_to_theatre.xhtml`
**Controller:** `PatientTransferController.navigateToSendToTheatre()` / `sendToTheatre()`
**Privilege:** `TheatreSendPatient`

### Steps

1. From the patient's Inpatient Dashboard, click **Send to Theatre**.
2. Select a **Theatre Room** from the dropdown (lists all theatre-type rooms for the institution).
3. Optionally select the **Surgery** this transfer is for, and add pre-operative notes.
4. Confirm. The patient's status becomes **Sent to Theatre**, awaiting acceptance by theatre staff.

The patient's ward room stays assigned throughout the theatre journey — theatre occupancy is tracked separately, so returning to ward later does not require re-admitting to a room.

---

## Theatre Status — the per-patient view

**Page:** Admission Profile / Nursing WorkBench → Operation Theatre panel → **Theatre Status**
**XHTML:** `/inward/inward_theatre_status.xhtml`
**Controller:** `PatientTransferController.navigateToTheatreStatus()`
**Privilege:** `InpatientDashboardPanelOperationTheatre` (panel) / per-action privileges below

Unlike the previous behaviour where this button opened the ward-wide Theatre Dashboard, **Theatre Status** shows only the currently selected patient — their milestone stepper, theatre room, surgery, and timing — with a single relevant action button:

| Status | Action shown | Privilege |
|---|---|---|
| Sent to Theatre | **Accept in Theatre** | `TheatreAcceptPatient` |
| Received in Theatre | **Mark In Theatre** | `TheatreAcceptPatient` |
| In Theatre | **Proc. Done** | `TheatreReturnPatient` |
| Procedure Completed | **Return to Ward** | `TheatreReturnPatient` |
| Pending return | **Accept Return to Ward** | `WardAcceptTheatreReturn` |

![Theatre Status — awaiting acceptance](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/23166-01-theatre-status-awaiting-acceptance.png)

![Theatre Status — pending return to ward](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/23166-02-theatre-status-pending-return.png)

If the patient has no theatre activity, the page shows an empty state with a **Send to Theatre** shortcut instead.

---

## Accept Return from Theatre

**Page:** Admission Profile / Nursing WorkBench → Operation Theatre panel → **Accept Return from Theatre**
**Controller:** `PatientTransferController.acceptReturnToWardForAdmission()`
**Privilege:** `WardAcceptTheatreReturn`

Ward staff no longer have to open the hospital-wide Theatre Dashboard to bring a patient back onto the ward's books after theatre. The button sits directly on the patient's own dashboard (and on Nursing WorkBench), enabled only while a return request is pending for that admission:

![Inpatient Dashboard — Operation Theatre panel](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/23166-03-inpatient-dashboard-theatre-panel.png)

---

## Theatre Dashboard — the hospital-wide view

**Page:** Main menu → **Inpatient → Theatre Dashboard**
**XHTML:** `/theater/theatre_dashboard.xhtml`
**Controller:** `TheatreDashboardController`

The ward-wide worklist — every patient awaiting theatre acceptance, currently in theatre, or pending return, across the whole hospital — is still available, but is now reached from the **Inpatient** menu (alongside **Theatre Schedule**) rather than from an individual patient's dashboard, matching the convention that pages linked from a single patient's screen manage only that patient. It remains the right place for theatre reception staff to see incoming patients from multiple wards at once.

---

## Related Articles

- [Inpatient — Patient Transfer Between Wards](Inpatient-Patient-Transfer-Between-Wards) — the equivalent ward-to-ward transfer workflow
- [Theatre Management Module — Overview](Theatre-Management-Module-Overview) — surgery billing and clinical documentation
- [Admin — Theatre Privileges and Access](Admin-Theatre-Privileges-and-Access) — configuring who can send, accept, and return theatre patients
