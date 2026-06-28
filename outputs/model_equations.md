# Model Equations & Dummy Variable Documentation
## Part 3 – Regression Insights: Retail Chain Sales Analysis

---

## 1. Overview of Dummy Variable Encoding

Categorical variables cannot be used directly in linear regression because regression requires numeric inputs. To include categorical predictors, each category is converted into a binary (0/1) indicator column — a **dummy variable**.

In business terms, dummy variables allow the model to ask: *"Is a store in the West region, or not? Is it an Airport store, or not?"* Each dummy takes the value 1 (yes) or 0 (no), giving the model a numeric signal to work with.

### General Rule

For a categorical variable with **k** categories, we create **k − 1** dummy variables. One category is designated the **reference category** and is represented implicitly when all dummy columns equal 0. This avoids the **dummy variable trap** (perfect multicollinearity), which would make the regression mathematically impossible to solve.

In business terms: the reference category is the *baseline* against which all other categories are compared. Coefficients on the other categories tell us how much better or worse those categories perform compared to that baseline, holding everything else constant.

---

## 2. Dummy Variables Created

### 2a. `region` — Geographic Region

| Category | Dummy Column     | Value when active |
|----------|------------------|-------------------|
| East     | *(reference)*    | All dummies = 0   |
| North    | `region_North`   | 1 if North, else 0 |
| South    | `region_South`   | 1 if South, else 0 |
| West     | `region_West`    | 1 if West, else 0 |

**Reference category: East**

Reason: East has the largest observation count (104 rows), making it the most stable baseline for comparison. All region coefficients in the model represent the estimated difference in monthly sales relative to an East-region store, holding all other variables constant.

**Business meaning:** When the model's region coefficient for West is +£25,582, it is telling us that a West-region store generates, on average, £25,582 more per month than an otherwise identical East-region store. The East stores define what "average" looks like, and every other region is measured against that standard.

---

### 2b. `store_type` — Store Location Type

| Category    | Dummy Column         | Value when active |
|-------------|----------------------|-------------------|
| Residential | *(reference)*        | All dummies = 0   |
| Airport     | `store_Airport`      | 1 if Airport, else 0 |
| High Street | `store_High Street`  | 1 if High Street, else 0 |
| Mall        | `store_Mall`         | 1 if Mall, else 0 |

**Reference category: Residential**

Reason: Residential stores represent the most common baseline type (100 observations) and are the most "typical" store format. This allows the Airport, High Street, and Mall coefficients to represent the premium or structural uplift a store receives simply from its location type, compared to a standard neighbourhood store.

**Business meaning:** The Airport coefficient of +£44,580 tells us that an Airport store earns £44,580 more per month than a Residential store with the same marketing spend, footfall, staffing, and other characteristics. That premium comes purely from the Airport environment — captive travellers, high dwell time, and travel retail spending patterns.

---

### 2c. `holiday_flag` — Public Holiday Indicator

This variable is already binary (0 = no holiday, 1 = holiday month) and **does not require dummy encoding**. It is included in the model as-is.

**Business meaning:** In months that include a public holiday, stores generate approximately £16,995 more in sales on average, after accounting for all other factors. This reflects higher consumer spending and footfall during public holidays.

---

## 3. Regression Model Equations

### Model 1: Simple Linear Regression

**Business context:** This model answers a single question — *how much does footfall drive sales?* It uses only one predictor but is the strongest single driver identified.

**Predictor:** `footfall` (highest single correlation with monthly_sales, r = 0.858)

```
monthly_sales = 446,410.58 + 35.678 × footfall
```

| Term        | Coefficient | Std Error | t-Statistic | p-value  |
|-------------|-------------|-----------|-------------|----------|
| Intercept   | 446,410.58  | 8,407.74  | 53.095      | < 0.001  |
| footfall    | 35.678      | 1.197     | 29.797      | < 0.001  |

- **R² = 0.7363** — footfall alone explains 73.6% of variance in monthly sales.  
- **Adj R² = 0.7355**  
- **RMSE = 53,373.74**

**Business interpretation:** For every additional customer who visits the store in a month, sales increase by approximately £35.68. A store that attracts 1,000 more visitors than another, all else equal, would be expected to generate around £35,680 more in monthly revenue. The model is highly significant (F = 887.85, p < 0.001), confirming this relationship is not due to chance.

---

### Model 1b: Simple Linear Regression (Marketing Spend — Supplementary)

**Business context:** This model was built to assess whether marketing spend alone is a useful standalone predictor of sales.

**Predictor:** `marketing_spend`

```
monthly_sales = 560,777.35 + 2.1296 × marketing_spend
```

- **R² = 0.1672** — marketing spend alone explains only 16.7% of sales variance
- **RMSE = 94,846.03**

**Business interpretation:** For every additional £1 spent on marketing, sales increase by approximately £2.13 — a positive return. However, the model explains only 16.7% of the variation in sales, and the average prediction error (£94,846) is far too large for operational use. Marketing spend is a genuine driver, but sales performance is shaped by many other factors that must also be included to create a useful model.

---

### Model 2: Multiple Linear Regression — Full Model

**Business context:** This model brings together all available business drivers — store location, marketing, footfall, staffing, inventory, customer satisfaction, holiday periods, and geographic region — to build a comprehensive picture of what determines a store's monthly sales. This is the model used for business decisions.

**Predictors:** marketing_spend, footfall, avg_discount_pct_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, month_num, region dummies (ref: East), store_type dummies (ref: Residential)

```
monthly_sales = β₀
             + β₁ × marketing_spend
             + β₂ × footfall
             + β₃ × avg_discount_pct_pct
             + β₄ × staff_count
             + β₅ × inventory_availability_pct
             + β₆ × competitor_distance_km
             + β₇ × holiday_flag
             + β₈ × customer_rating
             + β₉ × month_num
             + β₁₀ × region_North
             + β₁₁ × region_South
             + β₁₂ × region_West
             + β₁₃ × store_Airport
             + β₁₄ × store_High Street
             + β₁₅ × store_Mall
             + ε
```

**Estimated Coefficients:**

| Variable                    | Coefficient   | Std Error  | t-Stat  | p-value  | Significant? |
|-----------------------------|---------------|------------|---------|----------|--------------|
| Intercept                   | 38,490.81     | 45,241.03  | 0.851   | 0.3956   |              |
| marketing_spend             | 1.2355        | 0.1180     | 10.469  | < 0.001  | ***          |
| footfall                    | 27.4234       | 2.3028     | 11.909  | < 0.001  | ***          |
| avg_discount_pct_pct        | −416.45       | 338.14     | −1.232  | 0.2190   |              |
| staff_count                 | 3,437.98      | 1,160.63   | 2.962   | 0.0033   | **           |
| inventory_availability_pct  | 3,004.91      | 427.10     | 7.036   | < 0.001  | ***          |
| competitor_distance_km      | −3,432.03     | 539.28     | −6.364  | < 0.001  | ***          |
| holiday_flag                | 16,994.99     | 6,243.65   | 2.722   | 0.0069   | **           |
| customer_rating             | 12,326.42     | 4,442.31   | 2.775   | 0.0059   | **           |
| month_num                   | 3,053.86      | 2,084.62   | 1.465   | 0.1440   |              |
| region_North (vs East)      | 10,114.18     | 6,555.94   | 1.543   | 0.1239   |              |
| region_South (vs East)      | 21,161.90     | 6,617.85   | 3.198   | 0.0015   | **           |
| region_West (vs East)       | 25,581.79     | 5,891.08   | 4.343   | < 0.001  | ***          |
| store_Airport (vs Resid.)   | 44,579.79     | 8,732.76   | 5.105   | < 0.001  | ***          |
| store_High Street (vs Resid.)| 20,277.87    | 5,554.75   | 3.651   | 0.0003   | ***          |
| store_Mall (vs Resid.)      | 32,791.49     | 6,146.90   | 5.335   | < 0.001  | ***          |

**Significance codes:** `***` p < 0.001 | `**` p < 0.01 | `*` p < 0.05

**Model Fit:**

| Metric       | Value          |
|--------------|----------------|
| R²           | 0.8580         |
| Adjusted R²  | 0.8510         |
| RMSE         | 40,058.70      |
| F-Statistic  | 122.45         |
| F p-value    | 5.03 × 10⁻¹¹⁹ |
| n            | 320            |
| k            | 15             |

---

## 4. Coefficient Explanations — What Each Number Means for the Business

### 4a. Intercept (£38,491 — not statistically significant)

The intercept is the model's predicted monthly sales when every variable equals zero: no marketing, no footfall, no staff, 0% inventory, and so on. This is a mathematical anchor point with no real-world business meaning, since no actual store operates at zero on all these dimensions. Its non-significance (p = 0.396) is expected and does not undermine the model.

### 4b. Marketing Spend (+£1.24 per £1 invested — ***)

Every additional pound spent on monthly marketing is associated with approximately £1.24 in additional monthly sales. This means marketing spend is generating a positive return — but a modest one. It is not a "spend £1, get £10 back" relationship; it is a disciplined marginal return that justifies sustained investment but not unlimited spending. Management should note that returns may diminish at very high spending levels (as seen in some residual outliers).

### 4c. Footfall (+£27.42 per additional visitor — ***)

The single strongest continuous predictor. Each extra customer who walks through the door generates approximately £27.42 in incremental monthly sales. This underscores the importance of all initiatives that drive store traffic — location choice, marketing campaigns, parking access, and proximity to other destination retailers. Footfall is the engine of revenue.

### 4d. Avg Discount % (−£416 per 1% point increase — not significant)

The coefficient is negative, suggesting that higher discounting is weakly associated with lower total revenue — consistent with the idea that discounts boost units sold but reduce the value captured per sale. However, this effect is not statistically significant (p = 0.219), meaning the data does not provide confident evidence either way. Management should not use this model to make discounting decisions without further analysis; the relationship is not reliable enough at current confidence levels.

### 4e. Staff Count (+£3,438 per additional staff member — **)

Each additional member of staff working in the store during a month is associated with approximately £3,438 more in monthly sales. This likely reflects better customer service, reduced queue times, higher product knowledge, and more effective stock management. The strong return suggests that stores may be under-staffed relative to their sales potential in some cases.

### 4f. Inventory Availability % (+£3,005 per 1% improvement — ***)

Every 1 percentage point improvement in stock availability is linked to approximately £3,005 more in monthly sales. A store that goes from 85% to 95% availability (a 10-point improvement) could expect around £30,050 more in monthly revenue from this change alone. This is one of the clearest operational levers in the model: empty shelves directly cost money.

### 4g. Competitor Distance (km) (−£3,432 per extra km further away — ***)

Counterintuitively, stores that are further from the nearest competitor earn less, not more. Each additional kilometre of distance to the nearest competitor is associated with approximately £3,432 less in monthly sales. The business explanation is that proximity to competitors signals a high-footfall, commercially vibrant location — town centres and retail parks where stores cluster together attract more customers than isolated locations. Being in a competitive cluster drives traffic to the whole area.

### 4h. Holiday Flag (+£16,995 in months with a public holiday — **)

Months containing a public holiday generate approximately £16,995 more in sales than equivalent non-holiday months. This uplift likely reflects increased consumer leisure time, family spending, and seasonal purchasing behaviour. Management can use this to plan targeted promotions, extended hours, and additional staffing for holiday months.

### 4i. Customer Rating (+£12,326 per 1-point improvement on a 5-point scale — **)

A 1-point improvement in average customer satisfaction rating is associated with approximately £12,326 more in monthly sales. This captures the commercial value of repeat visits, word-of-mouth recommendation, and customer loyalty. A store that moves from a 3.0 to a 4.0 rating would be expected to generate around £12,326 more per month as a result of that satisfaction improvement.

### 4j. Month Number (+£3,054 per month — not significant)

The model finds no statistically significant linear trend in sales across the four-month window (January to April 2025). Any month-to-month seasonality in the data is largely captured by the `holiday_flag` variable. The 4-month observation window is too narrow to draw meaningful conclusions about longer-term seasonal trends.

---

## 5. Dummy Variable Interpretation — Examples

### Reference Categories

| Variable | Reference Category | What the Model Compares Against |
|----------|-------------------|-------------------------------|
| `region` | East | All other regions are compared to East-region stores |
| `store_type` | Residential | All other store types are compared to Residential stores |

### Region dummies (reference = East)

- **region_West coefficient = +25,581.79 (\*\*\*)**: West-region stores generate approximately £25,582 more in monthly sales than an otherwise identical East-region store. This is the strongest regional differential and suggests the West is the highest-opportunity geographic market.
- **region_South coefficient = +21,161.90 (\*\*)**: South-region stores generate approximately £21,162 more than East — a significant and reliable premium.
- **region_North coefficient = +10,114.18** (p = 0.124, **not significant at 5%**): There is a positive numerical difference of £10,114 versus East, but the data does not confirm this is a genuine systematic effect rather than sampling variation. We cannot reliably claim North outperforms East.

### Store type dummies (reference = Residential)

- **store_Airport coefficient = +44,579.79 (\*\*\*)**: Airport stores generate approximately £44,580 more per month than an equivalent Residential store — the largest structural premium in the model. Captive traveller footfall, high dwell times, and travel-retail spending patterns create this substantial uplift.
- **store_Mall coefficient = +32,791.49 (\*\*\*)**: Mall stores generate approximately £32,791 more than Residential stores. The shared-destination nature of shopping malls and the variety of complementary retailers drive higher footfall and conversion.
- **store_High Street coefficient = +20,277.87 (\*\*\*)**: High Street stores generate approximately £20,278 more than Residential stores. Commercial visibility, passing trade, and proximity to other retail activity create this premium.

---

## 6. Variables Excluded from Regression

| Variable        | Reason for Exclusion                                              |
|-----------------|-------------------------------------------------------------------|
| `store_id`      | Unique identifier — no predictive signal                         |
| `monthly_profit`| Downstream financial outcome derived from sales — data leakage   |
| `month` (raw)   | Raw datetime has no linear meaning; replaced by `month_num` (1–4)|
| `region_East`   | Dropped as reference category for the region dummy set           |
| `store_Residential` | Dropped as reference category for the store_type dummy set  |
| `avg_discount_pct` (decimal) | Replaced by `avg_discount_pct_pct` (multiplied × 100) |

---

## 7. Data Cleaning Steps Applied Before Modelling

| Variable                 | Issue                    | Action                                     |
|--------------------------|--------------------------|---------------------------------------------|
| `competitor_distance_km` | 6 missing values (1.9%)  | Imputed with column median = **3.365 km**  |
| `customer_rating`        | 8 missing values (2.5%)  | Imputed with column median = **3.9**       |
| `avg_discount_pct`       | Stored as decimal        | Multiplied × 100 → `avg_discount_pct_pct` |
| `month`                  | Raw datetime             | Extracted `.month` integer → `month_num`  |

Median imputation was chosen over mean for `competitor_distance_km` due to potential right-skew (max = 22.02 km vs mean ~5.4 km), which can distort the mean. For `customer_rating`, the median of 3.9 was used for the same reason.

---

## 8. Final Model Selected

**Selected Model: Multiple Linear Regression (Model 2 in the equation section above)**

```
monthly_sales = 38,490.81
             + 1.2355 × marketing_spend
             + 27.4234 × footfall
             − 416.45 × avg_discount_pct_pct
             + 3,437.98 × staff_count
             + 3,004.91 × inventory_availability_pct
             − 3,432.03 × competitor_distance_km
             + 16,994.99 × holiday_flag
             + 12,326.42 × customer_rating
             + 3,053.86 × month_num
             + 10,114.18 × region_North
             + 21,161.90 × region_South
             + 25,581.79 × region_West
             + 44,579.79 × store_Airport
             + 20,277.87 × store_High Street
             + 32,791.49 × store_Mall
             + ε
```

| Model Fit Metric | Value |
|-----------------|-------|
| R² | 0.8580 |
| Adjusted R² | 0.8510 |
| RMSE | £40,059 |
| F-Statistic | 122.45 |
| F p-value | 5.03 × 10⁻¹¹⁹ |
| n | 320 |
| k (predictors) | 15 |
| Significant predictors | 12 of 15 (at p < 0.05) |

---

## 9. Reason for Selecting the Final Model

### 9.1 Statistical Reasons

The Multiple Regression model outperforms the simple regression models on every statistical measure:

- **Higher R²:** The multiple model explains 85.8% of the variation in monthly store sales, compared to 73.6% for the footfall-only simple model and just 16.7% for the marketing-spend-only model. This means the combined model has a substantially more complete picture of what determines store performance.
- **Higher Adjusted R²:** The Adjusted R² of 0.851 accounts for the additional predictors used and is still meaningfully higher than the simple model's 0.735. This confirms that the extra variables are earning their place — they genuinely improve the model rather than inflating R² artificially.
- **Lower RMSE:** The average prediction error falls from £53,374 (footfall only) to £40,059 — a reduction of over £13,000 per store per month. More accurate predictions mean better budget planning and performance monitoring.
- **Lower AIC:** The AIC of 6,798 for the multiple model is lower than 6,968 for the simple model, providing an independent confirmation that the multiple model is better-fitting after penalising for complexity.
- **Highly significant overall:** F = 122.45, p < 0.001. The entire model is statistically robust; the probability of these results occurring by chance is negligible.

### 9.2 Business Reasons

From a management perspective, the Multiple Regression model is the only one that provides the breadth of insight needed for real business decisions:

**It identifies what is actually driving sales.** The simple footfall model can tell you that more customers means more revenue — but that is not an actionable insight for most strategic decisions. The multiple model reveals that **store location type is the single strongest driver**, that **inventory availability has a direct, quantifiable revenue impact**, that **customer satisfaction is worth £12,326 per rating point**, and that **the West and South markets structurally outperform the East**.

**It separates the contribution of each driver.** Without multiple regression, it is impossible to disentangle whether a high-performing store is succeeding because of its location, its marketing investment, its staffing levels, or its stock availability. The multiple model controls for each factor simultaneously, giving a cleaner picture of individual contributions.

**It produces more reliable forecasts.** The RMSE of £40,059 represents approximately 5.9% of the mean monthly sales (£680,629). While not perfect, this error rate is operationally useful for budgeting and target-setting. The simple model's RMSE of £53,374 (7.8% of mean) would produce materially less accurate forecasts.

**It directly supports eight business levers that management can act on.** The model confirms statistically significant, actionable relationships for: store format selection, inventory management, marketing investment, footfall-driving activities, staff resourcing, regional prioritisation, service quality improvement, and holiday-period planning. No single-predictor model could produce this breadth of guidance.

**It provides a fair basis for store performance benchmarking.** Because the model controls for structural factors (location type, region) that are outside a store manager's control, the residuals from the multiple model are a fairer measure of store performance than raw sales figures. Stores with large positive residuals are genuinely outperforming what their circumstances predict; stores with large negative residuals may need targeted support.

### 9.3 Limitations Accepted

The model does not explain 14.2% of sales variation. Unmeasured factors — product mix, staff quality beyond headcount, local competitor promotions, economic conditions, and online channel effects — remain outside the model. Three predictors (`avg_discount_pct`, `month_num`, and `region_North`) were not statistically significant and should be interpreted with caution. The 4-month observation window also limits the model's ability to capture long-run seasonality.

Despite these limitations, the Multiple Regression model is significantly more complete and more reliable than any available alternative, and it is the appropriate tool for the business decisions described in this analysis.

---

*Significance codes: *** p < 0.001 | ** p < 0.01 | * p < 0.05*  
*Reference categories: region = East | store_type = Residential*  
*Generated as part of Part 3 Regression Insights Assignment — Tasks 3 through 8*
