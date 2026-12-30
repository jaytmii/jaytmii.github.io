---
layout: ../../layouts/Project.astro
title: py2adobe_forecasting
summary: A python package specifically used to forecast multiple adobe tools consumption of contract credits as well as expected row consumption
type: Professional
order: 3
---

## Problem

There was no unified forecasting tool across the Adobe suite of tools nor a method for forecasting high volume consumption days

## Approach

The approach here was to programmatically link sniffed and official API endpoints to provide a tested data pipe straight to a proofed set of statistically valid forecasting models

## My role

Creator and sole developer. I was asked to forecast Adobe contract usage and identify likely peak days from historical data, and I designed, built and validated the package myself.

## Quality

Each model selected was tested with multiple statistical tests to assure proper model fit and statistical rigour. After Exploratory Data Analysis and transformations were completed validation of best model pick was completed. The following tests, statistical techniques, and tools were used.

# Tools and Techniques Used:
* Logarithmic Transformation
* Exogenous Variables
* Holiday Uplift Modeling
* Residual Modeling
* Mincer-Zarnowitz Calibration
* Weekly Calibration
* Bootstrapping
* Forecast Band Scaling

# Model Validation Checks:
* Stationarity
* Collinearity
* Ljung-Box
* Mincer-Zarnowitz

### Models and accuracy

Each forecast uses the model that fit its data best: SARIMAX, SARIMAX with residual modeling, seasonal naive, or random walk with drift.

Across the five forecasts with measured error, the median MAPE was about 12%, ranging from 6% to 24%.

Where a simple model performed as well as a complex one (or better), I used the simple one
## Outcome

This package is still used to provide peak day estimates as well as expected contract numbers on demand.