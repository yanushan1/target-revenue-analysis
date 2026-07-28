Target Corporation — Quarterly Revenue Analysis

A time-series regression model of Target Corporation's (TGT) quarterly revenue, built for AFM 244: Time-Series Regression. The notebook models revenue using a linear time trend plus two seasonal dummy variables that capture Target's holiday quarter, then forecasts future quarters and evaluates accuracy out-of-sample.

Prepared by: QuantFolio Solutions Prepared for: Chapman Wealth Management (evaluating an investment in TGT)

Overview

Target's quarterly revenue shows two clear patterns: a steady upward trend and a large repeating spike every fiscal Q4 (the quarter ending January 31, covering the November–January holiday season). This notebook quantifies both forces in a single transparent regression model and uses it to forecast the next four quarters.

The workflow follows the standard course sequence:

visualize → introduce time → introduce dummy variables → multiple regression → forecast

Data
Item	Detail
Source file	qSales_2024.csv
Company	Target Corporation (ticker TGT, gvkey 3813)
Target variable	saleq — quarterly revenue, in $ millions
Coverage	Fiscal quarters, 2001–2024 (93 quarters for TGT)
Key fields used	datadate, fqtr (fiscal quarter), saleq

The raw file contains many companies; the notebook filters to tic == 'TGT' before modeling.

Method

Feature engineering

time — a sequential counter (1, 2, 3, …), one per quarter, to measure the linear trend.
holiday_dv — a 0/1 dummy equal to 1 in every fiscal Q4 (holiday quarter), 0 otherwise. Captures the level jump in holiday revenue.
holiday_interaction — time × holiday_dv. Lets the holiday effect change over time, i.e. captures whether the holiday premium is growing as Target gets bigger.

Train/test split

The data is split 75% training / 25% testing, in chronological order (first 69 quarters train, last 24 test), so the model is evaluated on quarters it has never seen.

Models fit (OLS)

Baseline — saleq ~ time
Full model — saleq ~ time + holiday_dv + holiday_interaction
The Model
Revenue
=
9,470.64
+
134.90
×
time
+
4,006.81
×
holiday_dv
+
15.53
×
holiday_interaction
Revenue=9,470.64+134.90×time+4,006.81×holiday_dv+15.53×holiday_interaction
Term	Coefficient	Interpretation
const	9,470.64	Baseline revenue for a non-holiday quarter at the start of the series
time	+134.90	A normal quarter grows ~$135M per quarter
holiday_dv	+4,006.81	A holiday quarter starts ~$4.0B above a normal quarter
holiday_interaction	+15.53	The holiday premium widens ~$15.5M each quarter (holiday quarters grow faster)

Note: holiday_interaction is not statistically significant on its own (p ≈ 0.34), but the holiday level dummy (holiday_dv) is highly significant (p < 0.001).

Results
Metric	Baseline (time only)	Full model (time + 2 dummies)
R² (training)	0.589	0.896
Test MAPE (out-of-sample)	13.99%	12.01%

Adding the two seasonal dummies lifts R² from ~0.59 to ~0.90 and improves out-of-sample accuracy — the seasonal structure explains most of what the trend alone missed.

Forecast — next four quarters (80% prediction interval):

Quarter	Fiscal Qtr	Predicted revenue ($M)
t+1	Q1	22,151
t+2	Q2	22,286
t+3	Q3	22,421
t+4	Q4 (holiday)	28,069
Key Findings
Reliable, modelable growth. Non-holiday revenue climbs a steady ~$135M/quarter; the holiday quarter grows even faster (~$150M/quarter).
Concentrated holiday risk. ~$4B of quarterly revenue rides on a single holiday quarter, and that concentration is increasing — annual results are disproportionately sensitive to one selling season.
A structural break to watch. A purely linear trend under-predicts the most recent years (the 2020–2022 e-commerce / pandemic surge), so recent revenue has run ahead of the long-run trend. Open question: is that elevated level the new baseline, or does it partly revert?

Bottom line: Target's revenue is well described by a simple, transparent model — steady growth plus a large and growing holiday season. The predictability is attractive; the flip side is a heavy and rising dependence on the fourth-quarter holiday period.

How to Run
Place qSales_2024.csv in the notebook's working directory.
Open the notebook in Google Colab (or Jupyter).
Run cells top to bottom — the workflow is linear (explore → model → forecast).

Dependencies: pandas, numpy, statsmodels, matplotlib

python
import pandas as pd
import numpy as np
import statsmodels.api as sm
import matplotlib.pyplot as plt
Notebook Structure
Part 1 — Data Exploration: load data, parse dates, isolate TGT, plot revenue, confirm the Q4 seasonal pattern.
Part 2 — Model Development: build time and the two dummies, split train/test, fit the baseline and full models.
Part 3 — Analysis Output: out-of-sample forecast with prediction intervals, MAPE comparison, actual-vs-predicted plot, four-quarter forecast, and a summary memo.

Revenue figures (saleq) are in $ millions. All coefficients, fit statistics, and forecasts are reproducible from the notebook.
