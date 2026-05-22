# Admin — Theatre Departments

## Overview

Theatre Departments represent the physical operating theatres in your facility — for example, "OT 1", "Minor OT", "Cath Lab". Each theatre is set up as a department with type **Theatre** and is used throughout the system for reporting, stock management, and OT room-wise surgery tracking.

## When to Use

- Setting up a new operating theatre room before it goes live
- Renaming or deactivating an existing theatre
- Ensuring OT rooms appear in theatre reports and room-wise surgery counts

## Required Privilege

**InwardAdministration** (or a role with system administration access)

## Navigating to Theatre Departments

1. Click **Administration** in the main menu
2. Click **Manage Inpatient Services**
3. Look for the **Theatre** or **Departments** section and select **Theatre Departments**

> **Note:** Theatre departments may also be managed under the general Departments administration area. The department type is set to **Theatre** automatically when created from this section.

## Adding a New Theatre

1. Click **Add New** (or the **+** button) to open the theatre entry form
2. Fill in the required fields:

| Field | Description |
|---|---|
| **Name** | The display name for this theatre, e.g., "OT 1", "Minor Theatre", "Cath Lab" |
| **Code** | A short code for the theatre (optional but recommended for reports) |
| **Description** | Additional notes about the theatre (optional) |

3. Click **Save** — the theatre is created with department type **Theatre** automatically
4. A success message confirms the record was saved

## Editing a Theatre

1. Find the theatre in the list
2. Click the **Edit** button (pencil icon) next to it
3. Modify the name or other fields as needed
4. Click **Save** to apply changes

## Deactivating a Theatre

To remove a theatre from active use without permanently deleting it:

1. Find the theatre in the list
2. Click the **Delete** button next to it
3. Confirm the action — the theatre is soft-deleted (marked as retired) and no longer appears in active selections

> **Important:** Deactivating a theatre does not affect historical records — past surgery bills assigned to that theatre remain intact.

## Searching Theatres

Use the search box to filter the list by theatre name. Type part of the name and the list updates automatically.

## Best Practices

- Use consistent, clear naming conventions — e.g., "OT 1", "OT 2" — so staff can identify rooms easily in dropdowns and reports
- Create separate entries for the Cath Lab, Minor OT, and major OTs if they have different staffing or billing structures
- Assign the correct department to theatre services so charges are grouped correctly in inpatient bills

## Related Features

- [Admin — Theatre Services Configuration](Admin-Theatre-Services-Configuration) — Services linked to specific theatre departments
- [Theatre Reports Overview](Theatre-Reports-Overview) — OT room-wise surgery count and utilisation reports
- [Theatre Management Module Overview](Theatre-Management-Module-Overview)
