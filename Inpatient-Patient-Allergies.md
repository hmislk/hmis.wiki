# Inpatient — Record Food, Plaster and Other Allergies

**Video:** [Record food, plaster and other allergies at admission](https://youtu.be/yo1dnHpNbos) (about 3 min). More videos are in the [Video Library](Video-Library).

You can record four kinds of allergy for an inpatient: **Medicine**, **Food**, **Plaster** and **Other**. Record them when you admit the patient, or later from the Inpatient Dashboard.

**Who:** admission staff, nurses and doctors. The **Manage Allergies** button on the Inpatient Dashboard needs the privilege `InwardManageAllergies`.

---

## The Allergy Type list

The **Add Patient Allergies** panel has an allergy type list in front of the entry box:

| Allergy type | What you enter |
|---|---|
| **Medicine** | Pick the medicine (generic name) from **Search Patient Allergies**. Works as before. |
| **Food** | Type the food in **Food allergy (required)**, for example *Prawns*. |
| **Plaster** | Type the plaster in **Plaster allergy (required)**, for example *Elastoplast*. |
| **Other** | Type anything else in **Other allergy (required)**, for example *Latex gloves*. |

**Remark** is optional for every type, for example the reaction (*Rash and swelling*).

Click **Add**. The allergy appears in the list below with its type, for example **Food: Prawns - Rash and swelling**. Click the red bin button to remove one.

If the box is empty when you click **Add**, you see *"Please enter the food allergy."* (or plaster / other). For Medicine you see *"Please select the allergy drug."*

---

## Record allergies when you admit the patient

1. Open **Inpatient → Admissions → Patient Admit**.
2. Select the **Admission Type** and the **Room No**, and enter or find the patient.
3. Under **Add Patient Allergies**, select the allergy type, enter the allergy and an optional **Remark**, and click **Add**. Repeat for each allergy.
4. Fill in **Consultant**, **Medical Officer** and **Payment Method**, and click **Admit**.

The allergies are saved with the patient.

---

## See the allergies

On the **Inpatient Dashboard** (Inpatient → Search → Admissions → **Inpatient Dashboard** on the admission), the **Allergies** box lists every allergy with its type, as amber warning lines. If there are none it shows *"No known allergies"*.

Allergies show with their type wherever a patient's allergies are listed, including the clinical pages and the EMR patient profile.

---

## Add or remove allergies after admission

1. On the **Inpatient Dashboard**, in the **Clinical Data** section, click **Manage Allergies**.
2. The **Manage Patient Allergies** page opens with the same **Add Patient Allergies** panel. Add allergies, or click the red bin button to remove one.
3. Click **Back to Inpatient Dashboard**. The **Allergies** box shows the change.

Adding and removing allergies here is recorded in the audit log.

---

## Good to know

- **Medicine** allergies still give an allergy warning when that medicine is prescribed. Food, plaster and other allergies do not trigger prescribing warnings; they are shown for staff to read.
- Allergies recorded before this change show as **Medicine**.

---

Related: [Allergies (clinical records)](Inpatient-EHR-Allergies), [Admission Profile Dashboard](Inpatient-Admission-Profile-Dashboard).
