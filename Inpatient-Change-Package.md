# Inpatient — Change Package

Lets staff add, change, or remove the [Inpatient Package](Admin-Inpatient-Packages) recorded on an
already-admitted encounter, with every change recorded as an audit event.

**Page:** `Inpatient Dashboard → Package panel → Change Package`
**XHTML:** `/inward/inward_package_change.xhtml`
**Controller:** `PackageChangeController`
**Privileges:** `InpatientDashboardPanelPackage` (Package panel visibility), `InwardPackageChange` (Change Package button)

> This screen updates the **record** of which package the admission is under, and logs an audit event.
> Since a package no longer locks in any billing rows during the stay, there is nothing to reverse or
> reconcile when the package changes — the new package simply takes effect the next time the interim or
> final bill is computed. See
> [Inpatient — Final Bill Generation § Package Admissions](Inpatient-Final-Bill-Generation#package-admissions)
> for how the package actually prices the bill.

---

## Getting to the page

From the **Inpatient Dashboard** (`admission_profile.xhtml`), the **Package** panel shows the admission's
current package, or "No Package":

![Package panel showing No Package, with a Change Package button](images/24133-package-panel-no-package.png)

*The Package panel on the Inpatient Dashboard — current package, or "No Package".*

Click **Change Package** to open the dedicated Change Package page. The button is disabled once the
admission is discharged.

---

## Changing the package

The page shows the admission's context (BHT, patient, consultant, room, admission type) for confirmation,
the current package, and a package search field:

- **Select New Package**, then **Change** — updates the admission to the selected package.
- **Remove Package** — clears the package back to "No Package", regardless of what (if anything) is
  currently selected in the search field.
- An admission that had no package can be given one this way too — this screen handles add, change, and
  remove with the same two buttons.

![Package changed successfully — Current Package now shows the new package](images/24133-package-change-success.png)

*After Change: Current Package updates immediately and a success message confirms the change.*

Every change — add, swap, or remove — is logged as an `AuditEvent` (`eventTrigger = "Package Changed"`)
linked to the admission, with a before/after JSON snapshot of the package name, admission type, room
category, and total price.

---

## Related Articles

- [Admin — Inpatient Packages](Admin-Inpatient-Packages) — configuring packages and their pricing
- [Inpatient — Final Bill Generation § Package Admissions](Inpatient-Final-Bill-Generation#package-admissions) — how a package prices the final bill
- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard) — the parent dashboard page
