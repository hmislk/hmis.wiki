# Privacy and Data Protection in HMIS

## Overview

HMIS is software that a hospital installs and runs on its own servers. The hospital keeps its data. This page explains what personal data HMIS can hold, who is responsible for it, and which security features help the hospital protect it.

## What personal data HMIS can hold

- **Patients:** name, sex, date of birth or age, national identity card number, phone numbers, address, and clinical and billing records.
- **Staff and doctors:** name, contact details, registration number, and payroll or attendance data if the hospital uses the HR module.
- **Users:** login name, a hashed password, login history and the actions the user does.

The hospital decides which of these fields it fills in.

## Who is responsible for the data

The hospital that runs HMIS is the **data controller**. The hospital decides what HMIS stores and for how long. The hospital also decides who can see the data.

The HMIS project does not host hospital data. The project does not receive hospital data unless the hospital turns on an integration, for example SMS or e-mail.

## Laws

A hospital must follow the Sri Lanka Personal Data Protection Act, No. 9 of 2022. A hospital in another country must follow the law of that country. Where it applies, the hospital can also follow the principles of the EU General Data Protection Regulation (GDPR).

HMIS does not claim any certification. HMIS gives the hospital tools to meet its legal duties. The hospital must set up and use these tools.

## Security features

| Feature | What it does | Where to set it |
|---|---|---|
| Privileges | Each user sees and does only what the administrator allows. | **Administration** → **Manage Users** → **Manage Users** tab → **View Staff Users** → select the user → **Manage Privileges** |
| Hashed passwords | HMIS stores a one-way hash of each password, not the password. | Automatic |
| Password rules | Set password strength, expiry, reuse limit and forced change. | **Administration** → **Manage Institutions** → **Preferences** → **Application Options**. See [Password and Login Security Configuration](Admin-Password-and-Login-Security-Configuration). |
| Authenticator app (2FA) | The user also enters a 6-digit code from an authenticator app (TOTP). | Turn on the options **Enable authenticator app two-factor login** and, if you want it for all users, **Require authenticator app two-factor login for all users** in **Application Options**. For one user, tick **Require Authenticator App (2FA)** on the user page. |
| Link or reset an authenticator | A user links the app. An administrator can unlink it if the user loses the phone. | User menu → **My Authenticator App**. Administrator: user page → **Reset Authenticator**. |
| Session time-out | HMIS logs out an idle user after 60 minutes. | Fixed in the installation. Your technical team can change it. |
| Login history | Shows who logged in, when, and from which IP address. | **Administration** → **Manage Users** → **Manage Users** tab → **View User Logins** |
| Audit events | Records who created, changed or deactivated key records, and when. | **Administration** → **Manage Metadata** → **Audit** tab → **All Audit Events**. See [Audit Events Overview](Admin-Audit-Events-Overview). |
| Deactivate a user | Stops a person from logging in. | User page → clear **User is Active** → **Save** |

## Hospital duties

- Use HTTPS (TLS) for all access to HMIS. HMIS does not set this up by itself. Your technical team sets it up on the web server.
- Make regular backups. Test that you can restore them. Keep them in a safe place.
- Review user access often. Remove privileges and users that are not needed.
- Train all staff on privacy, password care and the rules of the hospital.
- Turn on the password rules and two-factor login.
- Have a plan for a data breach. Know who to tell, inside the hospital and as the law requires.
- Decide how long records are kept, and follow that rule.

## Export or correct a patient's data

- **To correct data:** click **Patient Lookup & Registration**, find the patient, and click **Edit**. Change the details and save.
- **To export data:** open a report or list that shows the data. Click the **Excel** or **PDF** button where the page has one. Give the file to the patient only after the hospital checks who asks.
- If the patient asks for all of their data, ask your system administrator. The administrator can get it from the database.

## Report a security problem

Do not post security problems in a public GitHub issue. Email the project maintainers through the contact on the GitHub repository.

Security contact: <to be added>
