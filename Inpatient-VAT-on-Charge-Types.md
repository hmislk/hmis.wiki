# Inpatient — VAT on Room Charges and Other Charge Types

**Video:** [VAT on room charges, rate set per charge type](https://youtu.be/Eqzgv50jX3g) (about 2 min)

HMIS can add VAT to an inpatient bill automatically. You set a VAT rate on each inpatient charge type (for example 18% on **Room Charges**). The interim bill and the final bill then show one extra **VAT** line.

It is off until you set a rate. With every rate at 0, bills are exactly as before.

**Who:** administrators set the rate (privilege `InwardAdministration`); inpatient billing staff see the result on the bill.

---

## Set the VAT rate

1. Open **Administration → Manage Inpatient Services**.
2. Open the **Charge Type Labels** tab and click **Manage Charge Type Labels**.
3. The **Inward Charge Type Labels** page lists every charge type. To find one, type its name in the **Default Label** filter, for example `Room Charges`.
4. Enter the rate in the **VAT %** box of that row, for example `18`.
5. Click **Save** on that row (or **Save All** at the top).

- **0 or a blank box** means no VAT for that charge type.
- Each charge type has its own rate. Set it on every type you want taxed, for example Room Charges and Nursing Care.
- The rate takes up to 2 decimal places, from 0 to 100.
- The **VAT** charge type itself has no box: VAT is never charged on VAT.

---

## See the VAT on a bill

1. Open **Inpatient → Billing → Interim Bill**.
2. Type the patient's name, BHT number or PHN in **Patient Search**, select the admission and click **Continue**.
3. The **Charges** table ends with a **VAT** line. It is the rate × the charge type's net, added up over all taxed charge types.
4. The **Summary** shows the same **VAT**. **Total Charges** and **Due** include it.

The **final bill** (**Create Final Bill**) gets the same VAT line.

---

## How the VAT is worked out

- VAT is taken on each charge type's **net after discounts** (item, charge type and bill-level discounts). Change the discount on the final bill and the VAT changes with it.
- It is worked out again every time the bill is calculated, so a room change, a longer stay or a new discount updates it.
- Items that already carry their own VAT are not taxed again.
- In a **package** admission, charges covered by the package price get no VAT. Package excess is taxed like any other charge.
- For a **credit company** admission, the VAT is part of the bill, so it is split between the company and the patient like any other charge.
- Bills already finalised do not change when you change a rate.

---

## Related articles

- [Admin — Inpatient Charge Type Labels](Admin-Inpatient-Charge-Type-Labels) — the page where the rate is set
- [Finance — Inpatient Interim Bills](Finance-Inpatient-Interim-Bills)
- [Finance — Inpatient Final Bill](Finance-Inpatient-Final-Bill)

(Issue [#17491](https://github.com/hmislk/hmis/issues/17491).)
