# Referral Reports

Referral reports show which doctors and institutions referred patients, and how much billing came from each referral.

**Path:** Reports → **Referral Reports** (needs the `Reports` privilege)

## Summaries by referring doctor

| Report | Shows |
|---|---|
| **OPD Referral Bill Summary** | OPD bills, grouped by **Referred By** doctor, with the **Count** of bills and their **Value** |
| **Channelling Referral Bill Summary** | The same for channelling bills |
| **Inpatient Referral Bill Summary** | The same for inpatient bills |

## Referral bill lists

| Report | Shows |
|---|---|
| **Institution Referral Bills** | Each OPD bill referred by another institution: **Referring Institution**, **Referral Number**, the institution where it was **Billed At**, and the total |
| **OPD Referrals - for Items** | The same list, item by item (**Item Name** for each bill item) |
| **Doctor Referrals** | Each bill referred by a doctor: **Referral Doctor**, **Patient Name**, **Billed At**, **Billed By** and the total |

The **Doctor Referra Bills** button (spelled this way on screen) opens the same report as **Institution Referral Bills**.

## Running a report

1. Enter the **From Date** and **To Date**.
2. Choose the institution, if the report asks for one.
3. Click **Process**.
4. Use **Excel** to download the table or **Print** to print it.

The referring doctor or institution comes from the referral details entered on the bill. Bills settled without referral details do not appear. See the configuration options that let OPD bills be settled without referral details in [Department Preferences Screen](Department-Preferences).

## Related

- [Reports Index](Reports)
