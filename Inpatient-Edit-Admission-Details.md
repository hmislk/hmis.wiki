# Inpatient — Edit Admission Details

This page allows authorised staff to correct or update the details recorded at the time of admission — for example, fixing a wrong consultant, changing the payment mode, or updating the admission time.

**Page:** `Inpatient → Admissions → Edit Admission Details`  
**XHTML:** `/inward/inward_edit_bht.xhtml`  
**Controller:** `BhtEditController`  
**Privilege:** `InwardAdmissionsEditAdmission`

---

## Finding the Admission

The page opens with a patient search panel. Search by:

- Patient name (minimum 2 characters)
- BHT number
- PHN (Patient Health Number)
- MRN (Medical Record Number)

![Empty patient search panel](images/23165-04-editbht-search-empty.png)

Filter by institution using the Institution dropdown to narrow results when managing a multi-site deployment.

**Scanning a barcode:** PHN and MRN are printed as barcodes on patient wristbands and other documents. Scan the barcode straight into the search box — if it matches exactly one admission, the page selects it automatically and jumps straight to the admission details, no click needed.

![Auto-selected after scanning an exact PHN/BHT/MRN match](images/23165-05-editbht-autoselected.png)

If a search (by name, or in the rare case of a patient with more than one matching admission) returns multiple results, the matches are listed for you to pick manually — the patient preview panel then shows the name, BHT, room, and admission details before you proceed.

---

## Editable Fields

| Field | Notes |
|---|---|
| Admission Type | Change the admission classification (affects BHT prefix and item auto-charges) |
| BHT Number | Editable if config key `BHT Number can be edited at the time of admission` is enabled |
| Admission Date / Time | Correct a backdated or mis-entered admission time |
| Consultant | Change the referring consultant |
| Medical Officer | Change the admitting medical officer |
| Referring Doctor | Add or change the external referring doctor |
| Referred From Institution | Add or change the referring institution |
| Payment Mode | Switch between Cash, Credit, etc. |
| Credit Company | Change the insurance/credit company |
| Claimable | Toggle claimable status (governed by config keys) |
| Comments / Reference | Update reference number or free-text notes |
| Mandatory demographic fields | NIC, address, emergency contact — if mandatory fields are enabled |
| Guardian details | Title, name, NIC / passport, mobile, home phone, address and relationship to the patient |

---

## Guardian Details

The **Guardian Details** panel shows the guardian recorded at admission. Every field can be corrected here, including the guardian's **Title** (Mr, Mrs, Rev, etc.). Choose the new value and click **Save**; the new title is used wherever the guardian is listed with a title, such as the Admission Book.

![Guardian Details panel with the Title drop-down](images/24687-guardian-title-editable.png)

*Guardian Details on Edit Admission Details: the Title drop-down sits above the name and is saved with the rest of the admission.*

---

## Changing the Patient on the BHT

If the patient record itself needs to be changed (e.g., admission was entered under the wrong patient), use the separate **Change Patient for Admission** function. See [Inpatient — Change Patient for Admission](Inpatient-Change-Patient-for-Admission).

---

## Audit Trail

Every change made through this page is recorded in the audit log with the editing user's identity and timestamp. The original values are preserved in the audit record.

---

## Related Articles

- [Inpatient — Admit a Patient](Inpatient-Admit-a-Patient) — original admission flow
- [Inpatient — Change Patient for Admission](Inpatient-Change-Patient-for-Admission) — reassign a BHT to a different patient
- [Inpatient — Cancel Admission](Inpatient-Cancel-Admission) — void an admission created in error
- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard) — central dashboard for the BHT
