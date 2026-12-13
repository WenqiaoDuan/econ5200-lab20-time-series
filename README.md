# econ5200-lab20-time-series
# Time Series Diagnostics and Decomposition

## Objective

I aimed to understand time series data by separating trends and seasonal patterns, testing stationarity, and identifying structural changes in economic data.

## Methodology

- I applied a log transformation before STL decomposition to account for seasonal fluctuations that increase with the level of U.S. retail sales.
- I corrected the ADF and KPSS tests by including a constant and a time trend in both tests.
- I used MSTL to separate daily and weekly seasonal patterns in simulated hourly demand.
- I used a moving block bootstrap to estimate uncertainty around the trend of log GDP while preserving the dependence between neighbouring quarters.
- I used PELT to identify structural breaks in GDP growth and wrote a function to test the stationarity of each regime.
- I combined these functions into a reusable module, `decompose.py`.

## Key Findings

- After applying the log transformation, the ratio of the 2025 seasonal swing to the 2000 seasonal swing decreased from 2.18 to 0.90, showing that the seasonal pattern became more stable.
- Log GDP was non-stationary but became stationary after first differencing, indicating that it was I(1).
- MSTL successfully separated daily and weekly seasonal patterns, although some random noise was captured by the seasonal components.
- PELT identified structural breaks after 1983-10-01 and 2000-01-01. All three regimes were classified as stationary, but their means and standard deviations changed over time.
- I found that stationarity tests alone may not detect structural changes. Using historical data from different regimes may reduce forecasting accuracy.
