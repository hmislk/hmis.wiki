# Patient Data Management

## Overview

The **Patient Data Management** section is a dedicated area within Data Administration for managing patient record quality, deduplication, and lifecycle. It brings together all tools that affect patient records at an administrative level in one place.

**Navigation:** Administration → Data Administration → Patient Data Management

> **Required privileges:** Tools in this section require `MergePatients` (for merge/unmerge/scan) or `AdminInactivePatients` (for Inactive Patients). Both are granted via Administration → Manage Users.

---

## Available Tools

### Manual Merge

Merge two specific patient records into one. Use this when you have already identified a duplicate pair. See [Patient Merge and De-merge — Manual Merge](https://github.com/hmislk/hmis/wiki/Patient-Merge-and-Demerge#1-manual-merge).

### Deterministic Scan

Automatically scan for patients sharing an identical **NIC**, **PHN**, or **MRN**. These are near-certain duplicates. Results are shown in a review list — no merge happens automatically. See [Patient Merge and De-merge — Deterministic Scan](https://github.com/hmislk/hmis/wiki/Patient-Merge-and-Demerge#2-deterministic-scan).

### Probabilistic Scan

Surface likely duplicates using **fuzzy name matching** (Jaro-Winkler), **date-of-birth comparison**, and **phone digit matching**. The user reviews each suggested pair and decides whether to merge or dismiss. See [Patient Merge and De-merge — Probabilistic Scan](https://github.com/hmislk/hmis/wiki/Patient-Merge-and-Demerge#3-probabilistic-scan).

### Merge History

View all past merge events, filter by date range, status, or user, and access the **Unmerge** function for active merges. See [Patient Merge and De-merge — Merge History](https://github.com/hmislk/hmis/wiki/Patient-Merge-and-Demerge#merge-history).

### Inactive Patients

View all currently deactivated patient records and reactivate them if needed. See [Inactive Patients](https://github.com/hmislk/hmis/wiki/Inactive-Patients).

---

## When to Use Each Tool

| Situation | Tool |
|---|---|
| You know exactly which two records are duplicates | Manual Merge |
| You want to find all patients whose NIC appears twice | Deterministic Scan |
| You want to find likely duplicates by name/DOB/phone | Probabilistic Scan |
| You need to reverse a merge made in error | Merge History → Unmerge |
| A patient was deactivated but needs to be active again | Inactive Patients |
| A merged patient needs to be split back into two records | Merge History → Unmerge |

---

## Related Articles

- [Patient Merge and De-merge](https://github.com/hmislk/hmis/wiki/Patient-Merge-and-Demerge) — detailed merge, scan, and unmerge guide
- [Preventing Duplicate Patient Records](https://github.com/hmislk/hmis/wiki/Preventing-Duplicate-Patient-Records) — staff guidance on avoiding duplicates at registration
- [Inactive Patients](https://github.com/hmislk/hmis/wiki/Inactive-Patients) — managing deactivated records
- [Data Administration](https://github.com/hmislk/hmis/wiki/Admin-Data-Administration) — full data administration hub
