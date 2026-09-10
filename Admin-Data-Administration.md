# Data Administration and Schema Utilities

## Overview

The Data Administration module (labelled **Manage Metadata** in the menu) is a collection of system maintenance, data quality, and diagnostic utilities. It is intended for use by system administrators and is not part of regular clinical operations. The tools here help with database schema checks, bill error investigation, data corrections, and system process management.

## Navigating to Data Administration

1. Click **Administration** in the main menu
2. Click **Manage Metadata**
3. The **Manage Metadata** hub opens with a left navigation panel

> **Required privilege:** AdminItems

## Available Sections

### Manage Processes

| Button | Description |
|---|---|
| **Process Definition** | Define automated process workflows |
| **Process Definition Step** | Define steps within a process |
| **Process Definition Step Action** | Define actions at each step |

### Schedules

| Button | Description |
|---|---|
| **Scheduled Process Configuration** | Configure processes that run on a timer |

### Upload

| Button | Description |
|---|---|
| **Members** | Bulk upload membership data |

### Analysis Report Templates

| Button | Description |
|---|---|
| **Add New Template** | Create a custom analysis report template |
| **List Templates** | View all report templates |

### Manage Frontend Website

Content management for the patient-facing website, including short/long content items, list contents, images, languages, templates, and template components.

### Manage Data Entry Forms

Create and list custom data entry form designs using the form builder.

### Data

| Button | Description |
|---|---|
| **Generate Historical Record** | Create a historical data snapshot for archival or reporting |
| **Historical Record List** | View previously generated historical records |
| **Archive Old Stock History** | Archive stock history records older than a threshold (requires ArchiveOldStockHistory privilege) |

### Search & Lists

| Button | Description |
|---|---|
| **Search Any Bill** | Universal bill search across all modules (requires Search privilege) |
| **Bills with Errors** | Lists bills that have data integrity issues |
| **OPD Bills and Bill Items** | Browse OPD billing data with item-level detail |
| **Bill Summary** | Aggregate bill summary view |
| **List Payments** | View payment records |
| **List OPD Services** | View OPD service/investigation list |
| **OPD Service Department List** | Mapping of services to departments |
| **Download Log Files** | Access server log files for diagnostics |
| **Fill Missing Dept Bill Number** | Repair bills missing department bill numbers |
| **Bill Dept ID Editor** | Correct department ID assignments on bills |

## Missing Database Fields

The **missing_database_fields.xhtml** page performs a schema audit — comparing the current database schema against a reference version and identifying any fields that are missing from the database tables. This is used to detect incomplete database migrations.

It features:
- **DDL Version Check** — compares the wiki DDL version against the stored `DATABASE_DDL_VERSION` ConfigOption, treating the stored version as current only when it's a real, parseable version string that is already at or after the wiki's; an older, unset, or unrecognized stored value (e.g. a hospital whose schema was never checked) is treated as not-yet-current
- If the stored version isn't confirmed current, runs the full legacy field scan
- Displays a list of missing fields with migration SQL

Navigate via the Search & Lists section or directly from the metadata index.

## When to Use These Tools

- **Bills with Errors** — when a report shows unexpected zero totals or data gaps
- **Fill Missing Dept Bill Number** — after a deployment when some bill numbers were not generated
- **Missing Database Fields** — after upgrading HMIS to verify the database is fully current
- **Search Any Bill** — for cross-module bill investigation
- **Archive Old Stock History** — before a reporting period to reduce table size

## Technical Notes (Admin/Developer)

The hub is managed by `DataAdministrationController.navigateToAdminDataAdministration()`. Schema audit is implemented in `DataAdministrationController.checkMissingFields()`. The DDL version check compares `configOptionApplicationController.getShortTextValueByKey('DATABASE_DDL_VERSION')` against the wiki page version string. Tools in the "Search & Lists" and "Data" sections access the `Bill`, `Payment`, `BillItem`, and related entities directly.

## Patient Data Management

The **Patient Data Management** section is a dedicated hub for patient record quality and deduplication tools. It is accessible from the Data Administration page and contains:

| Tool | Description |
|---|---|
| **Manual Merge** | Merge two specific patient records into one |
| **Deterministic Scan** | Find patients sharing an identical NIC, PHN, or MRN |
| **Probabilistic Scan** | Surface likely duplicates by fuzzy name, DOB, and phone matching |
| **Merge History** | View all past merges; unmerge (reverse) any active merge |
| **Inactive Patients** | View deactivated records and reactivate them |

See [Patient Data Management](https://github.com/hmislk/hmis/wiki/Patient-Data-Management) and [Patient Merge and De-merge](https://github.com/hmislk/hmis/wiki/Patient-Merge-and-Demerge) for full details.

> **Required privileges:** `MergePatients` for merge/scan/unmerge; `AdminInactivePatients` for the Inactive Patients section.

---

## Related Features

- [Patient Data Management](https://github.com/hmislk/hmis/wiki/Patient-Data-Management) — patient deduplication and lifecycle tools
- [Patient Merge and De-merge](https://github.com/hmislk/hmis/wiki/Patient-Merge-and-Demerge) — merge, scan, unmerge guide
- [Inactive Patients](https://github.com/hmislk/hmis/wiki/Inactive-Patients) — managing deactivated records
- [Audit Events — Overview and Viewing](Admin-Audit-Events-Overview)
- [Application-Level Configuration](Admin-Application-Level-Configuration)
- [OPD Services Overview](Admin-OPD-Services-Overview)
