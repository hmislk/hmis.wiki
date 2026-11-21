# Setting Up an Outside Registrar

## Overview

An outside registrar is a person at a partner clinic or an agent who registers patients for your hospital but must not see the whole patient list. You give them a user who can reach only the patient registration icons on the home page and who can search only the patients they (or their own institution) registered.

> **Release note:** the privilege **Restrict Patient Search To Own Registrations** is not in every version. It is available only in the release that includes it (change #25887). Until your site is on that release, the privilege does not appear in the list and the search is not restricted.

## When to Use

- A partner clinic registers patients that your hospital later bills.
- An agent captures patient details but must not browse other patients' records.
- You want to cut down duplicate registrations without exposing everyone's details.

## How to Use

### 1. Create the user

1. Click **Administration** (spanner icon), then **Manage Users**.
2. Click **Add New User** and fill in the required details. Name, Address, Mobile, Username and Password are mandatory, and the username must be unique.
3. Make sure the user has system access (can log in), then click **Save User**.

See [Add a new user](Add-a-new-user) and [Creating and Managing Users](Admin-Creating-and-Managing-Users).

### 2. Give the registration icon on the home page

1. In **Administration → Manage Users**, select the user.
2. Click **Manage User Icons**.
3. Select a department and click **List Icon**.
4. In **Icon to add**, choose **Patient Lookup & Registration** (or **Patient Lookup** and **Add New Patient**) and add it.

See [User Icons](Admin-User-Icons).

### 3. Give the privileges

Select the user and click **Manage Privileges**. Under the **OPD** group:

| Privilege | Set it? | Why |
|---|---|---|
| **Pre Billing** | Yes | The registration icons on the home page show only with this privilege |
| **Restrict Patient Search To Own Registrations (own user or own institution only)** | Yes | Limits patient search to patients registered by this user or this user's institution |
| **Billing Menu** | No | This opens the wider OPD menu. Leave it off so the registrar sees only the home page icons |

Do not add other OPD, cashier or search privileges unless the registrar needs them.

### 4. Check the result

Log in as the registrar. The home page shows only the icons you added. Open **Patient Lookup & Registration** and search: only patients registered by this user or this user's institution are found.

## Understanding Messages

If the patient the registrar searches for was registered by someone else, the search returns no result. The registrar then registers the patient again; an administrator can later merge true duplicates (see [Patient Merge and De-merge](Patient-Merge-and-Demerge)).

## Best Practices

- Create one user per person. Do not share a login between agents.
- Use a role if you have many registrars, so the setup is identical.
- Review duplicates regularly. See [Preventing Duplicate Patient Records](Preventing-Duplicate-Patient-Records).

## Troubleshooting

| Problem | Solution |
|---|---|
| The icon does not appear on the home page | Check that the user has **Pre Billing** and that the icon was added for the department they log in to |
| The user sees the OPD menu | Remove the **Billing Menu** privilege |
| The restriction privilege is not in the list | The site is not yet on the release that includes it. Ask your support team about upgrading |
| The registrar still finds all patients | Confirm the restriction privilege is set for the same department they log in to |

## Configuration (Admin)

Needed: **AdminManagingUsers** privilege to manage users, icons and privileges. No application option is involved.

## FAQ

**Does this stop the registrar from registering a patient?** No. Registration still works; only the search is limited.

**Can the registrar see bills?** Not unless you give those privileges. This setup gives only the registration icons.

## Related

- [Patient Lookup & Registration](Patient-Lookup-&-Registration)
- [Patient Data Management](Patient-Data-Management)
