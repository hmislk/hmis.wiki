# Patient Relationships

## Overview

The **Patient Relationships** feature allows clinical and administrative staff to record important personal relationships for each patient — such as next-of-kin, guardians, dependents, and emergency contacts. This information is stored on the patient's profile and can be viewed or updated at any time.

Relationships are used to:
- Identify who to contact in an emergency
- Record guardian information for minors or patients lacking capacity
- Document family and dependency structures for clinical planning

---

## Navigation

### Viewing a Patient's Relationships

1. Go to **OPD** (or any module with patient search)
2. Search for the patient
3. Click **View Profile** to open the **Patient Profile** page
4. Scroll down on the left column to find the **Patient Relationships** card

The card lists all recorded relationships with:
- The related person's name
- The relationship type (e.g., Guardian, Next of Kin)
- The related person's contact number

---

## How to Add a Relationship

1. Open the **Patient Profile** page for the desired patient
2. In the **Patient Relationships** card, click **Add Relationship**
3. In the dialog that opens:
   - **Related Patient** — type at least 2 characters of the related person's name, NIC, or phone number to search. Select the correct patient from the dropdown.
   - **Relationship Type** — select the type of relationship from the list (see types below)
4. Click **Save**
5. The new relationship appears immediately in the table

> **Note:** The related person must already be registered as a patient in the system. If they are not, register them first via **New Patient**.

---

## How to Remove a Relationship

1. Find the relationship in the **Patient Relationships** table on the patient profile
2. Click **Remove** on that row
3. Confirm the action in the prompt
4. The relationship is removed from the display (it is soft-deleted and preserved in the database for audit purposes)

---

## Relationship Types

The following relationship types are available system-wide:

| Type | Description |
|------|-------------|
| Next of Kin | Closest living relative |
| Guardian | Legal or appointed guardian (common for minors) |
| Dependent | A person who depends on this patient financially or medically |
| Spouse | Married partner |
| Parent | Biological or adoptive parent |
| Child | Biological or adoptive child |
| Sibling | Brother or sister |
| Emergency Contact | Primary contact in case of emergency |
| Other | Any other relationship not listed above |

---

## Admin: Viewing Relationship Types

System administrators can view the full list of available relationship types at:

**Admin → Items → Relationships**  
**Admin → LIMS → Relationships**  
**Admin → Inpatients → Relationships**

All three links open the same reference page. The relationship types are system-defined and cannot be added or removed from the admin UI.

---

## QA Test Cases

Use the following test cases to verify the feature is working correctly after deployment:

| # | Test | Steps | Expected Result |
|---|------|-------|-----------------|
| 1 | Relationships card visible | Open any patient profile | "Patient Relationships" card appears in left column |
| 2 | Add Guardian | Click Add, search patient, select "Guardian", save | Row appears in table with correct name and type |
| 3 | Add Next of Kin | Add with type "Next of Kin" | Row shows related person's contact number |
| 4 | Relationship persists | Reload the patient profile page | Relationships still listed |
| 5 | Remove relationship | Click Remove, confirm | Row disappears from table |
| 6 | Admin page — Items | Navigate to Admin → Items → Relationships | Table of 9 relationship types loads |
| 7 | Admin page — LIMS | Navigate to Admin → LIMS → Relationships | Same table loads |
| 8 | Admin page — Inpatients | Navigate to Admin → Inpatients → Relationships | Same table loads |
| 9 | Old URL removed | Visit `/rh/faces/relationships.xhtml` directly | 404 Not Found |
| 10 | Privilege check | Log in as user without `AdminPatientRelationships` privilege, navigate to Admin → Relationships | "Not Authorized" message shown |
| 11 | No patient loaded | Navigate to patient profile when no patient selected | Relationships card shows "No relationships recorded" |
| 12 | Related patient search | Type 2+ chars in Related Patient field | Autocomplete suggestions appear |

---

## Related Pages

- [Patient Profile](OPD-Patient-Profile) — the main patient record page
- [Family Membership](Family-Membership) — for managing membership-linked family groups (separate from clinical relationships)
