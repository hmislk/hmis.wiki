# Inward Professional and Surgery Payments

Doctors and consultants who attend inpatients earn fees that are tracked separately from OPD fees. HMIS settles inpatient (inward) professional fees through two related screens — one for general professional fees, one for surgery-specific fees. The workflow mirrors the OPD All-Due flow, but the source bills come from inward admissions and theatre records instead of OPD service bills.

For the OPD equivalent, see [OPD Doctor Payments — All Due](OPD-Doctor-Payments-All-Due).

## Inward Professional Payment

This is the catch-all settlement for inpatient consultant fees that are not classed as surgery — typically ward rounds, consults, and procedure fees billed on the admission.

### Navigation

**Top menu → Inward → Professional Payment.** (Exact wording depends on your installation; the underlying page is the inward professional payment screen.)

Path: `/inward/inward_bill_professional_payment.xhtml`.

Privilege required: typically `InwardBilling` plus `PaymentBilling`. Ask your administrator if the menu item is missing.

### Step 1 — Find due fees

Top filter row:

| Filter | Effect |
|---|---|
| **From** / **To** | Required date range, long date-time format. Limits to bill fees created in the window. |
| **Speciality** | Optional. Autocomplete from the All Specialities catalog (this screen uses the staff speciality, not the channelling Doctor Speciality). |
| **Professional** | Optional. Autocomplete for the doctor / consultant. Leave blank to include everyone. |

Click **Find Due Payments**. The grid populates with one row per unpaid fee line. Use **Download as Excel** to export the current results to `Staff_Payment_Due_Inward.xlsx`.

### Step 2 — Select fees to settle

The grid has a row checkbox at the left of each row and a header checkbox to select all rows on the current page. As you tick or untick, the totals on the right recalculate live.

The grid usually exposes:

- Bill No (the admission's professional fee bill number)
- Bill Time
- Patient
- Item / fee line
- Charge type (Professional, Anaesthetist, Ward Round, etc.)
- Fee value

### Step 3 — Choose payment method and WHT

The same Payment Details panel as the OPD All-Due screen sits below the grid:

| Field | Notes |
|---|---|
| WHT Calculation | Dropdown (or fixed badge depending on the *Allow User To Select…* setting) for the three calculation modes. See [Withholding Tax on Professional Payments](Withholding-Tax-on-Professional-Payments). |
| Payment Method | Cash, Cheque, Bank Transfer, etc. Credit methods are not offered. |
| Total Payment Completed for this month | Read-only running total for the chosen professional at the current institute. |
| Withholding Cutoff / Percentage | Read-only configuration values. |

The right-hand totals show Total Due, Paying This Time, Withholding Tax, and Paying This Time without WHT, all updating as you tick rows or change the WHT mode.

### Step 4 — Settle

Click **Settle Professional Payment** in the panel header. Confirm the dialog. The system creates a payment bill (type Professional Payment for Staff) tagged for inward, links the selected bill fees to it, and switches to print-preview.

> **BHT on hold?** If any selected fee belongs to an admission with an active [Hold Professional Payments](Inpatient-Hold-Professional-Payments) flag, its row carries an **"On Hold"** tag next to the BHT number, and clicking Settle rejects the whole submission with *"Cannot pay: professional payments are on hold for BHT `<BHT No>`."* — unless you hold the `InwardPayProfessionalFeesWhileOnHold` override privilege. Release the hold on the Admission Profile first, or ask someone with the override privilege to settle it.
>
> **One fee individually on hold?** A fee held via the [Professional Payments Report](Inpatient-Professional-Payments-Report) (rather than the whole-BHT hold above) behaves differently here: it does not appear in the due-fees search at all — no tag, the row is simply absent — so a professional's total may look lower than expected. Check the Professional Payments Report for the admission if a fee you expect to see is missing.

### Step 5 — Print

Use the standard print button in the preview header. The voucher includes the doctor's name, the period covered, the fees paid, the WHT deducted, and the net amount.

### Cancelling a settled payment

A settled professional payment can be reversed in full.

**Top menu -> Payment Management -> Professional Payments - Inward -> List Completed
Professional Payments -> Search -> View Bill -> To Cancel.**

On the cancellation screen, choose the payment method the money comes back as, type a
reason in the comment box (required - the cancellation is refused without one), click
**Cancel** and confirm. The system writes an exact-opposite contra bill, marks the
original as cancelled, and returns the fees to the professional's due list so they can
be settled again.

A cash cancellation **puts money back into your drawer**, so it does not require any
particular drawer balance - you can cancel a payment even when your cash in hand is
lower than the bill value, or negative. Your drawer is credited by the bill amount when
the cancellation completes.

Cancellation is always whole-bill. To reverse only some of the fees on a payment, cancel
the bill and settle the remaining fees again.

## Inward Surgery Payment

This screen is specialised for surgery-related payments — surgeon's fee, anaesthetist's fee, assistant's fee, and any theatre-fee splits configured per procedure.

### Navigation

**Top menu → Inward → Surgery Payment.**

Path: `/inward/inward_bill_surgery_payment.xhtml`.

Privilege required: similar to the professional payment screen.

### Workflow

The workflow is the same four-step pattern: date range and professional → grid of due surgery fees → select → settle. The differences are:

- The source bills are theatre / surgery bills, not ward bills.
- Each surgery typically generates several fee lines (surgeon, anaesthetist, assistant). The grid shows them as separate rows; pay them together or separately as your hospital practice requires.
- The Speciality dropdown filters by staff speciality; pick the speciality that applies to the recipient (e.g., Anaesthesia for the anaesthetist's payment run).
- WHT applies in the same way as the professional payment screen.
- The same [Hold Professional Payments](Inpatient-Hold-Professional-Payments) "On Hold" tag and settlement block apply here for held admissions.

## What this is **not** for

- Channelling payments. Consultants who see private patients on scheduled sessions are paid through the **channelling** module ([Channel — Paying a Doctor](Channel-Pay-Doctor)), not here.
- OPD bills. OPD professional fees are paid through the OPD doctor payment screens ([OPD Doctor Payments — Per Shift](OPD-Doctor-Payments-Per-Shift) and [OPD Doctor Payments — All Due](OPD-Doctor-Payments-All-Due)).
- Salary. Salary payments run through the HR/payroll module, not the professional-payment screens. The two flows produce different bill types and live in different reports.

## Limitations

- The screen does not partition fees by ward, theatre, or admitting consultant. If you want a per-ward summary first, run the inward professional payment **report** (a separate screen) before settling.
- Refunded admissions and cancelled surgeries may need a manual recheck — the grid hides cancelled bills, but partially-refunded admissions still show their professional fees because the surgery happened.
- A surgery payment bill, once finalised, cannot be partially edited. Cancel and rerun for corrections.

## Related articles

- [Inpatient — Hold Professional Payments](Inpatient-Hold-Professional-Payments) — how to block payout for a specific admission and what the "On Hold" tag means here
- [Inpatient — Professional Payments Report](Inpatient-Professional-Payments-Report) — hold or release one specific professional fee instead of the whole BHT
- [OPD Doctor Payments — All Due](OPD-Doctor-Payments-All-Due)
- [OPD Doctor Payments — Per Shift](OPD-Doctor-Payments-Per-Shift)
- [Withholding Tax on Professional Payments](Withholding-Tax-on-Professional-Payments)
- [Channel — Paying a Doctor](Channel-Pay-Doctor)
- [Admin — OPD Doctor Payment Behaviour](Admin-OPD-Doctor-Payment-Behaviour)

[Back to Practitioner Module Overview](Practitioner-Module-Overview)
