# Admin — Surgery Types and Clinical Procedures

Surgery Types and Clinical Procedures define the catalogue of surgical and procedural items that can be recorded on a BHT through the Theatre Workbench.

---

## Surgery Types

**Page:** `Admin → Manage Inpatient Services → Surgery Types → Surgery Types`  
**XHTML:** `/inward/inward_surgery_type.xhtml`  
**Controller:** `SurgeryTypeController`  
**Privilege:** `InwardAdministration`

Surgery types classify procedures — e.g., Major Surgery, Minor Surgery, Emergency Surgery, Endoscopy. They are used to group surgery bills in reports and to control fee structures.

| Field | Notes |
|---|---|
| Name | Surgery type name |
| Code | Short identifier |
| Description | Optional description |

---

## Clinical Procedures (Surgeries Catalogue)

**Page:** `Admin → Manage Inpatient Services → Services → Surgeries`  
**XHTML:** `/clinical/clinical_procedures.xhtml`  
**Privilege:** `InwardAdministration`

Clinical procedures are the individual surgery and procedure items — e.g., "Appendicectomy", "Total Knee Replacement", "Colonoscopy". These are linked to item master entries and can carry fees.

A bulk upload option is available via **Surgeries upload** (`/clinical/surgeries_upload?faces-redirect=true`) for loading procedure catalogues from a file.

---

## How Surgery Billing Works

On the Theatre Workbench, the surgeon selects a clinical procedure from the catalogue. The system creates a surgery bill (`BillType.InwardSurgery`) linked to the BHT. Professional fees for each participating clinician are then recorded as separate professional fee bills (`BillType.InwardProfessional`), each linked back to the surgery bill via `bill.forwardReferenceBill`.

See [Inward Professional and Surgery Payments](Inward-Professional-and-Surgery-Payments) for the settlement workflow.

---

## Related Articles

- [Admin — Inpatient Module Configuration Overview](Admin-Inpatient-Module-Configuration-Overview) — navigation overview
- [Inward Professional and Surgery Payments](Inward-Professional-and-Surgery-Payments) — surgeon fee settlement
