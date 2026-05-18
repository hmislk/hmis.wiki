# Inpatient — Admissions Search

**Page**: `/inward/inpatient_search.xhtml`
**Menu**: Inpatient → Search → **Admissions**
**Privilege**: `InwardSearch`
**Controller**: `AdmissionController` (search method)

The Admissions Search is the main "find a BHT" tool — it lists admissions filtered by date range and several optional attributes, and links each row through to the [Inpatient Dashboard](Inpatient-Admission-Profile-Dashboard).

## Filters

The left-hand panel is a stack of filters:

| Filter | Notes |
|---|---|
| From Date / To Date | Required. Defaults to today / this week. The system uses **admission date** as the date basis. Use the time picker to narrow within a day. |
| BHT No | Exact match. Leave blank to ignore. |
| Patient Name | Substring match against the patient's full name. |
| MRN / PHN No | Patient identifier. |
| Admission Type | Dropdown — limits to one admission type. |
| Payment Method | Cash / Card / Credit Company / Scheme / etc. |
| Credit Company | Autocomplete — limit to one insurer. |
| Consultant | Autocomplete on consultants. |
| Department / Site | Department of admission, or wider Site. |
| Discharged status | All / Discharged / Not Discharged. |
| Payment Finalised status | All / Finalised / Not Finalised. |

Press **Search**. The right-hand grid loads matching admissions.

## Result columns

Standard columns include:

- BHT — clickable link to the [Inpatient Dashboard](Inpatient-Admission-Profile-Dashboard).
- Patient (name with title, age, gender).
- PHN / MRN.
- Admission date / time.
- Current room.
- Consultant / MO.
- Payment method.
- Discharged / Clinically Discharged / Payment Finalised status flags.

Click the BHT to open that admission's dashboard.

## Common queries

- **Yesterday's discharges** — From = yesterday 00:00, To = yesterday 23:59, Discharged = Yes.
- **All pending final bills** — Discharged = Yes, Payment Finalised = No.
- **Consultant case-load this week** — Consultant = X, From = start of week.
- **All open admissions in ward 3** — Department = Ward 3, Discharged = No, no date filter.

## Performance note

Wide-open searches (no BHT / patient / date narrowing) can be slow on large datasets. Add at least a date narrowing or a BHT / patient identifier to keep results snappy.

The historic NullPointerException in this search was fixed in [#18550](https://github.com/hmislk/hmis/issues/18550).

## Related searches

The Search submenu also has dedicated views for specific bill types:

| Page | Looks for |
|---|---|
| `/inward/inward_search_service.xhtml` | Service bills against admissions |
| `/inward/inward_search_professional.xhtml` | Professional fee bills |
| `/inward/inward_search_professional_estimate.xhtml` | Estimated professional fee bills |
| `/inward/inward_search_provisional.xhtml` | Provisional bills |
| `/inward/inward_search_final.xhtml` | Final bills |
| `/inward/inward_search_final_check.xhtml` | Final bills by discharge date — see [Final Bill Search by Discharge date](Final-Bill-Search-by-Discharge-date) |

## See also

- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard)
- [Inpatient — Final Bill Generation](Inpatient-Final-Bill-Generation)
- [Final Bill Search by Discharge date](Final-Bill-Search-by-Discharge-date)
