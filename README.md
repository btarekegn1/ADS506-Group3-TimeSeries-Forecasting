
# Solar Energy Production Forecasting Using Time Series Analysis

**University of San Diego**  
**Course:** ADS-506 – Applied Time Series Analysis  
**Project:** Final Team Project – Group 3  
**Term:** Fall 2026

## Team Members

- Brandon Rodriguez-Andrade
- Bereket Tarekegn
- Mitchell Capp

## 1. Project Overview

This project investigates solar energy production at Calgary Fire Hall Headquarters using historical electricity generation data from 2018 to 2022.

The primary objective is to develop and evaluate time series forecasting models that accurately capture seasonal production patterns and support municipal energy planning, electricity purchasing, budgeting, and operational decision-making.

The project integrates exploratory data analysis, statistical modeling, forecast validation, model comparison, and data storytelling.

## 2. Business Problem

Solar energy production varies significantly throughout the year due to seasonal changes in daylight hours and environmental conditions.

Without reliable forecasts, facility managers may face challenges in:

- Anticipating monthly solar electricity generation.
- Estimating future grid electricity requirements.
- Developing accurate energy budgets.
- Identifying unusual production patterns.
- Distinguishing monitoring issues from actual production declines.

This project addresses these challenges by developing a statistically validated forecasting approach.

## 3. Dataset

The dataset was obtained from the City of Calgary Open Data Portal and processed to focus on Calgary Fire Hall Headquarters.

| Attribute | Description |
|---|---|
| Location | Calgary Fire Hall Headquarters |
| Historical period | January 2018 – December 2022 |
| Frequency | Monthly |
| Total observations | 60 months |
| Target variable | Solar electricity production |
| Unit of measurement | Kilowatt-hours (kWh) |
| Training period | January 2018 – December 2021 |
| Validation period | January 2022 – December 2022 |
| Forecast period | January 2023 – December 2023 |

### Data Preparation

- Filtered records for Calgary Fire Hall Headquarters.
- Aggregated electricity production into monthly observations.
- Evaluated missing and incomplete monitoring records.
- Examined seasonal patterns and historical trends.
- Converted the processed dataset into a time series structure.

The processed dataset is available at:

`data/processed/monthly_solar_fire_hall.csv`

## 4. Exploratory Data Analysis

Exploratory analysis identified strong annual seasonality in solar energy production.

Key observations include:

- Higher electricity generation during summer months.
- Lower electricity generation during winter months.
- July generally represents the strongest production period.
- December is among the lowest production months.
- Historical annual recorded production ranges from approximately 17,849 to 19,166 kWh.

Incomplete monitoring records, particularly in January 2022 and February 2021, were identified as potential data-quality concerns.

## 5. Forecasting Methodology

Four forecasting approaches were evaluated:

| Model | Description |
|---|---|
| Seasonal Naive | Uses the corresponding month from the previous year as a benchmark. |
| TSLM | Time series linear regression capturing seasonal patterns. |
| ETS | Exponential smoothing incorporating time series components. |
| ARIMA | Autoregressive integrated moving average modeling temporal and seasonal relationships. |

The analytical workflow included:

1. Data preparation and exploratory analysis.
2. Seasonality and trend assessment.
3. Model specification and estimation.
4. Transformation assessment.
5. Residual diagnostics.
6. Time series cross-validation.
7. Holdout forecast evaluation.
8. Model selection and final forecasting.

## 6. Model Evaluation

The first 48 monthly observations were used for model training, while the remaining 12 observations were reserved for out-of-sample validation.

Forecast accuracy was evaluated using:

- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- Mean Absolute Percentage Error (MAPE)

RMSE was prioritized for final model selection because it places greater emphasis on larger forecasting errors.

### Key Validation Results

| Model | RMSE (kWh) |
|---|---:|
| ARIMA | 192.32 |
| TSLM | 201.03 |
| Seasonal Naive | 273.66 |

ARIMA achieved the lowest RMSE, representing approximately a 29.7% improvement over the seasonal naive benchmark.

TSLM achieved the lowest MAE, while ETS achieved the lowest percentage error. These results demonstrate that model performance depends on the selected evaluation metric.

### Sensitivity Analysis

An additional evaluation was conducted by excluding January 2022 from validation scoring due to incomplete monitoring records.

| Model | Adjusted RMSE (kWh) |
|---|---:|
| ARIMA | 194.50 |
| TSLM | 202.40 |

ARIMA remained the preferred model based on RMSE, supporting the final model selection.

## 7. Final Forecast

The selected ARIMA model was refitted using all 60 monthly observations to generate a 12-month forecast for 2023.

| Forecast Indicator | Estimated Production |
|---|---:|
| Annual production | 18,738 kWh |
| July production | 2,668 kWh |
| December production | 139 kWh |
| Forecast horizon | 12 months |
| Prediction intervals | 80% and 95% |

The forecast indicates continued strong seasonality, with estimated July production approximately 19 times higher than December production.

Prediction intervals communicate the uncertainty associated with future monthly electricity generation.

The 2023 forecast represents a retrospective forecasting exercise based on historical data available through December 2022.

## 8. Business Recommendations

Based on the forecasting results, the following recommendations are proposed:

- Incorporate monthly solar production forecasts into energy budgeting.
- Combine forecasted solar generation with facility electricity demand and tariff information.
- Use forecast ranges as a baseline for identifying unusual production patterns.
- Improve monitoring completeness and data-quality controls.
- Update forecasting models as new observations become available.
- Evaluate the applicability of this methodology to other municipal solar installations.

## 9. Limitations

- The analysis focuses on a single municipal facility.
- Only five years of historical observations were available.
- Final holdout validation covers one year.
- Incomplete monitoring records may affect recorded production totals.
- Weather, snow accumulation, and equipment conditions were not explicitly modeled.
- Statistical prediction intervals may include negative lower bounds, although physical electricity production cannot be negative.

Additional historical data and external explanatory variables could improve future forecasting applications.

## 10. Technologies and Tools

- R
- RStudio
- Quarto
- Git and GitHub
- Microsoft PowerPoint

### R Packages

- tidyverse
- fpp3
- tsibble
- fable
- feasts
- ggplot2
- lubridate
- knitr

## 11. Reproducing the Analysis

1. Clone or download this repository.
2. Open the repository in RStudio.
3. Install the required R packages.

    install.packages(c("tidyverse", "fpp3", "lubridate", "knitr"))

4. Verify that the processed dataset is available in the data directory.
5. Open the final forecasting Quarto (.qmd) document.
6. Execute the analysis and render the document using Quarto.
7. Review the generated visualizations, model diagnostics, accuracy metrics, and forecast outputs.

## 12. Final Project Deliverables

- Historical and processed datasets
- Exploratory data analysis
- Individual forecasting model analyses
- Consolidated forecasting analysis
- Model evaluation and final forecast
- Final data story presentation
- Final written technical report

## 13. Conclusion

This project demonstrates the practical application of time series forecasting to municipal solar energy production.

Among the evaluated forecasting approaches, ARIMA achieved the lowest validation RMSE and reduced forecasting error by approximately 30% compared with the seasonal naive benchmark.

The results highlight the importance of understanding seasonality, evaluating data quality, validating model performance, and communicating forecast uncertainty.

A statistically validated forecasting approach can provide a valuable foundation for energy planning, operational monitoring, and informed decision-making.

## 14. References

- City of Calgary Open Data Portal.  
  https://data.calgary.ca/

- Hyndman, R. J., & Athanasopoulos, G. (2021).  
  Forecasting: Principles and Practice (3rd ed.).  
  https://otexts.com/fpp3/

- R Project for Statistical Computing.  
  https://www.r-project.org/

- Quarto.  
  https://quarto.org/

## Acknowledgments

This project was completed as part of the Master of Science in Applied Data Science program at the University of San Diego under the instruction of Professor Dave Hurst.

---

**University of San Diego | ADS-506 | Group 3 | 2026**
