# Part 3 – Regression Insights: Retail Chain Sales Analysis

## Business Context

You are working as a business analyst for a retail chain. The leadership team wants to understand what factors are driving monthly sales performance across stores. They are considering business actions such as:

- Increasing marketing spend
- Improving inventory availability
- Changing discounting strategy
- Reallocating staff
- Prioritising certain store types or regions

This analysis uses regression modelling to identify which factors are most strongly associated with monthly sales, and to deliver a data-driven business recommendation.

---

## Dataset Overview

**File:** `data/business_regression_data.xlsx`  
**Sheet:** `store_performance`  
**Rows:** 320 observations  
**Columns:** 14 variables  
**Coverage:** 80 stores × 4 months (January 2025 – April 2025)

---

## Task 1: Dataset Understanding

### 1. Dependent Variable

| Variable | Description |
|---|---|
| `monthly_sales` | Total monthly sales revenue per store (in currency units). This is the outcome we are trying to explain and predict. |

---

### 2. Potential Independent Variables

These are the variables we will evaluate as predictors of `monthly_sales`:

| Variable | Type | Description |
|---|---|---|
| `marketing_spend` | Numerical (continuous) | Monthly marketing expenditure per store |
| `footfall` | Numerical (discrete) | Number of customer visits per month |
| `avg_discount_pct` | Numerical (continuous) | Average discount percentage applied on sales |
| `staff_count` | Numerical (discrete) | Number of staff employed in the store that month |
| `inventory_availability_pct` | Numerical (continuous) | Percentage of inventory that was available / in-stock |
| `competitor_distance_km` | Numerical (continuous) | Distance to the nearest competitor store (km) |
| `holiday_flag` | Binary (0/1) | Whether the month included a public holiday (1 = Yes, 0 = No) |
| `customer_rating` | Numerical (continuous) | Average customer satisfaction rating (scale: 1–5) |
| `region` | Categorical | Geographic region of the store (East, West, North, South) |
| `store_type` | Categorical | Type of store location (High Street, Residential, Mall, Airport) |

---

### 3. Numerical Variables

| Variable | Min | Max | Mean | Notes |
|---|---|---|---|---|
| `marketing_spend` | 9,534.65 | 172,415.52 | 56,279.47 | Wide range; possible outliers at high end |
| `footfall` | 971 | 12,775 | — | Strong driver of sales |
| `avg_discount_pct` | 0.000 | 0.292 | — | Expressed as decimal (e.g. 0.042 = 4.2%) |
| `staff_count` | 5 | 30 | — | Integer count |
| `inventory_availability_pct` | 71.0% | 99.0% | — | Percentage in-stock |
| `competitor_distance_km` | 0.2 | 22.02 | — | 6 missing values |
| `customer_rating` | 2.8 | 5.0 | — | 8 missing values |
| `monthly_sales` | 400,831.65 | 946,833.54 | 680,628.72 | **Target variable** |
| `monthly_profit` | 53,544.36 | 200,575.34 | 111,568.20 | NOT a predictor — see section 6 |

---

### 4. Categorical Variables

| Variable | Values | Count per Category |
|---|---|---|
| `region` | East, West, North, South | East: 104, West: 92, North: 64, South: 60 |
| `store_type` | High Street, Residential, Mall, Airport | High Street: 116, Residential: 100, Mall: 76, Airport: 28 |
| `holiday_flag` | 0 (No holiday), 1 (Holiday month) | No: 265, Yes: 55 |

> **Note:** `region` and `store_type` must be **one-hot encoded** (dummy variables) before use in regression models. `holiday_flag` is already binary (0/1) and does not require encoding.

---

### 5. Variables That May Need Cleaning or Transformation

| Variable | Issue | Recommended Action |
|---|---|---|
| `competitor_distance_km` | **6 missing values** | Impute with the column median (preferred over mean given potential skew) |
| `customer_rating` | **8 missing values** | Impute with the column median |
| `avg_discount_pct` | Stored as decimal (0.042 = 4.2%) | Convert to percentage (multiply by 100) for readability; or standardise for regression |
| `region` | Text categorical | Apply one-hot encoding; drop one category to avoid multicollinearity (dummy variable trap) |
| `store_type` | Text categorical | Apply one-hot encoding; drop one category as reference |
| `month` | Raw datetime (e.g. 2025-01-01) | Convert to month number (1–4) or create month dummy variables to capture seasonality |
| `marketing_spend` | Possible high-end outlier (max = 172,415 vs mean = 56,279) | Check with boxplot; consider log transformation if distribution is right-skewed |

---

### 6. Variables That Are NOT Useful for Regression

| Variable | Reason |
|---|---|
| `store_id` | Unique alphanumeric identifier (e.g. STR-1001). Carries no predictive signal — should be excluded from all models. |
| `monthly_profit` | This is a **downstream financial outcome** derived from sales. Including it as a predictor would cause **data leakage** — the model would be predicting sales using information that is only known after the sale occurs. It must be excluded from regression inputs. |
| `month` (raw datetime) | As a raw date field it has no linear numerical meaning. It should either be extracted as a month integer for trend analysis or converted to dummy variables for seasonality — it should NOT be used in its raw datetime form. |

---

## Repository Structure

```
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx       # Source dataset (320 rows × 14 columns)
├── analysis/
│   ├── regression_workbook.xlsx            # Excel regression models (Tasks 2–4)
│   ├── model_comparison.md                 # Comparison of simple vs multiple regression
│   └── residual_analysis.md                # Residual diagnostics and model validity checks
├── outputs/
│   ├── regression_summary.xlsx             # Summary statistics and model outputs
│   ├── final_recommendation.md             # Business recommendation based on findings
│   └── model_equations.md                  # Regression equations for each model
├── screenshots/
│   ├── simple_regression_output.png        # Screenshot of simple regression in Excel
│   ├── multiple_regression_output.png      # Screenshot of multiple regression in Excel
│   ├── residuals_preview.png               # Screenshot of residual plots
│   └── model_comparison_preview.png        # Screenshot of model comparison table
└── README.md                               # This file — dataset overview and Task 1
```

---

## Key Observations

- **Footfall** and **staff count** are expected to be strongly correlated with monthly sales, as they directly reflect store activity and capacity.
- **Marketing spend** shows high variability and may have a positive but non-linear relationship with sales.
- **Store type** and **region** are likely important structural factors — Airport stores appear to generate higher sales on average.
- **Discount percentage** may have a complex effect: while it can drive footfall, excessive discounting could suppress revenue per unit.
- **Inventory availability** is expected to positively impact sales — out-of-stock situations reduce conversion.
- **Customer rating** captures satisfaction quality and may act as a lagged influence on repeat footfall.
- Missing data in `competitor_distance_km` (6 values) and `customer_rating` (8 values) is minor (< 3%) and will be handled via median imputation.

