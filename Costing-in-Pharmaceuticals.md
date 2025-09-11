# Goods Receive Note (GRN) with Costing

## Availability
Currently available for direct purchase and GRN, with the option "Manage Costing" marked as true.

## Important Data Entry Rules

### Quantity Units Consistency
**Critical Rule**: Free quantities must use the same unit of measurement as ordered/received quantities.
- If quantity is in **packs**, free quantity must also be in **packs**
- If quantity is in **units**, free quantity must also be in **units**
- **Example**: If you receive 10 packs + 1 free pack, both should be recorded as packs, not mixed units

### Discount Rate vs. Discount Value
**Discount Rate** is entered as a **rate/amount per unit**, not as a percentage or total value.
- **Correct**: Discount Rate = 100 (means 100 currency units discount per unit)
- **Incorrect**: Discount Rate = 10% or total discount amount
- **Example**: If purchase rate is 1,500 and discount rate is 100, the net rate per unit becomes 1,400

## Costing Scenarios

### Without Costing
- **Base for costing**: Purchase Rate only
- **Stock Value** (at Retail Rate or Purchase Rate) ≈ Gross Profit
- **Limitation**: Does not account for free items, discounts, or additional expenses

### With Real Costing
**Factors Considered:**

#### 1. Bonus / Free Items
- **Effect**: Bonus quantity → Cost per unit is reduced → Retail sale value increases → Profit increases
- **Example**: 
  - Ordered: 10 units at 1,500 each = 15,000 cost
  - Received: 10 units + 1 free = 11 total units
  - Cost per unit: 15,000 ÷ 11 = 1,363.64 per unit
  - **Result**: Lower cost per unit increases profit margin

#### 2. Line Discount
- **Effect**: Discount reduces the total cost → No change in retail sale value → Profit increases
- **Example**:
  - Purchase Rate: 1,500 per unit
  - Discount Rate: 100 per unit
  - Net Cost: (1,500 - 100) × 10 units = 14,000
  - **Result**: 1,000 total discount reduces cost base

#### 3. Bill-Level Adjustments

##### Bill Discount
- **Distribution**: Applied proportionally to all line items based on their line net totals
- **Example**:
  ```
  Line 1: 14,000 (63.35% of total)
  Line 2: 8,100 (36.65% of total)
  Total: 22,100
  
  Bill Discount: 2,000
  Line 1 gets: 2,000 × 63.35% = 1,266.97 discount
  Line 2 gets: 2,000 × 36.65% = 733.03 discount
  ```

##### Bill Expenses
- **Types**: 
  - **Considered for Costing**: Increases item cost (e.g., Transport: 500)
  - **Not Considered for Costing**: Does not affect item cost (e.g., Installation: 1,500)
- **Distribution**: Only expenses marked "Considered for Costing" are distributed proportionally
- **Example**:
  ```
  Transport Expense (Considered): 500
  Line 1 gets: 500 × 63.35% = 316.74 additional cost
  Line 2 gets: 500 × 36.65% = 183.26 additional cost
  
  Installation Expense (Not Considered): 1,500
  No effect on item costing
  ```

## Data Entry Process

### Line-Level Inputs (Direct User Entry)
When adding a line, the following are recorded:

1. **Item**: Product selection
2. **Ordered Qty**: Quantity ordered
3. **Ordered Free Qty**: Free quantity ordered
4. **Receiving Qty**: Actual quantity received
5. **Received Free Qty**: Actual free quantity received
6. **Purchase Rate**: Cost per unit (before discounts)
7. **Discount Rate**: Discount amount per unit
8. **Retail Rate**: Selling price per unit
9. **Date of Expiry**: Product expiration date
10. **Batch No**: Manufacturing batch number

**Important**: Line values entered by the user are not changed during bill-level calculations.

### Calculated Variables (Line Level)
These calculations have no relation to bill-level adjustments:

- **Line Net Total**: (Receiving Qty × Purchase Rate) - (Receiving Qty × Discount Rate)
- **Total Units**: Receiving Qty + Received Free Qty
- **Potential Income**: Total Units × Retail Rate
- **Base Profit**: Potential Income - Line Net Total

### Bill-Level Calculations
Bill-level adjustments are distributed proportionally:

#### Final Cost Calculation Process:
1. **Calculate original line net totals**
2. **Apply bill discount proportionally**
3. **Add bill expenses (if marked for costing) proportionally**
4. **Calculate final profit percentages**

#### Real Example from GRN:
```
Crestor 10Mg Tablet:
- Original Line Net: 14,000
- After Bill Discount: 12,733.03
- After Transport Expense: 13,049.77
- Total Units: 11 (10 + 1 free)
- Potential Income: 11 × 1,800 = 19,800
- Final Profit: 19,800 - 13,049.77 = 6,750.23
- Profit %: (6,750.23 ÷ 13,049.77) × 100 = 51.7%

Azee 500Mg Tablet:
- Original Line Net: 8,100
- After Bill Discount: 7,366.97
- After Transport Expense: 7,550.23
- Total Units: 33 (30 + 3 free)
- Potential Income: 33 × 500 = 16,500
- Final Profit: 16,500 - 7,550.23 = 8,949.77
- Profit %: (8,949.77 ÷ 7,550.23) × 100 = 118.5%
```

## Financial Summary Components

The GRN financial summary includes:

- **Gross Total**: Sum of all line net totals (22,100.00)
- **Bill Tax**: Additional taxes if applicable (0.00)
- **Bill Discount**: Overall discount applied (-2,000.00)
- **Bill Expenses (Considered for Costing)**: Expenses affecting cost (500.00)
- **Net Total**: Final cost after all adjustments (20,600.00)
- **Bill Expenses (Not Considered for Costing)**: Non-costing expenses (1,500.00)
- **Sale Value**: Total potential retail value (36,300.00)

## Benefits of Real Costing

1. **Accurate Profit Calculation**: Accounts for all cost factors
2. **Better Inventory Valuation**: Reflects true cost per unit
3. **Informed Pricing Decisions**: Based on actual costs including overheads
4. **Financial Reporting**: More accurate cost of goods sold calculations
5. **Performance Analysis**: True profitability assessment per product line

## Rererances
[International-Financial-Reporting-Standards-(IFRS)](https://github.com/hmislk/hmis/wiki/International-Financial-Reporting-Standards-(IFRS))
[Mark up on cost](https://github.com/hmislk/hmis/wiki/Mark%E2%80%90up-on-Cost)

![GRN Costing Explained](https://github.com/user-attachments/assets/9db5ea28-1d54-435d-9bff-b011900eee42)

[🔍 Click here to view full-size image in new tab](https://github.com/user-attachments/assets/9db5ea28-1d54-435d-9bff-b011900eee42)

---
[[Back](https://github.com/hmislk/hmis/wiki/Pharmaceutical-Logistics)](https://github.com/hmislk/hmis/wiki/Pharmaceutical-Logistics)