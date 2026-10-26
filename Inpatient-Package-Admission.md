# Inpatient — Package Admission

Starts a new inpatient admission with an [Inpatient Package](Admin-Inpatient-Packages) already attached, so
the package's admission type and pricing carry straight into the normal admission form.

**Page:** Main Menu → Inpatient Management icon → Admit → **Package Admission**
**XHTML:** `/inward/package_admit.xhtml`
**Controller:** `InpatientPackageAdmissionController`
**Privilege:** `InwardPackageAdmission`

> This screen only selects the **package**. The patient is chosen afterward on the normal
> [Admit a Patient](Inpatient-Admit-a-Patient) page, exactly as for any other admission — Package Admission
> is a shortcut into that page with the package (and its admission type) pre-filled, not a separate
> patient-intake form.

---

## Getting to the page

Main Menu → the **Inpatient Management** icon → **Admit** → **Package Admission**.

![Package Admission page showing only the Select Inpatient Package field and a Select button](images/24193-package-admit-no-patient-field.png)

*Package Admission — search and pick a package, then Select.*

---

## Selecting a package

1. **Select Inpatient Package** — search by name and pick one from the results.
2. Click **Select**.

This redirects straight into [Admit a Patient](Inpatient-Admit-a-Patient) with **Admission Type** pre-filled
from the package's admission type and the package itself attached to the new admission. Everything else —
patient search/registration, room assignment, consultant, medical officer, payment method — is filled in on
that normal admission page, the same as any other admission.

![After Select, redirected to Admit a Patient with Admission Type pre-filled from the package](images/24193-package-admit-redirected-to-admission.png)

*After Select: Admit a Patient, with Admission Type already set from the chosen package.*

There is also an entry point from a patient's own profile page (**Patient Profile → Package Admission**)
that pre-selects that patient before landing here — in that case the package search above is the only thing
left to do, since the patient is already known.

---

## How a Package Admission Is Billed and Reported

On the Interim Bill and Final Bill, each charge type the package covers is charged at the package's amount, and usage above the package's total price is added as **Package Excess Charges**. The [Inpatient Invoice Journal](Finance-Inpatient-Invoice-Journal), the [Professional & Other Fee Summary](Finance-Professional-Other-Fee-Summary-Report) and the Credit Company Debtor reports show the same package-priced figures.

## Related Articles

- [Admin — Inpatient Packages](Admin-Inpatient-Packages) — configuring packages and their pricing
- [Inpatient — Admit a Patient](Inpatient-Admit-a-Patient) — the normal admission page this redirects into
- [Inpatient — Change Package](Inpatient-Change-Package) — changing the package on an already-admitted encounter
