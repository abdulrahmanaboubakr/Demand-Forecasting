# Demand Forecasting – Exploratory Analysis & Model Insights

## 1. Project Context

This document summarizes the main findings from the `Demand_Forecasting.ipynb` notebook. The analysis explores demand patterns in the dataset and compares four forecasting approaches:

- Moving Average (MA)
- Weighted Moving Average (WMA)
- Linear Regression
- LightGBM

The objective is to understand demand behavior and assess how different forecasting methods perform on unseen, later-dated observations.

## 2. Dataset Overview

The dataset contains **76,000 observations** across **16 original columns**, covering **January 1, 2022 to January 30, 2024**.

- 5 stores
- 20 products
- 5 product categories
- 4 regions
- 760 calendar days

The notebook's initial data-quality checks found **no missing values** and **no duplicate rows**.

## 3. Exploratory Data Analysis – Key Insights

### 3.1 Demand by Product Category

Groceries recorded the highest total demand and the highest average demand per observation. Furniture recorded the lowest average demand.

| Category | Average Demand | Total Demand |
|---|---:|---:|
| Groceries | 120.98 | 3,677,684 |
| Clothing | 112.62 | 1,369,456 |
| Electronics | 97.48 | 889,036 |
| Toys | 92.61 | 985,338 |
| Furniture | 73.58 | 1,006,590 |

**Planning implication:** Category-level demand differs considerably. Forecasting and replenishment decisions should therefore be reviewed at an appropriate product or category level rather than assuming one demand pattern applies to every item.

### 3.2 Demand and Promotions

| Promotion | Average Demand |
|---|---:|
| No promotion | 95.03 |
| Promotion | 123.27 |

Observations with a promotion had higher average demand in this dataset.

**Interpretation note:** This is an observed association, not proof that promotions alone caused the increase. The notebook's cross-tabulation also shows that promotion records are associated with different discount levels: non-promotion records have discounts of 0%, 5%, or 10%, while promotion records have discounts of 10%, 15%, 20%, or 25%. Promotion and discount effects are therefore not isolated in this comparison.

### 3.3 Seasonality and Regional Demand

Summer had the highest average demand among the four seasons in each region:

| Region | Summer Average Demand |
|---|---:|
| East | 115.39 |
| North | 112.84 |
| South | 115.09 |
| West | 108.11 |

**Planning implication:** Seasonal demand patterns may be useful when preparing regional forecasts and reviewing inventory before periods of higher demand.

### 3.4 Day-of-Week Demand

Average demand was relatively similar across the days of the week, ranging from approximately **103.42 on Monday** to **105.19 on Wednesday**.

**Planning implication:** The notebook's aggregate results do not show a large day-of-week difference. Any day-level replenishment policy should be validated at a more detailed product/store level before being changed.

## 4. Forecasting Approach

The notebook engineered historical demand features for each Store–Product combination:

- Previous day's demand (`demand_yesterday`)
- Demand seven days earlier (`demand_last_week`)
- Previous seven-day average demand (`demand_avg_7`)
- Current price relative to its previous seven-day average (`price_vs_recent`)
- Calendar day, discount, promotion, and epidemic indicators

The data was split chronologically:

| Dataset | Period | Rows |
|---|---|---:|
| Training | January 8, 2022 – November 1, 2023 | 66,300 |
| Testing | November 2, 2023 – January 30, 2024 | 9,000 |

This time-based split evaluates the models on a later period than the training data.

## 5. Model Performance

The notebook evaluated the forecasts using **Mean Absolute Error (MAE)**. Lower MAE indicates a smaller average absolute difference between actual and predicted demand.

| Model | MAE |
|---|---:|
| Naive (previous-day demand) | 41.00 |
| Moving Average (7-day) | 32.12 |
| Weighted Moving Average (7-day) | 32.11 |
| Linear Regression | 10.63 |
| LightGBM | **9.94** |

### Main findings

1. Both seven-day moving-average methods improved on the Naive baseline.
2. MA and WMA had almost identical MAE values (32.12 and 32.11).
3. Linear Regression achieved a substantially lower MAE than the moving-average methods.
4. LightGBM achieved the lowest MAE among the tested models at **9.94**, approximately **6.5% lower than Linear Regression's MAE** on the same test set.

**Best-performing model in this experiment: LightGBM.**

This result applies to the dataset, feature set, split, and model settings used in the notebook. It should not be treated as a guarantee that LightGBM will outperform the other methods on every product, store, or future dataset.
