# Inward Price Adjustment Matrix

## Overview

Use the Inward Price Adjustment Matrix to apply price margins for inpatient services, investigations, and pharmacy items. You can apply a rule to all companies or limit it to one credit company when the hospital uses separate insurance-company pricing.

![Credit company selection on the service price adjustment matrix](images/inward_price_adjustment_credit_company_selected.png)

## When to Use

Use this page when you need to:

- Add a price adjustment for inpatient services, investigations, or pharmacy items.
- Apply a price margin only for a selected credit company.
- Keep a general rule that applies to all companies when no credit company is selected.
- Review or update existing inpatient price adjustment rules.

## How to Use

1. Go to **Administration** > **Manage Inpatient Services** > **Price Matrix**.
2. Open the required page, such as **Inward Price Adjustment - Service**.
3. Select the **Department**.
4. Select the **Category/Subcategory**.
5. Select the **BHT Type**.
6. Enter the **From**, **To**, and **Margin** values.
7. Select a **Credit Company** when the rule should apply only to that company.
8. Leave **Credit Company** blank when the rule should apply to all companies.
9. Click **Add** to save the new adjustment.
10. Use **Fill** to load existing price matrix records.
11. Change the **Credit Company** in the table when an existing record needs a different company.
12. Click the pencil button to update the selected row.

After using **Fill**, the matrix shows existing rules with editable fields and action buttons.

![Loaded price matrix rows with editable credit company fields](images/inward_price_adjustment_loaded_editable_rows.png)

The pencil button saves changes made to the row.

![Price matrix row after submitting the edit action](images/inward_price_adjustment_edit_submitted_row.png)

## Understanding Messages

- **No records found.** No matching matrix rows are loaded for the current filters.
- A selected company name in **Credit Company** means the rule applies only to that company.
- **All Companies** means no specific credit company is assigned to the rule.

## Best Practices

- Select the credit company only after confirming the correct BHT type and category.
- Use company-specific rules only when pricing is different for that company.
- Keep one all-company rule for standard pricing where possible.
- Use the table filters to find existing rules before adding a new one.

## Troubleshooting

- If the credit company list is empty, type part of the company name and wait for matching results.
- If the expected company is not listed, confirm that the institution is configured as a credit company.
- If a changed company is not saved, click the row update button after selecting the new company.
- If no rows appear after clicking **Fill**, clear table filters and try again.

## Configuration (Admin)

Credit companies must be available in the institution setup before users can select them in the matrix. User access to the page depends on the administration and inward-service privileges assigned to the logged-in user.

## FAQ

**Can I create a rule for every credit company?**  
Yes. Add separate rows when each company needs a different margin.

**What happens if I leave Credit Company blank?**  
The rule applies to all companies.

**Can I change the credit company after saving a rule?**  
Yes. Load the matrix, select the company in the row, and click the update button.

**Does this apply only to services?**  
No. The same credit-company selection is available for the related inward price adjustment matrices.
