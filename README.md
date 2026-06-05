# Project 8 — Time Series Forecasting: Daily Female Births (California, 1959)

## Overview

This project applies SARIMA modeling to forecast daily female births in California across 1959. The dataset has 365 daily observations and is a classic benchmark for time series analysis. The full pipeline covers exploratory decomposition, stationarity testing, order selection, model fitting, and out-of-sample forecasting with confidence intervals.

This is the first project in my Time Series Analysis learning arc, which follows the regression arc (Projects 6 and 7) in my data science portfolio.

---

## Dataset

- **Source:** [Daily Female Births Dataset — UCI / Jason Brownlee's ML Mastery](https://raw.githubusercontent.com/jbrownlee/Datasets/master/daily-total-female-births.csv)
- **Records:** 365 daily observations (January–December 1959)
- **Target variable:** Number of female births per day
- **No missing values**

---

## Pipeline Summary

### Stage 1 — Data Loading and Time Series Plot
Loaded the dataset with a datetime index. Plotted the raw series to get a first impression of trend, seasonality, and noise. The series showed moderate fluctuation with no obvious upward or downward drift.

### Stage 2 — Seasonal Decomposition
Applied STL-style additive decomposition with `period=7` (weekly). Findings:
- **Trend:** Flat. No sustained increase or decrease across the year.
- **Seasonality:** Clear weekly cycle — a consistent pattern repeating every 7 days.
- **Residual:** Random noise with no visible structure remaining.

### Stage 3 — Stationarity Testing (ADF)
Ran the Augmented Dickey-Fuller test on the raw series.
- **ADF statistic:** strongly negative
- **p-value:** 0.000052
- **Conclusion:** Series is stationary (p << 0.05). No differencing needed → **d = 0**.

### Stage 4 — ACF/PACF Analysis
Plotted autocorrelation and partial autocorrelation functions to identify ARIMA and seasonal orders:
- Lag 1 spike in PACF → **p = 1**
- Lag 1 spike in ACF → **q = 1**
- Repeating spikes at multiples of 7 in both plots confirmed weekly seasonality → **seasonal period s = 7**

### Stage 5 — SARIMA Grid Search
Performed a grid search over candidate (p, d, q)(P, D, Q, 7) combinations, selecting the model with the lowest AIC.

**Selected model:** `SARIMA(1,0,1)(1,1,1,7)`  
**AIC:** 2429.680

### Stage 6 — Residual Diagnostics
Validated model residuals on four criteria:

| Test | Result | Status |
|---|---|---|
| Ljung-Box (autocorrelation) | p > 0.05 | ✅ Passed |
| Heteroskedasticity | p > 0.05 | ✅ Passed |
| Jarque-Bera (normality) | p < 0.05 | ⚠️ Mild non-normality |
| Residual plot | No pattern | ✅ |

The Jarque-Bera failure indicates slightly non-normal residuals. This is a known limitation but acceptable — SARIMA is reasonably robust to mild non-normality in the residuals. Confidence intervals remain valid under the Central Limit Theorem for large samples.

### Stage 7 — Train/Test Forecasting
Split: **300 training / 65 test** observations.

Retrained the model on the training set and generated out-of-sample forecasts for the 65 held-out days.

| Metric | Value |
|---|---|
| MAE | **5.57 births/day** |
| RMSE | **6.82 births/day** |

The mean birth count in this dataset is approximately 41 births/day, putting the MAE at ~13.5% of the mean — reasonable performance for a noisy biological count variable with no external regressors.

### Stage 8 — Confidence Interval Plot
Plotted the 65-step forecast with 95% confidence bands against the true test values.
- All 65 true observations fell within the 95% band.
- The band width stayed roughly constant across the 65-day horizon, confirming that the model has captured the dominant seasonal structure and is not losing stability over time.

---

## Visualizations

### ACF_PACF plots
![ACF PACF plots](images/acf_pacf_plots.png)

### Daily total female births
![Daily total female births](images/daily_total_female_births.png)

### Decomposition of daily births
![Decomposition of daily births](images/decomposition_of_daily_births.png)

### Real world evaluation
![Real world evaluation](images/real_world_evaluation.png)

### Residuals analysis
![Residuals analysis](images/residuals_analysis.png)

### SARIMA confidence intervals
![SARIMA confidence intervals](images/sarima_confidence_intervals.png)

---

## Key Results

| | Value |
|---|---|
| Model | SARIMA(1,0,1)(1,1,1,7) |
| AIC | 2429.680 |
| d (differencing) | 0 (stationary series) |
| Seasonal period | 7 days |
| MAE | 5.57 births/day |
| RMSE | 6.82 births/day |
| 95% CI coverage | 100% (65/65 test points) |

---

## Limitations

- **No external regressors:** The model uses only past birth counts. Adding features like day-of-week dummies, public holidays, or seasonal temperature could improve accuracy.
- **Mild residual non-normality:** Jarque-Bera failed. Confidence interval reliability is slightly reduced, though practically acceptable.
- **Single-year dataset:** 365 observations is sufficient for this analysis but limits generalizability. A multi-year dataset would allow testing of interannual trends.
- **Count data:** Birth counts are integers and non-negative. SARIMA assumes continuous Gaussian errors. A negative binomial or Poisson regression with seasonal components could be more theoretically appropriate.

---

## Project Structure
```
daily-birth/
│
├── images/
|   ├── acf_placf_plots.png
│   ├── daily_total_female_births.png
│   ├── decomposition_of_daily_births.png
│   ├── real_world_evaluation.png
│   ├── residuals_analysis.png
|   └── sarima_confidence_intervals.png
├── time_series_forecasting.ipynb
├── requirements.txt
└── README.md
```
---

## How to Run
1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Launch Jupyter Notebook: `jupyter notebook`
4. Open `notebooks/preprocessing.ipynb` first, then `notebooks/model_training.ipynb`

---

## Tools and Libraries

- Python 3.x
- `pandas`, `numpy`
- `matplotlib`, `statsmodels`
- `itertools` (grid search)

---

## Portfolio Context

This project is part of a structured data science portfolio built alongside an M.Sc. in Bioengineering. The time series methods practiced here — decomposition, stationarity testing, SARIMA modeling — directly apply to biological signal analysis and fermentation process monitoring in the bioengineering domain.

Previous projects: [GitHub profile →](https://github.com/Mesolongo)
