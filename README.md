# Part 3 – Regression Insights: Retail Chain Sales Analysis

## Project Title & Context
**Retail Chain Sales Analysis: Identifying Drivers of Monthly Store Performance**

The leadership team of our retail chain is seeking to understand the underlying factors driving monthly sales performance across our 80 store locations. They are evaluating several strategic business actions, including adjusting marketing spend, improving inventory supply chains, altering the discounting strategy, and prioritizing specific regions and store formats for future expansion. 

This project utilizes regression modeling on store performance data (January–April 2025) to identify which operational and structural levers are most strongly associated with monthly sales. The ultimate goal is to provide a data-driven, actionable recommendation for leadership to optimize revenue.

---

## Key Files
This repository contains the data, workbooks, and analytical summaries produced during the project. 

### Data & Workbooks
* **`data/business_regression_data.xlsx`**: The source file containing the original `store_performance` dataset (320 observations, 14 variables) and the data dictionary.
* **`regression_workbook.xlsx`**: The primary analytical workbook detailing the end-to-end data preparation (imputation, unit conversion) and the calculations for Dummy Variables, Simple Regression, Multiple Regression, and Predictions/Residuals.
* **`regression_summary.xlsx`**: A clean, consolidated export of the regression metrics, detailing the coefficients, p-values, and statistical significance across all tested models.

### Documentation & Reports
* **`model_equations.md`**: Explains the mathematical formulations for the regression models and details the logic behind the dummy variable encoding (e.g., using 'East' and 'Residential' as reference categories).
* **`model_comparison.md`**: Contrasts the predictive power of the simple baseline models against the comprehensive multiple regression model, proving the superiority of the 15-predictor approach.
* **`residual_analysis.md`**: A diagnostic deep-dive into the model's errors (residuals), identifying specific outlier stores that consistently over- or under-perform against expectations.
* **`final_recommendation.md`**: The definitive strategic document answering the leadership team's core business questions, supported by statistical evidence.

### Screenshots
* ![Main Dashboard](screenshots/simple_regression_output.png)
* ![Main Dashboard](screenshots/multiple_regression_output.png)
* ![Main Dashboard](screenshots/residuals_preview.png)
* ![Main Dashboard](screenshots/model_comparison_preview.png)
---

## Methodology
To ensure robust, reliable insights, the analysis followed a structured modeling pipeline:

1.  **Data Preparation:** Handled minor missing data (<3%) in `competitor_distance_km` and `customer_rating` via median imputation. Converted raw decimal discounts into standard percentage formats for readability.
2.  **Dummy Variables (One-Hot Encoding):** Transformed categorical variables (`region` and `store_type`) into binary 0/1 columns. 'East' and 'Residential' were excluded to serve as the statistical baseline/reference groups, avoiding the dummy variable trap.
3.  **Baseline Modeling (Simple Regression):** Developed single-predictor models (using Footfall and Marketing Spend independently) to establish a baseline. While Footfall alone explained 73.6% of sales variance, these models failed to capture the complexity of operations.
4.  **Advanced Modeling (Multiple Linear Regression):** Built a comprehensive model using all 15 predictors (continuous and dummy variables). This model successfully controls for overlapping effects, isolates the true impact of individual variables, and explains 85.8% of the total variance in monthly sales.

---

## Top 3 Business Insights
Derived from the Multiple Linear Regression model (Model 3), the three most crucial findings for the leadership team are:

1.  **Format and Geography are the Largest Structural Drivers:** Store location strategy is paramount. Airport (+£44,580) and Mall (+£32,791) store formats drastically outperform standard Residential setups. Geographically, the West (+£25,582) and South (+£21,162) regions are the most lucrative markets.
2.  **Inventory Availability and Service Quality Directly Convert to Revenue:** The supply chain is a massive operational lever. Every 1% improvement in inventory availability yields a £3,005 sales uplift. Similarly, a 1-point increase in average customer rating is linked to a £12,326 sales increase, proving that service quality and stock resilience capture existing demand effectively.
3.  **Blanket Discounting Strategies are Ineffective:** The average discount percentage demonstrated no statistically significant relationship (p = 0.219) with overall monthly revenue. The current broad-stroke discounting strategy is likely suppressing per-unit margins without driving enough compensatory volume.

---

## How to Use
To navigate this repository effectively, stakeholders should follow this reading path:

1.  **Executive Stakeholders & Leadership:** Start directly with **`final_recommendation.md`**. This document provides straightforward answers, actionable steps, and highlights risks and limitations.
2.  **Strategy & Analytics Managers:** Read **`model_comparison.md`** and **`residual_analysis.md`** to understand *why* the multiple regression model was selected and to review the list of outlier stores that require operational investigation.
3.  **Data Analysts & Scientists:** Review **`model_equations.md`** for the technical methodology, and explore **`regression_workbook.xlsx`** and **`regression_summary.xlsx`** to audit the raw mathematical outputs, coefficients, and dataset transformations.