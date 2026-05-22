# Inpatient — Admissions Search

The Admissions Search page is the central hub for finding any active or past inpatient admission. It is the most common entry point for looking up an existing BHT.

**Page:** `Inpatient → Search → Admissions`  
**XHTML:** `/inward/inpatient_search.xhtml`  
**Controller:** `AdmissionController` (search method)  
**Privilege:** `InwardSearch`

---

## Search Filters

| Filter | Type | Notes |
|---|---|---|
| Patient name | Text | Partial match |
| BHT number | Text | Exact or partial match |
| PHN (Patient Health Number) | Text | Exact or partial match |
| Admission date range | Date range | From / To dates |
| Institution | Dropdown | Filter to one institution in multi-site deployments |
| Discharge status | Dropdown | All / Active (not discharged) / Discharged |

Leave all filters blank and click **Search** to list all recent admissions.

---

## Search Results

Results are displayed in a data table with columns:

| Column | Content |
|---|---|
| BHT | BHT number |
| Patient | Patient name with title |
| Room | Current room (empty if discharged) |
| Consultant | Referring consultant |
| Admission Date | Date and time of admission |
| Discharge Date | Date and time of discharge (empty if still admitted) |
| Status | Discharged / Not Discharged |
| Payment | Payment Finalized indicator |

---

## Navigating to a Patient

Click any row to navigate to the **Admission Profile Dashboard** for that BHT. All clinical and billing actions are accessible from there.

---

## Related Articles

- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard) — the page opened after selecting a patient
- [Inpatient Module — Overview](Inpatient-Module-Overview) — module navigation overview
