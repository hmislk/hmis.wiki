# Admin — Inpatient Admission Types

**Page**: `/inward/inward_admission_type.xhtml`
**Reached from**: [Admin — Manage Inpatient Services](Admin-Inpatient-Module-Configuration-Overview) → **Admission Types** tab → **Admission Types**.
**Controller**: `AdmissionTypeController`
**Privilege**: `InwardAdministration`

An **Admission Type** controls how a patient is admitted, what BHT number sequence is used, what default room (if any) is locked in, and what one-off charges fire automatically on admission (admission fee, registration fee, MO fee, etc.).

Typical admission types: *Ward Admission*, *Day Case*, *ETU*, *Eye Surgery*, *Maternity*, *Baby Admission*, *Home Visit*.

## The list / detail layout

Left side — a searchable list of existing admission types and **Add** / **Delete** buttons.
Right side — the detail form for the selected type.

### Detail form fields

| Field | Purpose |
|---|---|
| **Name** | Display label shown in the admission dropdown. Keep it short and unambiguous (e.g., "Ward — General" rather than "WG"). |
| **BHT Prefix / Sequence** | Optional prefix and the next sequence number. The system generates the next BHT by concatenating the prefix with the sequence. |
| **Default Room / Room Facility Charge** | If set, this admission type always uses one specific room — the Room field on the admission page is locked. Useful for "Eye Surgery" which always uses Theatre Room 2, or "Day Case" which always uses the day-care room. |
| **Department** | Owning department, used for routing and reporting. |
| **Discount / Mark-up Plan** | Default fee plan to apply (cash / foreigner / scheme — depending on what is configured). |
| **Items and Fees** | Opens the [Admission Items and Fees](Admin-Inpatient-Admission-Items-and-Fees) sub-page where one-off admission charges are listed per admission type. |
| **Retired** | Soft-delete flag. Retired types disappear from the Admit dropdown but stay in the database (so historical bills still resolve). |

## Add a new admission type

1. **Add** — creates a blank record on the right.
2. Fill in **Name**.
3. Set the **BHT prefix and starting sequence**. Choose so the resulting BHT number is unambiguous to ward staff (e.g., "DC-" prefix → DC-1, DC-2 for day cases).
4. If this admission type always uses the same room, pick the **Default Room Facility Charge**.
5. Save.
6. Open **Admission Items and Fees** for this type and add the one-off admission charges that should fire on every admission of this type.

## Delete vs retire

- **Delete** is destructive and only allowed if no admission has ever used this type. The system will refuse to delete a type that has admissions against it.
- **Retire** is the safe alternative. Set the retired flag; future admissions can no longer pick the type, but historical bills remain intact.

## Effect on the Admit page

When the user picks an admission type on [Admit a Patient](Inpatient-Admit-a-Patient):

1. The BHT field is regenerated (`AdmissionController.bhtNumberCalculation`) using this type's prefix + next sequence.
2. The Room field is disabled if this type has a default Room Facility Charge.
3. The default fee plan / mark-up is applied to subsequent charges.
4. On admit, every admission item & fee configured for this type is added as a `BillItem` against the new BHT — the patient sees those charges on the first interim bill.

## Common pitfalls

- **Sharing one BHT sequence across types** by accident — make sure each type has its own prefix or a clearly distinct sequence, otherwise two admissions can collide.
- **Forgetting to assign the admission items** — a new type without items + fees produces an admission with zero initial charges, which is fine for a real day case but probably wrong for a ward admission.
- **Editing an existing type's prefix mid-month** — disruptive; the BHT format suddenly changes for new admissions. Plan such changes for a sequence boundary.

## See also

- [Admin — Inpatient Admission Items and Fees](Admin-Inpatient-Admission-Items-and-Fees)
- [Admin — Room Categories, Rooms and Fees](Admin-Inpatient-Room-Categories-Rooms-Fees)
- [Inpatient — Admit a Patient](Inpatient-Admit-a-Patient)
- [Admin — Inpatient Module Configuration Overview](Admin-Inpatient-Module-Configuration-Overview)
