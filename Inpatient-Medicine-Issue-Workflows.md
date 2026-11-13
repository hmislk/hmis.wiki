# How Inpatients Get Medicines

**Video:** [Inpatient medicines: ward request, porter issue, ward receive and administration](https://youtu.be/rTlHg_7G8Sc) (about 5 min). More videos are in the [Video Library](Video-Library).

## Overview

An inpatient can receive medicines from the pharmacy in two ways. Both are always available. There is no setting to switch either one on or off, and no setting to skip a step inside one. Your hospital decides which way each ward uses.

| | A. Direct Issue | B. Request |
|---|---|---|
| Who starts it | Pharmacy | Ward |
| Porter needed | No | Yes, pharmacy must select one |
| Pharmacy stock | Reduced when pharmacy issues | Reduced when pharmacy issues |
| Patient billed | When pharmacy issues | When pharmacy issues |
| Ward stock | Not used | Goes up on receive, goes down when administered doses are deducted |

## When to Use

- Use **Direct Issue** when the pharmacy can issue straight to the patient and you do not want a porter or ward receive step. A hospital that does not want a porter should use Direct Issue.
- Use the **Request** way when the ward asks for medicines, a porter carries them, and the ward keeps them as ward stock until nurses give them.

## A. Direct Issue to BHTs

1. Pharmacy opens **Direct Issue to BHTs (Native SQL)** (see "Where to find each action" below).
2. Pharmacy selects the patient's admission (BHT) and adds the medicines.
3. Pharmacy settles the issue. Pharmacy stock goes down and the patient is billed.

Nothing else is needed. For the full steps see [Direct Issue to BHTs from Pharmacy](Direct-Issue-to-BHTs-from-Pharmacy).

## B. Request workflow

1. **Ward requests.** The ward opens **Request Medicines from Pharmacy** (or **Request from Pharmacy** on the patient's dashboard) and clicks **Settle Request**. See [Request Medicine from Pharmacy](Request-Medicine-from-Pharmacy).
2. **Pharmacy issues for the request to a porter.** Pharmacy opens **BHT Issue Requests**, picks the request and issues it. You must select the porter (the staff member carrying the medicines); the issue is refused without one. Pharmacy stock goes down and the patient is billed. See [Inward BHT Issue Against Request](Inward-BHT-Issue-Against-Request).
3. **Ward receives from the porter.** Ward staff open **Receive Medicines from Pharmacy** and receive the medicines. Ward stock goes up.
4. **Nurse records each dose.** On the patient's **Ward Medications** page, click **Administer** for each dose given. See [Ward Medication Administration and Stock Deduction](Ward-Medication-Administration-and-Stock-Deduction).
5. **Deduct from ward stock.** Click **Deduct Administered from Ward Stock**, review the doses and click **Deduct from Ward Stock**. Ward stock goes down for every administered dose of your department.

## Where to find each action

Actions for one patient are on that patient's **Inpatient Dashboard**. Actions for all patients are on the **Nursing Dashboard** and in the main menu.

To reach a patient's dashboard, click **Inpatient → Search → Admissions**, find the admission and click **Inpatient Dashboard**. The medicine actions are in the **Pharmaceuticals & Consumables** panel (see [Admission Profile Dashboard](Inpatient-Admission-Profile-Dashboard)).

| Action | Single patient (Inpatient Dashboard) | All patients |
|---|---|---|
| Direct Issue | **Direct Issue to BHTs** | **Inpatient → Pharmacy → Direct Issue to BHTs (Native SQL)**; **Pharmacy → Inpatient Medication Management → Direct Issue to BHTs (Native SQL)**; Nursing Dashboard |
| Request medicines | **Request from Pharmacy** | **Inpatient → Pharmacy → Request Medicines from Pharmacy**; Nursing Dashboard (**Pharmacy BHT Request**) |
| Pharmacy issues for requests | **Pharmacy Requests** (list) | **Inpatient → Pharmacy → BHT Issue Requests**; **Pharmacy → Inpatient Medication Management → BHT Issue Requests** |
| Ward receives | **Receive Medicines from Pharmacy** | **Inpatient → Pharmacy → Receive Medicines from Pharmacy**; **Pharmacy → Inpatient Medication Management → Receive Medicines from Pharmacy**; Nursing Dashboard |
| Record doses | **Ward Medications** | Per patient only |
| Deduct from ward stock | **Ward Medications → Deduct Administered from Ward Stock** | **Inpatient → Pharmacy → Deduct Administered from Ward Stock**; **Pharmacy → Inpatient Medication Management → Deduct Administered from Ward Stock**; Nursing Dashboard |

The "Receive Medicines from Pharmacy" and "Deduct Administered from Ward Stock" menu items are being added to the main menu. Until your hospital has this update, use the Nursing Dashboard or the patient's dashboard for those two steps. You see a menu item only if your role has the privilege for it.

## Returns and Cancellations

Returning medicines to the pharmacy and cancelling issues are documented separately. See [Inward Ward Return to Pharmacy](Inward-Ward-Return-to-Pharmacy), [Direct Issue Return to Pharmacy](Direct-Issue-Return-to-Pharmacy) and [Inward Issue Cancellation](Inward-Issue-Cancellation).

## Understanding Messages

- "Please select the staff member (porter)": pharmacy tried to issue a request without choosing a porter. Select one and try again.

## Best Practices

- Pick one way per ward and tell staff which it is.
- In the Request way, deduct administered doses from ward stock at the end of each shift so ward stock stays correct.
- Receive medicines as soon as the porter arrives, so the ward stock matches what is on the shelf.

## Troubleshooting

- **A menu item is missing:** your role lacks that privilege. Ask your administrator, or use the patient's dashboard or the Nursing Dashboard.
- **Medicines issued to a porter do not appear in the ward:** the ward has not yet done **Receive Medicines from Pharmacy**.
- **Ward stock is higher than the shelf:** administered doses have not been deducted. Use **Deduct Administered from Ward Stock**.

## Configuration (Admin)

None. Neither way, and no step in either, can be turned off. Printing and rate display on individual pages have their own options.

## FAQ

**Can a ward use both ways?** Yes. Both are always available.

**Do I need a porter for Direct Issue?** No.

**Is the patient billed in the Request way when the ward receives?** No. The patient is billed when the pharmacy issues.
