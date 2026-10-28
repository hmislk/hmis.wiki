# Inpatient Time Service Report

The Time Service Report lists the timed services charged to inpatients, such as oxygen, monitors or other services charged by the minute or hour. It shows how long each service ran and what it cost.

**Path:** Inpatient Analytics → **Service Reports** tab → **Time Service Report**

See [Inpatient Analytics](Inpatient-Analytics) for how to open Inpatient Analytics.

## Which admissions are included

The report includes admissions **discharged** between the **From** and **To** dates. Patients who are still admitted do not appear, even if their timed services are running. Timed services that were removed from the BHT are left out.

## Filters

| Filter | What it does |
|---|---|
| **From / To** | Discharge date range (required) |
| **Timed Item** | Show one timed service only. Leave blank for all. |
| **Institution** | Admissions of this institution only |
| **Site** | Admissions whose department belongs to this site |
| **Department** | Admissions of this department only |

Click **Fill** to run the report.

## Columns

| Column | Meaning |
|---|---|
| BHT Number | The admission the service was charged to |
| Service Name | The timed service |
| Inward Charge Type | The charge category the service is billed under |
| Start Time / Stopped Time | When the service started and stopped |
| Time (Minutes) | How long the service ran |
| Discount | Discount given on the service |
| Adjusted Value | Charge after price adjustments |
| Total | Service charge |
| Creator | User who added the service |

The footer shows the total charge and the total minutes for all listed rows.

## Export and print

- **Excel** downloads the table.
- **Print** prints the report.

## Related

- [Inpatient Timed Services (setup)](Admin-Inpatient-Timed-Services)
- [Add Timed Services to a BHT](Add-TImed-Services-‐-Inward)
- [Inpatient Analytics](Inpatient-Analytics)
