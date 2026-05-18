# Admin — Inpatient Privileges and Access

The Inpatient module uses HMIS's standard privilege system. Privileges are assigned to users (and to roles) via the **User Privileges** admin page — see [Add Privileges To Users By Role](Add-Privileges-To-Users-By-Role) and the [User Privileges Guide](https://github.com/hmislk/hmis/wiki/Administration/User-Privileges-Guide).

This article lists the inpatient-specific privileges, what each one gates, and the typical roles that need them.

## Privilege tree (inpatient branch)

| Privilege enum | Label | Gates |
|---|---|---|
| `Inward` | Inward (root) | Visibility of the Inpatient menu at all |
| `InwardAdmissions` | Inward Admissions | Submenu: Admissions (Admit, Edit, Change Patient) |
| `InwardAdmissionsAdmission` | Inward Admissions Admission | The Admit a Patient page itself |
| `InwardAdmissionsEditAdmission` | Inward Admissions Edit Admission | Edit Admission Details, Change Patient for Admission, Cancel Admission |
| `InwardAdmissionsInwardAppoinment` | Inward Admissions Inward Appointment | Linking an appointment at admit time |
| `InwardAppointmentMenu` | IP Appointment Menu | Submenu: Appointment |
| `AddInwardAppointment` | Add IP Appointment | Add Appointment page |
| `InwardAppointmentAdmission` | IP Appointment to Admit | Convert an appointment into an admission |
| `InwardAppointmentUpdate` | IP Appointment Update | Edit an appointment |
| `InwardAppointmentCancel` | IP Appointment Cancel | Cancel an appointment |
| `InwardRoom` | Inward Room | Submenu: Room |
| `InwardRoomRoomOccupency` | Inward Room Occupancy | Room Occupancy + Vacancy + Reservations |
| `InwardRoomRoomChange` | Inward Room Change | Room Change |
| `InwardRoomGurdianRoomChange` | Inward Guardian Room Change | Guardian Room Change |
| `InwardRoomDischarge` | Inward Room Discharge | Discharge / Cancel Discharge from Room |
| `InwardRoomTransferInitiate` | Inward Room Transfer Initiate | Initiate a patient transfer to another ward |
| `InwardRoomPatientAccept` | Inward Room Patient Accept | Accept a transferred patient into the receiving ward |
| `InwardServicesAndItems` | Inward Services and Items | Submenu: Services & Items |
| `InwardServicesAndItemsAddServices` | Inward Add Services | Add Services & Investigations |
| `InwardServicesAndItemsAddOutSideCharges` | Inward Add Outside Charges | Add Outside Charges |
| `InwardServicesAndItemsAddProfessionalFee` | Inward Add Professional Fee | Add Professional Fee + Estimated Professional Fee |
| `InwardServicesAndItemsAddTimedServices` | Inward Add Timed Services | Add Timed Services |
| `InwardBilling` | Inward Billing | Submenu: Billing |
| `InwardBillingInterimBill` | Inward Interim Bill | Interim Bill page |
| `InwardBillingInterimBillSearch` | Inward Interim Bill Search | Interim Bill Search |
| `InwardSearch` | Inward Search | Submenu: Search |
| `InwardSearchServiceBill` | Inward Search Service Bill | Service bill search |
| `InwardSearchProfessionalBill` | Inward Search Professional Bill | Professional bill search |
| `InwardSearchFinalBill` | Inward Search Final Bill | Final bill search |
| `InwardSearchServiceBillUnrestrictedAccess` | Inward Bill Search Without Restriction | Unfiltered bill search (cross-department) |
| `InwardSettleFinalBillUnrestricted` | Inward Settle Final Bill Without Restricted | Settle final bills without standard checks |
| `InwardReport` | Inward Report | Inpatient reports |
| `InwardFinalBillReportEdit` | Inward Final Bill Report Edit | Edit final bills from the report side |
| `InwardAdministration` | Inward Administration | All `Admin → Manage Inpatient Services` pages |
| `InwardAdditionalPrivilages` | Inward Additional Privileges | Container for the powerful overrides below |
| `InwardBillSearch` | Inward Bill Search | General bill search |
| `InwardBillItemSearch` | Inward Bill Item Search | Bill-item level search |
| `InwardBillReprint` | Inward Bill Reprint | Reprint any inward bill |
| `InwardCancel` | Inward Cancel | Generic bill cancellation |
| `InwardReturn` | Inward Return | Process a return |
| `InwardReactivate` | Inward Reactivate | Reactivate a cancelled bill |
| `InwardCheck` / `InwardUnCheck` | Inward Check / Uncheck | Checked-bill flag toggling |
| `InwardAdmissionCancel` | Inward Admission Cancel | Cancel an entire admission |
| `InwardFinalBillCancel` | Inward Final Bill Cancel | Cancel a finalised final bill |
| `InwardBillSettleWithoutCheck` | Inward Bill Settle Without Check | Bypass pre-settle validation |
| `InwardOutSideMarkAsUnPaid` | Inward Outside Mark As Unpaid | Toggle outside-charge paid status |
| `ShowInwardFee` | Show Inward Fee | Display fee breakdown on screens that hide it by default |
| `InwardPharmacyMenu` | Inward Pharmacy Menu | Inward → Pharmacy submenu |
| `InwardPharmacyIssueRequest` | Inward Pharmacy Issue Request | Raise a nurse-side BHT request |
| `InwardPharmacyIssueRequestCancel` | Inward Pharmacy Issue Request Cancel | Cancel a request |
| `InwardPharmacyIssueRequestSearch` | Inward Pharmacy Issue Request Search | View pharmacy request search |
| `PharmacyInwardBilling` | Pharmacy Inward Billing | Direct issue to BHT |
| `PharmacyInwardBillingCancel` | Pharmacy Inward Billing Cancel | Cancel a direct issue |
| `PharmacyInwardBillingReturn` | Pharmacy Inward Billing Return | Direct issue return |
| `LabInwardBilling` | Lab Inward Bill | Lab billing for inpatients |
| `LabInwardSearchServiceBill` | Lab Inward Bill Search | Lab inward bill search |
| `StoreIssueInwardBilling` | Inward Billing (Store) | Store issue against BHT |

Clinical / EHR privileges:

| Privilege | Gates |
|---|---|
| `InpatientClinicalAssessment` | Clinical Assessment & Notes, Ward Medications, Discharge Medications |
| `InpatientClinicalDischarge` | Clinical Discharge (PR #19658); also gates Discharge Conditions admin |
| `NursingWorkBench` | Nursing Workbench page |

## Typical role bundles

| Role | Privileges |
|---|---|
| Admission Clerk | `Inward`, `InwardAdmissions`, `InwardAdmissionsAdmission`, `InwardAdmissionsEditAdmission`, `InwardSearch` |
| Ward Clerk / Nurse | All of admission clerk + `InwardRoom`, `InwardRoomRoomChange`, `InwardRoomDischarge`, `NursingWorkBench`, `InpatientClinicalAssessment`, `InwardPharmacyIssueRequest` |
| Consultant | `Inward`, `InwardSearch`, `InpatientClinicalAssessment`, `InpatientClinicalDischarge` |
| Billing Clerk | `Inward`, `InwardBilling`, `InwardBillingInterimBill`, `InwardServicesAndItems*`, `InwardSearch*`, deposit/payment-related |
| Cashier (Credit) | `Inward`, `InwardSearch`, plus credit-company privileges (`CreditCompanyBill*`) |
| Pharmacy on BHT | `InwardPharmacyMenu`, `PharmacyInwardBilling`, `PharmacyInwardBillingCancel`, `PharmacyInwardBillingReturn`, `InwardPharmacyIssueRequestSearch` |
| Inpatient Administrator | `InwardAdministration` + all admission/billing privileges for daily life |
| Transfer-receiving nurse | `InwardRoomPatientAccept` (in addition to ward-nurse base) |

## Privilege wiring rules

When adding a new inpatient privilege, follow the [Privilege System Guide](https://github.com/hmislk/hmis/blob/development/developer_docs/security/privilege-system.md):

1. Add the enum to `Privileges.java` with a friendly label.
2. Add the `getCategory()` case.
3. Add the privilege as a node in `UserPrivilageController` so it appears in the admin UI tree.

Skipping step 3 hides the privilege from administrators — exactly the bug that bit `InpatientClinicalDischarge` in PR #19658 / issue #19677.

## See also

- [User Privileges Guide](https://github.com/hmislk/hmis/wiki/Administration/User-Privileges-Guide)
- [Add Privileges To Users By Role](Add-Privileges-To-Users-By-Role)
- [Privilege System Guide (developer)](https://github.com/hmislk/hmis/blob/development/developer_docs/security/privilege-system.md)
