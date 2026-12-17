[README (1).md](https://github.com/user-attachments/files/36518770/README.1.md)
# Forecasting CPI and Market Volatility

## Objective

I repaired a CPI forecasting pipeline, modeled changes in market volatility, and compared forecasts across multiple starting dates.

## Methodology

- I used monthly U.S. CPI data from FRED's CPIAUCNS series, covering 2000 to June 2026.
- I diagnosed three errors in the analyst's pipeline:
  - The ADF decision was backward, leading the model to skip differencing.
  - The residual check included large start-up errors that hid remaining patterns.
  - The model left out yearly seasonality, producing almost identical changes each month.
- I fitted a SARIMA model with ordinary and seasonal differencing, removed start-up residuals, and checked the remaining errors with Ljung–Box tests.
- I fitted GARCH(1,1) to daily S&P 500 returns from 2000 to 2024 and calculated how long a variance shock lasts.
- I wrote an expanding-window backtest that trains only on observations before each forecast origin.
- I saved the backtest and forecasting helpers in `src/forecast_evaluation.py`.

## Key Findings

The repaired SARIMA forecast captured CPI's seasonal ups and downs, but its Ljung–Box p-values of **0.0144** and **0.0183** showed that its residuals still contained patterns.

The GARCH model estimated a shock half-life of **39.5 trading days**, showing that periods of high volatility can last well beyond the initial market move.

Across **11 forecast origins**, the models had the following mean MASE scores, where lower is better:

| Forecaster | Mean MASE |
|---|---:|
| Seasonal naive | 1.6324 |
| ARIMA(2,1,1) | 0.6178 |
| SARIMA | 0.4719 |

SARIMA beat ARIMA at **8 of the 11 origins**, reducing mean MASE by about **24%**. All three performed worst from the June 2021 origin, which shows why I compared several forecast periods instead of relying on one successful year.

These results are not fully out of sample because I chose the model orders using the full series, and the final evaluation includes an interpolated CPI observation.
