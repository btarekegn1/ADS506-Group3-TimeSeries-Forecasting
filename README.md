# Solar Energy Production Forecasting Using Time Series Analysis

**University of San Diego**  
**Course:** ADS-506 – Applied Time Series Analysis  
**Project:** Final Group Project – Group 3

## Team Members
- Brandon Rodriguez-Andrade
- Bereket Tarekegn
- Mitchell Capp

## 1. Project Overview

This project analyzes historical solar electricity production at Calgary Fire Hall Headquarters in Calgary, Alberta, Canada, using time series forecasting techniques.

The primary objective is to identify seasonal production patterns, develop forecasting models, and compare their predictive accuracy to determine which approach is most effective for forecasting monthly solar electricity generation.

The project is completed as part of the University of San Diego's ADS-506 Applied Time Series Analysis course.

## 2. Dataset Description

The dataset contains monthly solar electricity production records from January 2018 through December 2022.

| Attribute | Description |
|---|---|
| Location | Calgary Fire Hall Headquarters, Canada |
| Time Period | January 2018 – December 2022 |
| Frequency | Monthly |
| Observations | 60 |
| Target Variable | Electricity Production (kWh) |
| Data Source | City of Calgary Open Data |

The dataset demonstrates recurring seasonal patterns, with higher solar electricity production during summer months and lower production during winter.

**Dataset source:** City of Calgary Open Data Portal.

## 3. Project Objectives

1. Explore historical trends and seasonal patterns in solar electricity production.
2. Prepare monthly time series data for forecasting.
3. Develop and evaluate multiple forecasting models.
4. Compare model performance using consistent evaluation metrics.
5. Identify the most suitable forecasting approach for the dataset.
6. Communicate findings through a technical report and an executive presentation.

## 4. Forecasting Methodologies

The project evaluates three time series forecasting approaches.

### Time Series Linear Regression (TSLM)

TSLM models electricity production using regression-based trend and seasonal components.

The analysis compares:

- A manually specified trend-and-seasonal model.
- A seasonal-only model selected by comparing candidate specifications using AICc.

### ARIMA

Autoregressive Integrated Moving Average (ARIMA) models capture autocorrelation patterns, differencing requirements, and seasonal relationships.

The ARIMA analysis will compare manually specified and automatically selected model specifications.

### Exponential Smoothing (ETS)

ETS models forecast electricity production using combinations of error, trend, and seasonal components.

The ETS analysis will evaluate model performance against the same testing dataset.

## 5. Training and Testing Strategy

To evaluate forecasting accuracy, the dataset is divided chronologically.

| Dataset | Period | Observations |
|---|---|---:|
| Training | January 2018 – December 2021 | 48 |
| Testing | January 2022 – December 2022 | 12 |

All forecasting approaches will use the same testing period to support consistent model comparisons.

## 6. Preliminary TSLM Results

The initial TSLM analysis produced the following results.

| Model | RMSE | MAE | MAPE |
|---|---:|---:|---:|
| Manual TSLM | 233.96 | 187.22 | 41.76% |
| Seasonal TSLM | **201.03** | **167.72** | **28.82%** |

The seasonal-only model achieved lower forecasting errors across all three metrics.

These findings suggest that monthly seasonality is an important predictor of solar electricity production for this dataset.

Results from ARIMA and ETS will be incorporated as the project progresses.

## 7. Tools and Technologies

The analysis is conducted using:

- **R:** Statistical analysis and forecasting.
-
