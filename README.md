# Natural Gas Time Series Modeling & Risk Management Framework
**Author:** Mehrdad Heyrani  · Risk Manager, Quantitative Analyst, Energy Risk

This framework provides a  Python-based solution for analyzing natural gas price time series data.  using GARCH models and copulas. 

## Features

- **Data Loading & Cleaning:** Imports natural gas price data from an Excel file, handles missing values, and ensures data quality.
- **Log Returns & Descriptive Statistics:** Calculates logarithmic returns and provides detailed statistical summaries including mean, standard deviation, annualised volatility, skewness, kurtosis, VaR, and ES.
- **Stationarity Tests:** Performs Augmented Dickey-Fuller (ADF) and KPSS tests to check for stationarity of price levels and returns.
- **Basis Risk Analysis:** Computes and analyzes basis spreads (hub price minus Henry Hub price), including summary statistics and stress event identification.
- **AR(1)-GARCH(1,1) with Student-t Innovations:** Fits GARCH models to individual hub return series to capture conditional volatility and fat-tailed distributions, crucial for accurate risk assessment.
- **Probability Integral Transform (PIT):** Transforms GARCH standardized residuals into U[0,1] variates, essential inputs for copula modeling.
- **Bivariate Copula Fitting:** Fits various bivariate copula families (Gaussian, Student-t, Clayton, Gumbel, Frank, Joe, Rotated Gumbel) to pairs of PIT-transformed returns, using `pyvinecopulib` for robust estimation or a custom MLE fallback.
- **Bivariate Copula Contour Plots:** Visualizes empirical and fitted copula structures through density heatmaps, contour lines, and scatter plots.
- **R-Vine Copula (Multivariate Dependence):** Constructs a full R-Vine copula model using `pyvinecopulib` to capture complex multivariate dependence structures across all natural gas hubs.
- **Portfolio VaR (Copula-GARCH Monte Carlo):** Simulates correlated return scenarios using the fitted vine copula and historical marginals to calculate 1-day Value-at-Risk (VaR) and Expected Shortfall (ES) for standalone, basis-risk, and equal-weight portfolios.
- **Rolling VaR Backtest:** Conducts an expanding-window backtest of the GARCH(1,1)-t VaR forecasts against actual returns, employing Kupiec POF, Christoffersen Independence, and Basel Traffic Light tests.
- **Rolling Volatility & Regime Detection:** Analyzes rolling annualized volatility and identifies volatility regimes (normal vs. high volatility) for Henry Hub.
- **Correlation Heatmap & Basis Time-Series:** Visualizes return correlation matrices and historical basis spread dynamics with stress thresholds.
- **Final Summary:** Provides a clear overview of generated output files and key in-memory objects for further analysis.

## Installation

To run this framework, you need to install the necessary Python libraries. This can be done via pip:

```bash
!pip install arch pyvinecopulib openpyxl statsmodels scipy pandas numpy matplotlib seaborn scikit-learn tqdm
```

If `pyvinecopulib` is not available or fails to install, the framework includes fallback custom Maximum Likelihood Estimation (MLE) for bivariate copulas.


## A Few Output Results

```
  ── A. Per-Hub Standalone 1-Day VaR ──
  Hub                Last Px   Mean P&L    VaR 95%    VaR 99%     ES 95%
  ───────────────────────────────────────────────────────────────────
  Algonquin            3.460        +94    -15,364    -30,333    -24,315
  Chicago_CG           2.870        +38     -2,304     -5,301     -5,889
  Dom_North            2.775       +137     -3,036     -5,913     -6,208
  Dom_South            2.865       +136     -3,260     -5,434     -6,104
  Henry_Hub            3.350        +43     -2,665     -4,962     -5,159
  Waha                 1.265        +67     -4,459    -16,995    -12,555

  ── B. Basis-Risk 1-Day VaR (Long Hub, Short HH) ──
  Hub                Mean P&L    VaR 95%    VaR 99%     ES 95%
  ────────────────────────────────────────────────────
  Algonquin               +52    -12,398    -24,896    -19,769
  Chicago_CG               -4       -718     -1,699     -2,034
  Dom_North               +94     -1,009     -2,024     -2,309
  Dom_South               +93       -975     -1,872     -2,145
  Waha                    +24     -2,498    -10,022     -8,094

  ── C. Equal-Weight Portfolio (6 hubs) ──
  Total notional: $165,850
  Mean P&L : $+515
  VaR 95%  : $-29,137  (17.57% of notional)
  VaR 99%  : $-61,665  (37.18% of notional)
  ES  95%  : $-57,630
  ES  99%  : $-119,883
```

-   `contour_[hub]_vs_HH.pdf`: Bivariate copula contour plots for each hub pair against Henry Hub.
 <img src="BiCopula_1.png" alt="" width="1500" align="center"/>

-   `Portfolio_VaR_distribution.png`: Distribution of portfolio P&L and basis VaR comparison.
 <img src="CopulaGARCH_VaR.png" alt="" width="1500" align="center"/> 
-   `Rolling_volatility_regimes.png`: Rolling volatility and regime classification plots.
-   `Correlation_and_Basis.png`: Return correlation heatmap and basis time-series.
<img src="CopulaGARCH_Corr.png" alt="" width="1500" align="center"/> 



## Performance Notes

-   Cell 11 (Rolling VaR Backtest) is CPU-intensive. On a free Colab instance, expect the total runtime to be approximately 8–20 minutes.
-   For significant speed improvements (around 3x faster on GARCH fitting loops), consider using Colab Pro with a T4 GPU runtime (Runtime → Change runtime type).
