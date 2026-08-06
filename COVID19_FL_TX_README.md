# COVID-19 Mortality Analysis: Florida vs. Texas

## Overview
This project analyzes the relationship between COVID-19 deaths, case counts, state, and seasonal variables across 200 observations from Florida and Texas. It began as a course project built in Excel and was rebuilt from the ground up in Python as an independent portfolio piece, with a deliberate focus on statistical rigor rather than a simple demonstration of the technique.

The analysis is framed as an **explanatory** regression model, not a predictive one — the goal is to understand relationships in the historical data, not to forecast future case counts or deaths.

## Methodology
- **Model**: Multiple linear regression (Python, `statsmodels`)
- **Multicollinearity check**: Variance Inflation Factor (VIF) diagnostics on case counts, state, and seasonal variables
- **Standard errors**: HAC-robust (heteroskedasticity- and autocorrelation-consistent, Newey-West with 4 lags) standard errors, used because the data has a time-series structure
- **Validation**: Chronological 80/20 holdout rather than a random split — randomly shuffling pandemic data across time would leak future information into the training set in a way a real deployment never would have access to
- **Variables**: `Season` (0 = spring/summer, 1 = fall/winter), `dummy_var` (0 = FL, 1 = TX)

## Key Results
- In-sample R²: **0.996**
- Holdout R²: **0.68**

That gap is the most important finding in this project. A model that fits its training window almost perfectly can still generalize poorly to a different time period — the point of the chronological holdout was to surface that honestly. The holdout R² of 0.68 shows the fitted relationships retain some out-of-sample explanatory value, though performance may still partly reflect the shared upward trend in the cumulative variables; it's a useful single-split result, not a definitive measure of predictive performance from repeated or rolling validation.

## Diagnostic Findings
Two classical OLS assumptions are violated in this specification, and both are surfaced and discussed directly in the notebook rather than glossed over:

- **Autocorrelation** (Durbin-Watson = 0.489): residuals are strongly autocorrelated, since cumulative case/death totals trend upward together over time. This is quantified with HAC-robust standard errors, and — as a rough AR(1)-based illustration, not a formal estimate — the degree of autocorrelation implies something on the order of 28 independent observations' worth of information rather than 200.
- **Non-normality** (Omnibus = 11.727, p = 0.003; Jarque-Bera p = 0.039): residuals are not normally distributed. This doesn't undermine the HAC-robust inference used above (HAC doesn't require normal residuals), but it's a second honest limitation of this specification.

## Repository Contents
- `COVID19_FL_TX_Multiple_Regression_FINAL.ipynb` — full analysis notebook: data cleaning, feature engineering, exploratory data analysis, regression modeling, diagnostics, and visualization
- `FL_Vs_TX_withSeason_Qarters_Multiregression.xlsx` — original source data (the `MRData` sheet contains the raw 200-observation dataset used in the notebook), included so the analysis is directly reproducible without re-querying CDC's published datasets

## Background
Originally a graduate coursework project completed as part of statistics coursework at Golden Gate University; converted and extended independently afterward as a demonstration of applied regression methodology.
