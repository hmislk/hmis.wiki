# Admin — Inpatient Module Behaviour (Config Keys)

The Inpatient module behaviour is controlled by Application Option (config key) settings. These are managed via `Administration → Manage Institutions → Preferences → Application Options` (filter by "Inward" or "Admission"). All keys are boolean unless stated otherwise.

---

## BHT Number Configuration

| Config Key | Default | Effect |
|---|---|---|
| `BHT Number can be edited at the time of admission` | `true` | Allows staff to override the auto-generated BHT number at admission |
| `Generate Separate BHT Number Series for Each Institution` | `false` | When enabled, each institution generates its own independent BHT sequence with the institution code as a prefix |
| `BHT Number Shows Only Year And Number` | `false` | The BHT number is the year and a running number, e.g. `2026/0059`, with no admission type name. All admission types then share one series. The institution code is still added in front when each institution has its own series |
| `Reset BHT Number Series Every Year` | `false` | The series starts again from 1 each January. Works only when the year is part of the BHT number |
| `BHT Number Series Is Shared Across Admission Types` | `false` | All admission types draw from one counter, even when the admission type name stays in the number |
| `BHT Number Minimum Digits` (number) | `0` | Pads the running number with zeros to at least this many digits (4 gives `0001`). 0 = no padding |

**Video:** [BHT numbers by year (2026/0001), one series for all admission types](https://youtu.be/9G5O2Afpq8E) (about 4 min).

For one `2026/0001` series across all admission types that restarts every year: switch on **BHT Number Shows Only Year And Number** and **Reset BHT Number Series Every Year**, set **BHT Number Minimum Digits** to 4, then click **Reload Config** on the Application Options page. The new number shows in the **BHT** box on Patient Admit as soon as you pick the admission type.

---

## Payment Bill Number Configuration

| Config Key | Default | Effect |
|---|---|---|
| `Bill Number Generation Strategy - Unique Serial Per Admission Type for Inward Payments` | `false` | When enabled, Make a Payment, Make a Deposit, and Post Final Bill Payment bill numbers each get a separate serial counter per Admission Type (e.g. BHT vs OPD Card) instead of one shared sequence. See [Admin — Separate Bill Number Serial Per Admission Type](Admin-Bill-Number-Serial-Per-Admission-Type) for full details. |

---

## Room Assignment

| Config Key | Default | Effect |
|---|---|---|
| `Patient admission and room assignment are simultaneous processes.` | `true` | When `true`, the room is accepted at the time of admission and room billing starts immediately. When `false`, the room must be accepted by ward staff before billing begins. See [Inpatient — Room Assignment Modes and Billing](Inpatient-Room-Assignment-Modes-and-Billing) for full details. |

---

## Claimable / Insurance

| Config Key | Default | Effect |
|---|---|---|
| `Inward Admission - Show Claimable Field` | `false` | Shows or hides the Claimable checkbox on the admission form |
| `Inward Admission - Claimable Required For` | `None` | Short text: `None`, `Credit`, `Cash`, or `All` — when payment mode matches, Claimable becomes required |
| `Inward Admission - Auto Apply Claimable For Credit` | `false` | Automatically sets Claimable = true when payment mode is Credit |
| `Inward Admission - Auto Mark Claimable for Credit Admissions` | `false` | Marks all credit admissions as claimable automatically |
| `Inward Patient Admit - Credit Companies Require Reference Number` | `false` | Makes reference number mandatory when payment mode is Credit |
| `Inward Admission - Find And Fill Last Used Credit Companies of a Patient` | `false` | Pre-fills credit company with the patient's last used company |

---

## Mandatory Patient Fields at Admission

| Config Key | Default | Effect |
|---|---|---|
| `Inward Admission - Mandatory Fields Enabled` | `false` | Master switch — enables all mandatory field checks below |
| `Patient Details Required in Patient Admission` | `false` | Requires patient detail fields to be filled |
| `Patient Title is Required in Patient Admission` | `false` | Title (Mr/Mrs/etc.) is required |
| `Patient Gender is Required in Patient Admission` | `false` | Gender is required |
| `Patient Age is Required in Patient Admission` | `false` | Age or date of birth is required |
| `Patient Name is Required in Patient Admission` | `false` | Full name is required |
| `Patient Address is Required in Patient Admission` | `false` | Address is required |
| `Patient NIC is Required in Patient Admission` | `false` | NIC/Passport number is required |
| `Inward Admission - Exempt Baby, Baby Of and Master Titles from Patient NIC Requirement` | `false` | When on, a patient whose title is Baby, Baby Of or Master can be admitted without a NIC. Covers both the cash NIC check above and `Inward Admission - Patient NIC Required for Credit Admissions`. A NIC that is typed in is still saved. All other titles, and patients with no title, still need a NIC |
| `Patient Phone Number is Required in Patient Admission` | `false` | Phone number is required |
| `Patient Admit - Require Referred From in Patient Admission` | `false` | "Referred From" field is required |
| `Patient Insurance - Show Expiry Alert on Admission` | `false` | Shows an alert if the patient's insurance is expired at admission |

---

## Mandatory Admission Fields

| Config Key | Default | Effect |
|---|---|---|
| `Inward Admission - Medical Officer Required` | `false` | Medical officer selection is required |
| `Inward Admission - Primary Reason Required` | `false` | Primary reason for admission is required |
| `Inward Admission - Comments Required` | `false` | Comments/reference field is required |
| `Inward Admission - Referring Doctor Required` | `false` | Referring doctor is required |
| `Inward Admission - Referring Staff Required` | `false` | Referring staff member is required |
| `Inward Admission - Referral Institution Required` | `false` | Referring institution is required |
| `Inward Admission - Workplace Required` | `false` | Patient workplace is required |
| `Inward Admission - Referral Number Required` | `false` | Referral number is required |

---

## Mandatory Guardian Fields

| Config Key | Default | Effect |
|---|---|---|
| `Guardian Details Required in Patient Admission` | `false` | Enables guardian field validation |
| `Guardian Title is Required in Patient Admission` | `false` | Guardian title is required |
| `Guardian Name is Required in Patient Admission` | `false` | Guardian name is required |
| `Guardian NIC is Required in Patient Admission` | `false` | Guardian NIC is required |
| `Guardian Address is Required in Patient Admission` | `false` | Guardian address is required |
| `Guardian Mobile Number is Required in Patient Admission` | `false` | Guardian mobile is required |
| `Guardian Home Phone Number is Required in Patient Admission` | `false` | Guardian home phone is required |
| `Guardian Relationship is Required in Patient Admission` | `false` | Relationship to patient is required |
| `Inward Admission - Require Guardian Name and NIC for Baby, Baby Of, Master Titles and Claimable Admissions` | `false` | When on, the admission is blocked unless a guardian name and guardian NIC are entered, if the patient's title is Baby, Baby Of or Master, or the admission is Claimable (Credit). Applies even if the patient has their own NIC, and a value of only spaces counts as blank. Checked when the admission is created; Rapid / Temp A&E and On Admission Death admissions, Edit Admission Details and Mark as Verified are not affected. Works independently of the guardian options above and does not repeat a message they already show |

---

## Final Bill Behaviour

| Config Key | Default | Effect |
|---|---|---|
| `Show an Intermediate Bill on Final Bill Edit` | `false` | Shows a "Process Bill" button that generates a preview before Settle |
| `Show Print Button For Intermediate Bill on Final Bill Edit` | `false` | Shows a print button for the intermediate preview bill |
| `Show Save Provisional on Final Bill Edit` | `false` | Shows a "Save Provisional Bill" button on the final bill page |

---

## Other

| Config Key | Default | Effect |
|---|---|---|
| `Restirct Inward Admission Search to Logged Department of the User` | `false` | Limits admissions search results to the user's current department (note: intentional typo in key name — database compatibility) |
| `Use BHT print template with header and logo` | `false` | Switches the BHT print layout to a template that includes the hospital header and logo |
| `Enable Collecting Payments on Add Services & Investigations on Inward` | `false` | When true, the Services & Investigations page includes a payment collection step |

---

---

## Add Services Fee and Print Options

These are managed via the **Add Services and Investigations** page's own **Config** button rather than the general Application Options search. See [Admin — Add Services Fee Configuration](Admin-Inward-Add-Services-Fee-Configuration) for the full list, including the per-department site-based fee option (`Inward Bill Fees are based on the site for <department name>`).

---

## Related Articles

- [Application Options](Application-Options) — how to set config keys
- [Admin — Separate Bill Number Serial Per Admission Type](Admin-Bill-Number-Serial-Per-Admission-Type) — per-admission-type serial for Make a Payment, Make a Deposit, and Post Final Payment bills
- [Admin — Inpatient Module Configuration Overview](Admin-Inpatient-Module-Configuration-Overview) — all admin sub-pages
- [Admin — Add Services Fee Configuration](Admin-Inward-Add-Services-Fee-Configuration) — fee scoping and print options for the Add Services page
- [Inpatient — Admit a Patient](Inpatient-Admit-a-Patient) — admission form affected by most of these keys
- [Inpatient — Room Assignment Modes and Billing](Inpatient-Room-Assignment-Modes-and-Billing) — full explanation of simultaneous vs deferred room acceptance and billing start time
