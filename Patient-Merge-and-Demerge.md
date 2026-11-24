# Patient Merge and De-merge

## Overview

When two records exist for the same person, an administrator can **merge** them. The **Primary Patient** record survives. Its bills, encounters and investigations are taken from the **Secondary Patient** record. The secondary record is then deactivated.

A merge can be undone from **Merge History** with **Unmerge**, but the undo has limits. See [Unmerge](#unmerge-reversing-a-merge) before you merge.

Open the tools from **Administration → Data Administration →** tab **Patient Data Management →** button **Patient Data Management**.

---

## Who Can Merge and Unmerge

You need the **Merge Patients** privilege. Without it you do not see the **Manual Merge**, **Deterministic Scan** or **Probabilistic Scan** tabs. An administrator grants it in **Administration → Manage Users**.

---

## When to Use

- A patient was registered twice and both records have bills or visits.
- You want to keep one record for the full history.

Before you merge, check the details on both records (name, PHN, MRN, NIC, date of birth). A wrong merge puts one person's history on another person's record.

---

## Merge Methods

### 1. Manual Merge

Use this when you already know the two records.

1. Open **Administration → Data Administration →** tab **Patient Data Management →** button **Patient Data Management**.
2. Click the **Manual Merge** tab. The **Merge Two Patients** panel opens.
3. In **Primary Patient (survives)**, type at least 2 letters of a name, PHN, NIC or MRN, then pick the record to keep.
4. In **Secondary Patient (will be deactivated)**, pick the duplicate record.
5. Check the **Demographics Preview**. It shows Name, PHN, MRN, NIC, DOB and Phone for both records.
6. Optionally type a **Merge Reason (optional)**.
7. Click **Merge**.
8. Read the warning ("This will permanently merge the secondary patient into the primary and deactivate the secondary. Continue?") and confirm.

When it works, you see **Patients merged successfully.** The two fields are cleared, ready for the next merge.

The search shows up to 20 active patients. Records that are already deactivated do not appear.

What happens to the two records:

- The system keeps a copy of both records as they were before the merge.
- The primary record takes over the secondary record's bills, encounters and investigations (only those that are not cancelled or deleted).
- Any blank detail on the primary record is filled from the secondary record. Details the primary already has are never changed.
- The secondary record is deactivated, with a note saying which patient it was merged into.

### 2. Deterministic Scan

Finds pairs of patients with the same **NIC**, **PHN** or **MRN**. Nothing merges by itself.

1. Open the **Deterministic Scan** tab.
2. Set **Max results (1–500)**.
3. Click **Scan by NIC**, **Scan by PHN**, **Scan by MRN** or **Scan All**.
4. The table shows **Match On**, **Patient A** and **Patient B**. In **Primary**, choose the record to keep.
5. Click **Merge** (or **Dismiss** to skip the pair for now) in **Actions**.

If nothing is found, the table says **No duplicates found.**

### 3. Probabilistic Scan

Finds likely duplicates from similar names, dates of birth and phone numbers.

1. Open the **Probabilistic Scan** tab.
2. Set the maximum number of pairs and the name similarity threshold. The defaults are 100 pairs and 0.92.
3. Run the scan.
4. The table shows a **Score** and **Breakdown** for each pair. Choose the **Primary**, then click **Merge** or **Dismiss**.

Pairs already merged are left out of the results.

---

## What Moves in a Merge

| Moves to the primary patient | Stays with the secondary patient |
|---|---|
| Bills | Everything else (for example deposits, insurance details, family links, appointments, uploads, lab samples, ward stays) |
| Patient encounters (visits and admissions) | |
| Patient investigations | |

Check the secondary record for deposits and other items before merging. They are not moved.

---

## Details Filled From the Secondary Record

| Situation | Result |
|---|---|
| Primary has a value | Primary value is kept |
| Primary is blank, secondary has a value | Secondary value is copied to the primary |
| Both are blank | Stays blank |

This applies to name, NIC, phone, mobile, email, address, date of birth, sex, title, PHN and MRN.

---

## Merge History

Open the **Merge History** tab. Search with **From**, **To**, **Status** and **Merged By**, then click **Search**.

| Column | Meaning |
|---|---|
| Merge Date | When the merge was done |
| Merged By | Who did it |
| Primary Patient | The record that survived |
| Secondary Patient | The record that was deactivated |
| Type | MANUAL, DETERMINISTIC or PROBABILISTIC |
| Reason | The reason typed at merge time |
| Records | How many bills, encounters and investigations moved |
| Status | ACTIVE or REVERSED |
| Actions | **Unmerge** (ACTIVE merges only) |

---

## Unmerge (Reversing a Merge)

1. Open the **Merge History** tab.
2. Find the merge. Its **Status** must be ACTIVE.
3. Click **Unmerge**.
4. Read the warning ("Reverse this merge? Affected records will be re-pointed back to the secondary patient.") and confirm.

When it works, you see **Merge reversed successfully.**

The system moves the recorded bills, encounters and investigations back to the secondary patient, reactivates it, and marks the merge REVERSED. The merge stays in the history.

Limits:

- Bills, encounters and investigations created for the primary patient after the merge stay with the primary patient.
- A record that was changed to a different patient after the merge is not moved back.
- Details copied into the primary record during the merge are not always removed again. Check the primary record after an unmerge.
- Unmerging one merge does not undo other merges of the same patient. Reverse each one on its own.

---

## Understanding Messages

| Message | What to do |
|---|---|
| Please select both a primary and a secondary patient. | Pick both records. |
| Primary and secondary patients must be different. | Pick two different records. |
| Patients merged successfully. | Done. |
| Merge failed: ... | Nothing was confirmed. Check the details and try again, or ask your system administrator. |
| Merge reversed successfully. | Done. Check the primary record. |

---

## Best Practices

- Compare the **Demographics Preview** for both records before you click **Merge**.
- Always type a **Merge Reason**.
- Choose as primary the record with the more complete, more trusted details.
- Check the secondary record for deposits and other items that will not move.

---

## FAQ

**Can I merge a patient that is already deactivated?** No. Deactivated patients do not appear in the search.

**Which record keeps the PHN and MRN?** The primary record keeps its own. A blank one is filled from the secondary record.

---

## Related Articles

- [Patient Data Management](https://github.com/hmislk/hmis/wiki/Patient-Data-Management)
- [Preventing Duplicate Patient Records](https://github.com/hmislk/hmis/wiki/Preventing-Duplicate-Patient-Records)
- [Inactive Patients](https://github.com/hmislk/hmis/wiki/Inactive-Patients)
- [Patient Registration Source](https://github.com/hmislk/hmis/wiki/Patient-Registration-Source)
- [Data Administration](https://github.com/hmislk/hmis/wiki/Admin-Data-Administration)
