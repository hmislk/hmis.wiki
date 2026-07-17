# Inpatient Interim Bills

## Introduction

An **interim bill** is a mid-stay summary of charges generated while the patient is still admitted. It shows all services, medications, procedures, and accommodation charges accumulated so far, without closing the admission. Interim bills are used to give patients and families a cost update, collect partial payments, or meet insurance pre-authorisation requirements.

## Navigation

Main Menu → Inward → **Billing** → Interim Bill
OR
BHT Search → select admission → **Generate Interim Bill**

## Generating an Interim Bill

1. Locate the patient's BHT (Bed Head Ticket) via BHT search or ward census.
2. Navigate to `inward/inward_bill_intrim.xhtml`.
3. The system loads all unbilled charges for the admission.
4. Review the charge breakdown by category (Room, Nursing, Investigation, Pharmacy, Surgery, etc.).
5. Verify the total and click **Generate Bill**.
6. Print from `inward/inward_bill_intrim_print.xhtml`.

## What Is Included

| Charge Category | Examples |
|---|---|
| Room Charges | Daily bed rate, ICU/special room premium |
| Nursing Charges | Nursing procedures, dressings |
| Investigation Charges | Lab tests, radiology, ECG |
| Pharmacy Charges | Medications dispensed from ward pharmacy |
| Surgery Charges | OT charges, anaesthesia |
| Other Services | Physiotherapy, dietary supplements |

All charges already included on a previously printed interim bill may appear again if not yet settled — verify with the billing team before collecting payment.

## Charge Breakdown (Gross, Discount, Service Charge, VAT)

For users with the **Show Service Charges** privilege, each Charges tab (Service Details, Professional Fees, Assisting Fees) and the "Charges" summary table show the full monetary breakdown per line, not just the net value:

| Column | Meaning |
|---|---|
| Gross | The item's rate before any discount or VAT |
| Discount | Discount applied to the line |
| Service Charge | Margin/service charge component |
| Net | Gross − Discount + Service Charge (the amount billed before VAT) |
| VAT | VAT calculated on the net value, for items marked VATable with a VAT percentage set in Manage Items |

The Summary panel mirrors the same breakdown at the whole-bill level — **Gross Total**, **Service Charge (Margin)**, **Bill Level Discount**, and **VAT** — alongside the existing **Total Charges** and **Paid By Patient** figures:

![Interim bill summary and charges breakdown](images/interim-bill-summary-charges-breakdown.png)

The Service Details tab breaks the same figures down per item/investigation:

![Interim bill service details breakdown](images/interim-bill-service-details-breakdown.png)

Users without the Show Service Charges privilege see only the Charge Type / Total columns and the plain Total Charges summary — the breakdown columns are hidden, not shown as zero.

## Partial Payment Against Interim Bill

1. After generating the interim bill, click **Collect Payment**.
2. The system opens the payment screen (same as `inward/inward_bill_payment.xhtml`).
3. Select payment method and enter the amount.
4. Save. The payment is recorded against the BHT balance.

The patient remains admitted; the admission is not closed by interim billing.

## Reprinting an Interim Bill

Navigate to `inward/inward_report_invoice_journal.xhtml` (Invoice Journal) or use the BHT bill search to locate the interim bill and reprint.

## Discharge and Settlement Gate

When the **Discharge** button is used on the interim bill to settle and close the admission, the system enforces nursing discharge as a prerequisite (for admission types with room charges):

- If nursing discharge has not been confirmed, clicking **Discharge** shows: *"Nursing discharge must be completed before the bill can be settled."*
- If nursing discharge is confirmed but the selected discharge time is earlier than the nursing discharge time, the error is: *"Discharge time must be on or after the nursing discharge time."*

This means billing staff cannot close the bill until nursing staff have completed the nursing discharge step. See [Inpatient — Nursing Discharge](Inpatient-Nursing-Discharge) for the full workflow.

---

## Technical Reference

| Item | Detail |
|---|---|
| Page | `inward/inward_bill_intrim.xhtml` |
| Print page | `inward/inward_bill_intrim_print.xhtml` |
| Controller | `BhtSummeryController` |
| BillType | `InwardBill` |
| Charge model | `InwardChargeType` enum (~100+ values) |
