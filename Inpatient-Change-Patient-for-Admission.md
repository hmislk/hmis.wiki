# Inpatient — Change Patient for Admission

This function reassigns a BHT from one patient record to a different patient record. It is used when an admission was entered under the wrong patient — for example, when two patients with similar names were confused at the time of admission.

**Controller:** `AdmissionPatientChangeController`  
**Entry point:** Admission Profile Dashboard → Edit Admission → Change Patient  
**Privilege:** `InwardAdmissionsEditAdmission`

---

## When to Use

Use this function only when the BHT was created under the **wrong patient**. All services, medications, and bills already posted against the BHT will be transferred to the correct patient record. Do not use this if the patient details need minor corrections — use [Inpatient — Edit Admission Details](Inpatient-Edit-Admission-Details) instead.

---

## Process

1. Open the Admission Profile for the incorrectly-admitted BHT.
2. Navigate to the change-patient function via the edit controls.
3. Search for the correct patient record.
4. Confirm the change.

The BHT and all its associated records (bills, clinical data, deposits) are relinked to the new patient. The original patient record retains no link to this BHT after the change.

---

## Audit Trail

The change is recorded in the audit log with the user's identity, timestamp, original patient, and new patient.

---

## Related Articles

- [Inpatient — Edit Admission Details](Inpatient-Edit-Admission-Details) — correct admission fields without changing the patient
- [Inpatient — Cancel Admission](Inpatient-Cancel-Admission) — void an admission that should not exist
- [Inpatient Admission Profile (Dashboard)](Inpatient-Admission-Profile-Dashboard) — central dashboard for the BHT
