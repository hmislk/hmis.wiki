# Inward Admission – Claimable Field Configuration

## What is the Claimable Field?

The **Claimable** checkbox on the Inward Admission page indicates that the patient's admission costs are expected to be claimed against a credit company or insurer. Hospitals differ in how strictly they enforce this field — some hospitals use it only for credit-based admissions, some require it for all admissions, and others do not use it at all.

The HMIS allows each hospital to configure the behaviour of this field through Application Options.

---

## Configuration Options

Navigate to **Admin → Application Options** and search for "Inward Admission" to find these settings.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `Inward Admission - Show Claimable Field` | Boolean | `true` | When `true`, the claimable checkbox is visible on the admission form. When `false`, the field is completely hidden and no claimable validation is performed. |
| `Inward Admission - Claimable Required For` | Short Text | `Credit` | Controls which payment methods require the claimable checkbox to be ticked before admission is saved. |

---

## Claimable Required For — Allowed Values

| Value | Behaviour |
|-------|-----------|
| `None` | The claimable checkbox is never required, regardless of payment method. |
| `Credit` | *(Default)* Claimable must be ticked when Payment Method is **Credit**. Cash and other methods are not affected. |
| `Cash` | Claimable must be ticked when Payment Method is **Cash**. Credit and other methods are not affected. |
| `All` | Claimable must be ticked for **every** admission, regardless of payment method. |

> **Note:** The value is case-insensitive (`credit`, `Credit`, and `CREDIT` all work the same way).

---

## Quick Access — Claimable Config Button

Administrators can reach these settings directly from the admission form without navigating through the Admin menu:

1. Open the **Inward Admission** page (or the **Convert Appointment to Admission** page).
2. In the page header, look for the **Claimable Config** button (visible to Admin users only).
3. Clicking it navigates directly to the Application Options page, pre-filtered to show only "Inward Admission" settings.

---

## Applies To

This configuration applies to both admission entry points:

- **Direct Admission** — `inward/inward_admission.xhtml`
- **Appointment to Admission Conversion** — `inward/convert_inward_admission.xhtml`

Both pages share the same validation logic (`AdmissionController.errorCheck()`), so changing the configuration affects both pages simultaneously.

---

## See Also

- [Inward Admission](Inward-Admission) — main admission workflow documentation
- [Application Options](Application-Options) — general guide to managing application-level configuration
