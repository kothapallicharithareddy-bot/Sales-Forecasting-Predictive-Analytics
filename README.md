# Sales Forecasting & Predictive Analytics Dashboard

## Project Overview

This project presents an interactive Power BI dashboard for analyzing historical sales trends, comparing actual and predicted sales, forecasting future sales, and evaluating predictive model performance.

The dashboard was developed as part of my Data Analytics Internship Task 3: Predictive Analytics.

## Objectives

- Analyze historical sales trends.
- Visualize actual versus predicted sales.
- Forecast future sales using time-series techniques.
- Evaluate predictive model accuracy.
- Compare forecasting model performance.
- Present insights through an interactive Power BI dashboard.

## Tools and Technologies

- **Power BI Desktop** – Dashboard development and visualization.
- **DAX** – Measures and calculations.
- **Python** – Data preprocessing and predictive modeling.
- **Holt-Winters Exponential Smoothing** – Time-series forecasting.
- **Power Query** – Data transformation.

## Dashboard Features

### Key Performance Indicators (KPIs)

- Total Historical Sales
- Forecasting Accuracy
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

### Dashboard Visualizations

- Monthly Historical Sales Trend
- Actual vs Predicted Sales
- Future Sales Forecast
- Model Error Comparison

## Predictive Model

The forecasting model uses Holt-Winters Exponential Smoothing with additive trend and multiplicative seasonality to capture sales trends and seasonal patterns.

The model was compared against a Seasonal-Naive baseline using historical sales data.

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| Total Historical Sales | $2,261,536.78 |
| Forecasting Accuracy | 79.19% |
| Mean Absolute Error (MAE) | $12,519.77 |
| Root Mean Squared Error (RMSE) | $16,320.86 |
| Weighted Absolute Percentage Error (WAPE) | 20.81% |

The reported accuracy is calculated as 100% minus WAPE and is a descriptive error-based score, not the percentage of exactly correct predictions.

## Model Comparison

| Model | MAE | RMSE |
|---|---:|---:|
| Holt-Winters | $12,519.77 | $16,320.86 |
| Seasonal-Naive Baseline | $15,444.18 | $18,932.10 |

Holt-Winters achieved lower prediction errors than the Seasonal-Naive baseline on the 2018 test data.

## Key Insights

- Historical sales show seasonal fluctuations.
- The model captures general sales patterns but underpredicts some high-sales periods.
- Holt-Winters outperforms the baseline model.
- Future forecasts cover January to June 2019, following the historical dataset.

## Dashboard Preview

![Sales Forecasting Dashboard](Dashboard_Preview.png)

## Repository Contents

| File | Description |
|---|---|
| Sales_Forecasting_Dashboard.pbix | Power BI dashboard file |
| Dashboard_Preview.png | Dashboard screenshot |
| README.md | Project documentation |

## Conclusion

This project demonstrates the application of predictive analytics, time-series forecasting, model evaluation, and Power BI visualization to support data-driven business analysis.

