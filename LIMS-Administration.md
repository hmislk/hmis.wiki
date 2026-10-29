# LIMS Administration

This section covers all configuration tasks performed by the lab administrator — setting up investigations, configuring report formats, mapping analyzers, managing collecting centres, and maintaining master data. These tasks are performed once (or updated periodically) and determine how the lab operates day-to-day.

---

## Investigation Master Data

| Task | Article |
|---|---|
| Create and configure investigations (tests) | [Managing Investigations](https://github.com/hmislk/hmis/wiki/Manage-Services-‐-LIMS) |
| Add parameters and result items to an investigation | [Investigation Items & Parameters](https://github.com/hmislk/hmis/wiki/LIMS-Admin-Investigation-Items) |
| Set up reference ranges (normal ranges) | [Reference Ranges](https://github.com/hmislk/hmis/wiki/LIMS-Admin-Reference-Ranges) |
| Configure value flags and critical value messages | [Value Flags](https://github.com/hmislk/hmis/wiki/LIMS-Admin-Value-Flags) |
| Set validation rules (mandatory fields, absolute limits) | [Investigation Validation Rules](https://github.com/hmislk/hmis/wiki/LIMS-Admin-Investigation-Validation) |

---

## Report Format Design

| Task | Article |
|---|---|
| Create a report format and link it to an investigation | [Report Formats](https://github.com/hmislk/hmis/wiki/LIMS-Admin-Report-Formats) |
| Define report layout (column positions, fonts, headings) | [Report Items & Layout](https://github.com/hmislk/hmis/wiki/LIMS-Admin-Report-Items) |
| Map report items to an analyzer for automation | [Analyzer Automation Mapping](https://github.com/hmislk/hmis/wiki/LIMS-Admin-Analyzer-Automation) |

---

## Sample & Container Master Data

| Task | Article |
|---|---|
| Manage sample types, containers, and specimens | [Managing Metadata](https://github.com/hmislk/hmis/wiki/Manage-Metadata-‐-LIMS) |
| Manage antibiotic master list (for microbiology) | [Antibiotic Master Data](https://github.com/hmislk/hmis/wiki/LIMS-Admin-Antibiotics) |

---

## Analyzer & Machine Setup

| Task | Article |
|---|---|
| Register a new analyzer (machine) in the system | [Machine Setup](https://github.com/hmislk/hmis/wiki/LIMS-Admin-Machine-Setup) |
| Configure analyzer interfacing (HL7, ASTM) | [Analyzer Interfacing](https://github.com/hmislk/hmis/wiki/LIMS-Analyzer-Interfacing) |
| Install and configure the middleware | [Analyzer Middleware](https://github.com/hmislk/hmis/wiki/LIMS-Analyser-Middleware) |
| Middleware REST API reference | [Middleware API](https://github.com/hmislk/hmis/wiki/LIMS-Middleware-API) |

---

## Collecting Centre Administration

| Task | Article |
|---|---|
| Create and configure a collecting centre | [Collecting Centre Setup](https://github.com/hmislk/hmis/wiki/LIMS-Admin-Collecting-Centre-Setup) |
| Configure fees, commission, and credit limits | [Collecting Centre Billing Configuration](https://github.com/hmislk/hmis/wiki/LIMS-Admin-Collecting-Centre-Billing) |

---

## Bulk Operations

- **Bulk Delete Investigations** — Remove multiple retired investigations at once.
- **Bulk Un-Delete Investigations** — Restore previously deleted investigations.
- **Upload Investigations** — Import a set of new investigations from a spreadsheet.
- **Upload Lab Items** — Bulk-import investigation parameters from a file.

Access these from **Administration → Manage Items → Bulk Transactions tab (delete and un-delete) and Administration → Manage Lab Services → Manage Investigations tab → Upload Investigations / Manage Stocks tab → Upload Lab Items**.

---

## Other Configuration

- **SMS Messaging setup** — configure the SMS gateway for patient notifications. See [Sending SMS Notifications](https://github.com/hmislk/hmis/wiki/LIMS-Sending-SMS).
- **Lab setup** — institution-level lab settings (department assignments, default lab, etc.).

---

## Help & Troubleshooting

- [Knowledgebase & FAQ](https://github.com/hmislk/hmis/wiki/LIMS-Knowledgebase)

---

[Back to LIMS](https://github.com/hmislk/hmis/wiki/LIMS)
