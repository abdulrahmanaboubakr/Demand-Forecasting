# Demand Forecasting & Predictive Analytics

## Project Overview

This project explores demand forecasting using historical retail data. It compares traditional time-series forecasting approaches with regression and machine-learning models to understand how different methods can support demand planning and replenishment decisions.

The forecasting methods used in this project are:

- Moving Average (MA)
- Weighted Moving Average (WMA)
- Linear Regression
- LightGBM


## Forecasting Methods

### 1. Moving Average (MA)

Uses the average demand over a selected number of previous periods to forecast future demand.

### 2. Weighted Moving Average (WMA)

Uses weighted historical demand observations, assigning different importance to different periods.

### 3. Linear Regression

Models the relationship between demand and explanatory variables to generate demand predictions.

### 4. LightGBM

Uses a gradient-boosting decision-tree algorithm to model patterns and relationships in the data for demand prediction.

## Project Workflow

1. Load and inspect the dataset.
2. Prepare the data for analysis and forecasting.
3. Explore historical demand patterns and relevant variables.
4. Develop forecasting models using MA, WMA, Linear Regression, and LightGBM.
5. Evaluate and compare model performance using forecasting error metrics.
6. Review the forecasts and consider their implications for demand planning and inventory replenishment.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- LightGBM
- Matplotlib / Seaborn 
