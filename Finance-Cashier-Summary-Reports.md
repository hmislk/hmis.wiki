# Finance - Cashier Summary Reports

The cashier summary report family gives individual cashiers, department supervisors, and administrators a structured view of what each cashier collected during a shift or a selected time period. These reports are based on the **payment table**, not the bill table. If a bill was created but no payment was ever recorded against it, that bill will not appear in any cashier summary.

---

## Navigation Path

**Cashier** (main menu) -> **Reports** tab

| Menu Item | Destination |
|---|---|
| My Shift Summary | cashier/my_cashier_summary.xhtml |
| My Shift Details | cashier/my_cashier_detailed.xhtml |
| My Department All Cashier Summary | cashier/my_department_all_cashier_summary.xhtml |
| Cashier Summary | cashier/cashier_summary.xhtml |
| Cashier Summary Breakdown | cashier/shift_end_summary_breakdown.xhtml |

---

## Summary of Reports

| Report | Who uses it |
|---|---|
| My Shift Summary | Individual cashier -- their own current or recent shift |
| My Shift Details | Individual cashier -- bill-level breakdown of their shift |
| My Department All Cashier Summary | Department supervisor -- all cashiers in the department |
| Cashier Summary | Administrator -- any cashier across any date range |
| Cashier Summary Breakdown | Administrator or supervisor -- per-payment-method detail for a specific cashier period |
| Cashier Bill List | Administrator -- all bills processed by a specific cashier |

---

## What Bill Types Are Included

The Cashier Summary and Cashier Summary Breakdown reports include the following transaction categories. Each category corresponds to a **BillType** in the system:

| Category | Bill Types Included |
|---|---|
| OPD Bills | OPD service bills |
| Pharmacy | Retail sales, wholesale |
| Inward Payments | Inward deposits, **inward appointment fees**, deposit refunds, deposit cancellations, appointment cancellations |
| Channelling | Channel cash, paid, agent, pro-payment, agency commission |
| Credit Company Settlements | OPD and inward credit company payments received |
| Patient Deposits | Patient deposit bills |
| Petty Cash | Petty cash issued and returned |

> **Appointment fees** collected via the Inward Appointments page appear under **Inward Payments** — the same section as regular inward deposits. This ensures that all cash received at the front desk, whether for an admission deposit or an advance appointment booking, is captured in a single consolidated row.

---

## All Cashier Summary vs Cashier Summary

The **All Cashier Summary** report (`reports/cashier_reports/all_cashier_summary.xhtml`) uses a dynamic query based on `BillFinanceType` (cash-in / cash-out) rather than a fixed list of bill types. It therefore automatically includes any new bill type that carries a cash movement, including inward appointment bills.

The **Cashier Summary** reports use an explicit bill-type list. If a new bill type is introduced in the system, it must be explicitly added to the list for it to appear in these reports.
