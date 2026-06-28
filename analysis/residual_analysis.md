# Residual Analysis — Multiple Regression Model
## Part 3 – Regression Insights: Retail Chain Sales Analysis

---

## 1. Overview

This analysis examines the residuals from the **Multiple Regression Model (Model 3)**, which is the selected final model. Residuals are the difference between actual monthly sales and the sales the model predicted for each store-month observation.

**Residual = Actual Monthly Sales − Predicted Monthly Sales**

A **positive residual** means the store performed better than the model expected — the model under-predicted its sales.  
A **negative residual** means the store performed worse than the model expected — the model over-predicted its sales.

Understanding which stores fall far outside the model's predictions helps identify stores with exceptional performance or structural challenges that the model's variables do not fully explain.

---

## 2. Predicted Sales and Residuals — Model Used

**Model:** Multiple Linear Regression  
**Predictors:** marketing_spend, footfall, avg_discount_pct_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, month_num, region dummies (ref: East), store_type dummies (ref: Residential)  
**Observations:** 320 (80 stores × 4 months)

Predicted sales were calculated using the estimated model equation applied to each of the 320 store-month records. Residuals were computed as Actual − Predicted for every record.

### Residual Diagnostic Summary

| Diagnostic | Value | Interpretation |
|------------|-------|---------------|
| Mean of residuals | 0.0000 | Confirms the model is unbiased on average |
| Std deviation of residuals | £39,044 | Typical spread around the prediction |
| RMSE | £40,059 | Average prediction error per store-month |
| Minimum residual | −£137,331 | Largest single over-prediction by the model |
| Maximum residual | +£111,604 | Largest single under-prediction by the model |
| Residuals beyond ±2σ | 12 records | 3.75% of observations — acceptable |
| Residuals beyond ±3σ | 2 records | Confirmed outliers |

The mean residual of exactly zero confirms that the model is correctly specified and unbiased at the aggregate level. The overall distribution is reasonably well-behaved, with only 12 records (3.75%) falling outside two standard deviations.

---

## 3. Five Largest Positive Residuals

These are records where actual sales were significantly **higher** than the model predicted. The model **under-predicted** performance for these stores.

| Rank | Store ID | Month | Region | Store Type | Actual Sales (£) | Predicted Sales (£) | Residual (£) | Std Residual |
|------|----------|-------|--------|------------|-----------------|--------------------|--------------|-----------:|
| 1 | STR-1058 | 2 | East | High Street | 870,937.40 | 759,333.05 | +111,604.35 | +2.786 |
| 2 | STR-1028 | 4 | East | Mall | 713,611.16 | 614,519.27 | +99,091.89 | +2.474 |
| 3 | STR-1073 | 3 | East | Residential | 813,316.71 | 724,431.93 | +88,884.78 | +2.219 |
| 4 | STR-1051 | 2 | East | Airport | 787,715.51 | 700,152.66 | +87,562.85 | +2.186 |
| 5 | STR-1030 | 2 | West | Residential | 820,519.04 | 736,664.43 | +83,854.61 | +2.093 |

---

## 4. Five Largest Negative Residuals

These are records where actual sales were significantly **lower** than the model predicted. The model **over-predicted** performance for these stores.

| Rank | Store ID | Month | Region | Store Type | Actual Sales (£) | Predicted Sales (£) | Residual (£) | Std Residual |
|------|----------|-------|--------|------------|-----------------|--------------------|--------------|-----------:|
| 1 | STR-1023 | 2 | South | Mall | 627,171.90 | 764,503.11 | −137,331.21 | −3.428 |
| 2 | STR-1017 | 3 | West | High Street | 685,379.08 | 808,772.02 | −123,392.94 | −3.080 |
| 3 | STR-1007 | 2 | West | Mall | 800,451.94 | 913,542.14 | −113,090.20 | −2.823 |
| 4 | STR-1012 | 1 | West | Residential | 595,467.60 | 707,323.36 | −111,855.76 | −2.792 |
| 5 | STR-1060 | 1 | West | Mall | 721,079.35 | 802,866.47 | −81,787.12 | −2.042 |

> Records with Std Residual beyond ±3σ (STR-1023 Month 2 and STR-1017 Month 3) are confirmed strong outliers warranting investigation.

---

## 5. Business Interpretation of Residuals

### 5.1 Positive Residuals — Stores That Outperformed Predictions

**STR-1058, Month 2 (East, High Street) — Residual: +£111,604**  
This is the largest positive residual in the dataset. The store's February sales of £870,937 significantly exceeded the model's prediction of £759,333. The model accounts for this store's footfall, marketing spend, staffing, and location, yet sales were still £111,604 higher than expected. This suggests that STR-1058 may have benefited from an unobserved driver in February — for example, a localised promotional campaign, a nearby competitor closure, a community event, or exceptional staff conversion rates. This store is a candidate for a qualitative deep-dive to understand what drives its exceptional performance.

**STR-1028, Month 4 (East, Mall) — Residual: +£99,092**  
A Mall store in the East performing £99,092 ahead of its predicted level in April (Month 4). The model would already expect this store to benefit from the Mall premium (+£32,791) and its footfall and marketing mix. The additional outperformance suggests a possible unmodelled factor such as a high-performing product category, in-store event, or an unusually strong conversion rate among its visitors.

**STR-1073, Month 3 (East, Residential) — Residual: +£88,885**  
A Residential-format store generating £88,885 more than predicted in March. Residential stores receive no location premium in the model. If this store is consistently outperforming predictions, it may be in a higher-density or more affluent catchment area than is captured by the regional dummy variable alone. Management may wish to reclassify or review the store's trading environment.

**STR-1051, Month 2 (East, Airport) — Residual: +£87,563**  
An Airport store that exceeded predictions by £87,563 in February. Airport stores already attract a structural premium (+£44,580) from the model. The residual suggests that this specific airport location may have additional advantages — perhaps higher passenger volumes, a larger retail footprint, or a favourable tenant mix — that the average Airport coefficient cannot capture.

**STR-1030, Month 2 (West, Residential) — Residual: +£83,855**  
A Residential West store that delivered £83,855 more than the model predicted in February. The West region already carries a significant premium (+£25,582 vs East). The additional outperformance may reflect localised demand conditions or a period of strong customer acquisition that the model's predictors do not account for.

---

### 5.2 Negative Residuals — Stores That Underperformed Predictions

**STR-1023, Month 2 (South, Mall) — Residual: −£137,331 (3.4σ)**  
This is the single largest residual in the entire dataset, and it is a strong statistical outlier at −3.4 standard deviations. The model predicted £764,503 but actual sales were only £627,172 — a shortfall of £137,331. STR-1023 is a Mall store in the South, which would normally be expected to benefit from both the Mall premium and the South regional advantage. The extreme under-delivery in February suggests a major operational or trading disruption that month: a possible cause could include a temporary store closure, a supply chain failure that emptied shelves, a major refurbishment, or a one-off incident that suppressed traffic. This record should be investigated before being relied upon in any future model or budget cycle.

**STR-1017, Month 3 (West, High Street) — Residual: −£123,393 (3.1σ)**  
The second strongest outlier. A West High Street store sold £123,393 less than predicted in March. The model predicts this store should benefit from both the West regional premium and the High Street location advantage. The very large negative residual could reflect a trading disruption, a sudden deterioration in local conditions (roadworks, local business closures reducing footfall), or a significant fall in inventory availability not captured in the dataset. This is the second confirmed 3σ outlier.

**STR-1007, Month 2 (West, Mall) — Residual: −£113,090**  
A West Mall store that underperformed by £113,090 in February. Note that STR-1007 also had an extremely high marketing spend in this month (£172,415 — the highest in the entire dataset). Despite this exceptional marketing investment, the store fell well short of its predicted revenue. This suggests that marketing spend beyond a certain threshold may not generate proportional returns, or that the high marketing spend in Month 2 was a response to a difficult trading period rather than a driver of performance. This store-month is also the likely basis for concerns about the high-end outlier in the marketing spend distribution noted during data cleaning.

**STR-1012, Month 1 (West, Residential) — Residual: −£111,856**  
A West Residential store that generated £111,856 less than predicted in January. Despite benefiting from the West premium, this store is consistently the model's weakest performer relative to prediction. The high marketing spend in this month (£138,856 — the third highest in the dataset) again did not produce the expected output, raising a similar concern to STR-1007: heavy marketing investment in some West stores may not be translating to proportional sales.

**STR-1060, Month 1 (West, Mall) — Residual: −£81,787**  
A West Mall store underperforming by £81,787 in January. As with STR-1007, this is a West Mall store that failed to meet expectations despite favourable structural characteristics. The cluster of large negative residuals in West Mall stores warrants attention.

---

## 6. Model Under-Prediction and Over-Prediction by Segment

### By Store Type

| Store Type | Mean Residual (£) | Std Dev (£) | n |
|------------|-----------------|-------------|---|
| Airport | 0.0 | 42,270 | 28 |
| High Street | 0.0 | 37,391 | 116 |
| Mall | 0.0 | 42,494 | 76 |
| Residential | 0.0 | 38,055 | 100 |

All store types have a mean residual of approximately zero, confirming that the model is not systematically biased toward any store format. However, **Airport and Mall stores show the highest residual variability**, with standard deviations above £42,000. This suggests that while the model captures the average Mall or Airport premium well, individual Mall and Airport stores vary more unpredictably around their predicted values. This may reflect the greater diversity within these formats — a small regional airport is a very different trading environment from a major international hub.

### By Region

| Region | Mean Residual (£) | Std Dev (£) | n |
|--------|-----------------|-------------|---|
| East | 0.0 | 41,096 | 104 |
| North | 0.0 | 34,052 | 64 |
| South | 0.0 | 39,683 | 60 |
| West | 0.0 | 40,317 | 92 |

The **North region has the lowest residual variability**, suggesting the model predicts North region stores most consistently. The **East region shows the highest spread** of individual prediction errors, which is notable given that East is the reference category in the model — all regional effects are measured relative to East stores. This greater variability in the East may reflect a more heterogeneous mix of store locations within that region.

### By Month

| Month | Mean Residual (£) | Interpretation |
|-------|-----------------|---------------|
| 1 (Jan) | −2,581 | Very slight average over-prediction in January |
| 2 (Feb) | +4,778 | Very slight average under-prediction in February |
| 3 (Mar) | −1,813 | Very slight average over-prediction in March |
| 4 (Apr) | −384 | Essentially zero average error in April |

Monthly mean residuals are very small relative to the overall RMSE, confirming that `month_num` does not need to be retained as a predictor to address systematic monthly bias. The model performs comparably across all four months.

---

## 7. Conclusions and Recommendations

### What the Residual Analysis Confirms

1. **The model is well-calibrated overall.** The mean residual is zero and residuals are approximately symmetrically distributed, with no systematic direction of error.
2. **12 out of 320 observations (3.75%) fall beyond ±2σ.** This is within the expected range for a normally distributed variable and indicates no alarming level of misfit.
3. **Two observations exceed ±3σ** (STR-1023 Month 2 and STR-1017 Month 3). These are confirmed outliers and should be investigated for data quality or operational anomalies before the model is used to forecast those stores.

### Potential Under-Prediction Pattern

The five largest positive residuals are clustered in **East region stores** (4 out of 5). This may suggest that within the East region, there is unobserved heterogeneity — certain East stores benefit from factors not captured in the model's regional dummy. More granular geographic or catchment-area data could improve model fit for this region.

### Potential Over-Prediction Pattern

The five largest negative residuals include three stores in the **West region** (STR-1017, STR-1007, STR-1060 and STR-1012), and two of these involved anomalously high marketing spend. This cluster suggests that the model may be over-estimating the returns from West region stores that invest heavily in marketing, possibly because the marketing spend coefficient represents an average return that does not hold at very high spend levels. A future model could explore whether a non-linear (log-transformed) marketing spend variable better captures diminishing returns.

### Actionable Recommendations

- **Investigate STR-1023 (Month 2) and STR-1017 (Month 3)** as priority cases. Their extreme residuals may indicate data errors, operational disruptions, or exceptional circumstances that should be excluded or annotated before using the model for forecasting.
- **Deep-dive into STR-1058 and STR-1028**, which consistently over-deliver relative to predictions. Understanding their success factors could inform best practices for other stores.
- **Review marketing spend efficiency at West region stores** where large investments have not produced expected returns (STR-1007 Month 2, STR-1012 Month 1). These cases suggest a potential diminishing return at high spend levels that the current linear model cannot capture.

---

*Final model used: Multiple Linear Regression (Model 3) — R² = 0.858, Adj R² = 0.851, RMSE = £40,059*  
*Reference categories: region = East; store_type = Residential*  
*n = 320 observations (80 stores × 4 months, January–April 2025)*
