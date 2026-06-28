# Model Comparison: Simple vs Multiple Regression
## Part 3 – Regression Insights: Retail Chain Sales Analysis

---

## 1. Models Compared

Three regression models were estimated in this analysis. Two are simple (single-predictor) models used to establish a baseline; one is the full multiple regression model used for business decision-making.

| Model | Label Used Below |
|-------|-----------------|
| Simple Regression — Footfall | **Model 1** |
| Simple Regression — Marketing Spend | **Model 2** |
| Multiple Linear Regression (15 predictors) | **Model 3** |

---

## 2. Variables Used

### Model 1 — Simple Linear Regression (Footfall)

**Dependent variable:** `monthly_sales`  
**Independent variable:** `footfall`

Footfall was selected as the single predictor because it has the highest correlation with monthly sales among all numerical variables (r = 0.858). It provides the strongest baseline for comparison.

---

### Model 2 — Simple Linear Regression (Marketing Spend)

**Dependent variable:** `monthly_sales`  
**Independent variable:** `marketing_spend`

Marketing spend is the second most practically relevant predictor (r = 0.409, p < 0.001). This model was included to illustrate how a moderately correlated predictor compares to a strong one and to demonstrate the limitations of relying on any single operational driver.

---

### Model 3 — Multiple Linear Regression (All Predictors)

**Dependent variable:** `monthly_sales`  
**Independent variables (15 total):**

| Variable | Type |
|----------|------|
| `marketing_spend` | Continuous |
| `footfall` | Continuous |
| `avg_discount_pct_pct` | Continuous (converted from decimal) |
| `staff_count` | Discrete |
| `inventory_availability_pct` | Continuous |
| `competitor_distance_km` | Continuous (6 values imputed) |
| `holiday_flag` | Binary (0/1) |
| `customer_rating` | Continuous (8 values imputed) |
| `month_num` | Integer (1–4) |
| `region_North` | Dummy (ref: East) |
| `region_South` | Dummy (ref: East) |
| `region_West` | Dummy (ref: East) |
| `store_Airport` | Dummy (ref: Residential) |
| `store_High Street` | Dummy (ref: Residential) |
| `store_Mall` | Dummy (ref: Residential) |

---

## 3. R-Squared: Comparing Explanatory Power

| Metric | Model 1 (Footfall) | Model 2 (Mktg Spend) | Model 3 (Multiple) |
|--------|-------------------|---------------------|-------------------|
| R² | 0.7363 (73.6%) | 0.1672 (16.7%) | **0.8580 (85.8%)** |
| Adjusted R² | 0.7355 | 0.1646 | **0.8510** |
| RMSE | £53,374 | £94,846 | **£40,059** |
| F-Statistic | 887.85 | 63.86 | 122.45 |
| F p-value | < 0.001 | < 0.001 | < 0.001 |
| AIC (est.) | 6,968.44 | ~7,400 | **6,798.37** |

**Key takeaways:**

- Model 1 (footfall only) already explains a strong 73.6% of sales variation. Footfall is the single most powerful driver of monthly sales performance.
- Model 2 (marketing spend only) explains just 16.7% — not strong enough to use in isolation. Its RMSE of £94,846 means prediction errors would be extremely large.
- Model 3 raises R² to 85.8%, an improvement of 12.2 percentage points over Model 1. The Adjusted R² of 0.851 confirms this improvement is genuine and not simply a result of adding more variables.
- The RMSE drops from £53,374 (Model 1) to £40,059 (Model 3) — a reduction of £13,315 per store-month, meaning the multiple regression model produces meaningfully more accurate sales forecasts.
- AIC is lowest for Model 3, independently confirming it as the best-fitting model.

---

## 4. Significant Variables

### Model 1

| Variable | Coefficient | p-value | Significance |
|----------|------------|---------|-------------|
| Intercept | £446,411 | < 0.001 | *** |
| Footfall | £35.68 per visitor | < 0.001 | *** |

### Model 2

| Variable | Coefficient | p-value | Significance |
|----------|------------|---------|-------------|
| Intercept | £560,777 | < 0.001 | *** |
| Marketing Spend | £2.13 per £1 spent | < 0.001 | *** |

### Model 3 — Significant Predictors (p < 0.05)

| Variable | Coefficient | p-value | Significance |
|----------|------------|---------|-------------|
| Marketing Spend | +£1.24 per £1 | < 0.001 | *** |
| Footfall | +£27.42 per visitor | < 0.001 | *** |
| Inventory Availability % | +£3,005 per 1% | < 0.001 | *** |
| Competitor Distance (km) | −£3,432 per km | < 0.001 | *** |
| Region: West vs East | +£25,582 | < 0.001 | *** |
| Store: Airport vs Residential | +£44,580 | < 0.001 | *** |
| Store: High Street vs Residential | +£20,278 | 0.0003 | *** |
| Store: Mall vs Residential | +£32,791 | < 0.001 | *** |
| Staff Count | +£3,438 per staff member | 0.0033 | ** |
| Holiday Flag | +£16,995 in holiday months | 0.0069 | ** |
| Customer Rating | +£12,326 per 1-point | 0.0059 | ** |
| Region: South vs East | +£21,162 | 0.0015 | ** |

### Model 3 — Non-Significant Predictors (p ≥ 0.05)

| Variable | Coefficient | p-value | Why Retained |
|----------|------------|---------|-------------|
| Avg Discount % | −£416 per 1% | 0.219 | Directionally negative but statistically unreliable |
| Month Number | +£3,054 per month | 0.144 | No significant linear trend over 4-month window |
| Region: North vs East | +£10,114 | 0.124 | Numerical difference exists but is not confirmable |

---

## 5. Business Usefulness

### Model 1 (Footfall)
**Usefulness: Moderate — good for operational monitoring**

This model is useful for store managers who want to quickly estimate expected sales from footfall data. It is easy to explain to non-technical stakeholders, and the relationship is intuitive: more customers means more sales. However, it does not provide enough insight to make strategic decisions about marketing investment, store format, or regional expansion.

### Model 2 (Marketing Spend)
**Usefulness: Low as a standalone model**

While the positive return on marketing spend (£2.13 per £1 invested) is encouraging, the model's very low R² (16.7%) and high RMSE (£94,846) make it unreliable for forecasting or planning purposes. It should only be used to illustrate the role of marketing in the context of a broader model. Used alone, it would routinely produce forecasts that are off by over £90,000.

### Model 3 (Multiple Regression)
**Usefulness: High — the primary tool for strategic decision-making**

This is the model that should be used for business planning, store benchmarking, and resource allocation. It identifies eight actionable, statistically significant levers that management can influence:

- **Store location strategy** — Airport and Mall formats generate structurally higher sales
- **Inventory management** — every 1% improvement in stock availability adds ~£3,005
- **Marketing investment** — each £1 spent returns £1.24 in sales
- **Footfall driving activities** — each extra visitor adds £27.42
- **Staff resourcing** — each additional staff member contributes ~£3,438
- **Regional prioritisation** — West and South markets outperform East significantly
- **Service quality** — each rating point improvement adds ~£12,326
- **Holiday planning** — holiday months deliver ~£16,995 uplift

---

## 6. Model Limitations

### Model 1 (Footfall)
- Ignores the impact of marketing, staff, inventory, discounting, and store format on sales
- Footfall itself is partially driven by the other variables, so the model conflates multiple effects into a single predictor
- Cannot explain why stores with similar footfall have very different sales levels

### Model 2 (Marketing Spend)
- Extremely weak predictor: explains only 16.7% of sales variance
- Cannot distinguish between the effects of store type, region, or operational quality
- A large marketing budget at a poorly located or understaffed store would still yield low sales, which this model cannot detect

### Model 3 (Multiple Regression)
- The model assumes linear relationships between all predictors and sales — non-linear effects (e.g. diminishing returns from very high marketing spend) are not captured
- 14.2% of sales variation remains unexplained; unmeasured factors may include product mix, competitor pricing changes, staff quality (as distinct from headcount), local events, and online channel cannibalisation
- The model is based on 320 observations across just four months (Jan–Apr 2025); broader seasonality (summer, Christmas) is not yet represented in the data
- Competitor distance is a static measure; it does not account for the quality or pricing strategy of the competitor
- The `avg_discount_pct` and `month_num` variables were not statistically significant and do not add reliable predictive power in the current dataset

---

## 7. Summary Verdict

| Criterion | Model 1 | Model 2 | Model 3 |
|-----------|---------|---------|---------|
| Explanatory Power | Medium | Low | **High** |
| Prediction Accuracy | Medium | Low | **High** |
| Actionable Insights | 1 lever | 1 lever | **8 levers** |
| Recommended for Strategy | No | No | **Yes** |
| Recommended for Quick Ops | Yes | No | Yes |

**The Multiple Regression model (Model 3) is the recommended model for all business decisions.** It is statistically robust, significantly more accurate than the simple models, and provides a comprehensive picture of the drivers of monthly store sales. Model 1 remains a useful backup for situations where only footfall data is available.

---

*Significance codes: *** p < 0.001 | ** p < 0.01 | * p < 0.05*  
*Reference categories: region = East; store_type = Residential*
