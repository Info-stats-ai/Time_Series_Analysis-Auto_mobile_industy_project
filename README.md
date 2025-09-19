## Time Series Analysis in Python — End-to-End Project

This repository is a complete, hands-on walkthrough of modern univariate time series analysis and forecasting in Python. It starts from core concepts and builds up to production-like forecasting workflows. You will explore AR, MA, ARMA, ARIMA, Auto-ARIMA, ARCH, and GARCH models, perform diagnostics, compare models, and generate out-of-sample forecasts. The project culminates in a real-world business case focusing on the automobile industry.

### What you will learn
- **Foundations**: Time series structure, indexing, resampling, missing values, and visualization.
- **Stationarity**: Why it matters, how to test (ADF), and how to achieve it (differencing, transformations).
- **Identification**: Reading ACF/PACF to guide AR/MA/ARMA/ARIMA model orders.
- **Modeling**: AR, MA, ARMA, ARIMA, and automatic order selection with Auto-ARIMA.
- **Volatility**: Modeling time-varying variance with ARCH and GARCH.
- **Diagnostics**: Residual analysis, Ljung–Box, Q–Q plots, normality and heteroskedasticity checks.
- **Forecasting**: Rolling-origin evaluation, forecast intervals, accuracy metrics (MAE, RMSE, MAPE).
- **Business Application**: Translating forecasts into insights and decisions in the automobile industry.

---

## Repository structure
Each notebook is self-contained. Run them in order for the smoothest learning curve.

- `Section 3 - Introduction to Time Series - Completed.ipynb`
  - Concepts of time series, components (trend, seasonality, residual), and basic plotting.
- `Section 4 - Creating a Time Series Object in Python - Completed.ipynb`
  - Creating `DatetimeIndex`, setting frequency, resampling/aggregation, handling missing data, and basic transformations.
- `Section 5 - Working with Time Series in Python - Template.ipynb`
  - Practical operations: slicing by date, shifting/lagging, rolling/statistical windows, seasonal decomposition. (Template to be completed.)
- `Section 8 - The MA Model - Completed.ipynb`
  - Moving Average models, intuition via shocks/noise, identifying `q` via ACF, fitting and diagnostics.
- `Section 9 - The ARMA Model - Completed.ipynb`
  - Combining AR and MA into ARMA for stationary series; identification with ACF/PACF; fit/diagnose.
- `Section 10 - The ARIMA Model - Completed.ipynb`
  - Differencing to achieve stationarity; selecting `(p, d, q)`; diagnostics; forecasting.
- `Section 11 - The ARCH Model - Completed.ipynb`
  - Modeling conditional heteroskedasticity; estimating ARCH; interpreting volatility dynamics.
- `Section 12 - The GARCH Model - Completed.ipynb`
  - Generalizing ARCH to GARCH; selecting `(p, q)` for volatility; fit and evaluate.
- `Section 13 - Auto ARIMA - Completed.ipynb`
  - Automated order selection with `pmdarima`; seasonal/nonseasonal search; model comparison.
- `Section 14 - Forecasting - Completed.ipynb`
  - End-to-end forecasting workflow: train/validation split, rolling-origin evaluation, forecast intervals, accuracy metrics.
- `Section 15 - Business Case - Completed.ipynb`
  - Application to the automobile industry: data prep, model selection, forecasting, scenario analysis, and business interpretation.

---

## Quickstart

### 1) Create and activate an environment
```bash
# Using venv
python3 -m venv .venv
source .venv/bin/activate

# Or using conda (optional)
conda create -n tsa python=3.11 -y
conda activate tsa
```

### 2) Install dependencies
```bash
pip install -U pip
pip install pandas numpy matplotlib seaborn statsmodels pmdarima arch scikit-learn jupyterlab
```

Optional (for nicer plots and notebooks):
```bash
pip install plotly ipywidgets
jupyter labextension install @jupyter-widgets/jupyterlab-manager  # if using classic JLab <4
```

### 3) Launch notebooks
```bash
jupyter lab
# or
jupyter notebook
```
Open the notebooks in order and run cells top-to-bottom.

---

## Data
- Many examples use built-in datasets (e.g., from `statsmodels`) to ensure reproducibility.
- If a notebook expects an external CSV or dataset:
  - Place it under a new `data/` directory at the project root.
  - Update any `read_csv` or file path variables near the top of the notebook.

Tip: Ensure the date column is parsed as dates and set as the index where appropriate.

---

## Models covered (conceptual overview)

- **AR(p)**: Autoregressive model; current value depends on its own lagged values.
  - Identification: PACF cuts off after lag `p` (often) and ACF tails off.
- **MA(q)**: Moving Average model; current value depends on lagged forecast errors.
  - Identification: ACF cuts off after lag `q` and PACF tails off.
- **ARMA(p, q)**: Combines AR and MA for stationary series.
  - Use after confirming stationarity (no unit root).
- **ARIMA(p, d, q)**: Adds differencing `d` to handle non-stationarity.
  - Typical flow: difference → inspect ACF/PACF → fit → diagnose.
- **Auto-ARIMA**: Uses information criteria (AIC/BIC) to automate order selection.
  - Good baseline and cross-check for manual identification.
- **ARCH(q)**: Models time-varying volatility as a function of past squared residuals.
  - Useful for financial/economic series with volatility clustering.
- **GARCH(p, q)**: Extends ARCH with lagged conditional variance terms.
  - Often more parsimonious and realistic for persistent volatility.

---

## Diagnostics and evaluation
- **Stationarity tests**: Augmented Dickey–Fuller (ADF) on levels and differences.
- **Residual diagnostics**: ACF/PACF of residuals, Ljung–Box test (remaining autocorrelation), Q–Q plots, normality checks.
- **Information criteria**: AIC, BIC for model selection and parsimony.
- **Forecast evaluation**: Train/validation split, rolling-origin evaluation, metrics (MAE, RMSE, MAPE), and prediction intervals.

---

## Forecasting workflow (recommended)
1. Visualize the series and inspect components.
2. Check stationarity; transform/difference until stationary.
3. Identify candidate orders via ACF/PACF (or run Auto-ARIMA as a baseline).
4. Fit multiple candidate models; compare AIC/BIC and diagnostics.
5. Validate via rolling-origin evaluation; select the model that balances accuracy and robustness.
6. Generate forecasts with intervals; communicate uncertainty clearly.
7. For heteroskedastic series, model volatility with GARCH-family models (if relevant to your objective).

---

## Business case: Automobile industry
- **Objective**: Forecast key KPIs (e.g., monthly vehicle sales/production) to inform inventory planning, pricing, and capacity decisions.
- **Approach**:
  - Clean and align time indices; treat missing months; handle outliers.
  - Assess and achieve stationarity; identify appropriate ARIMA-family models.
  - For volatile series (e.g., returns), fit ARCH/GARCH to capture conditional variance.
  - Evaluate competing models via rolling-origin and business-relevant error metrics.
  - Translate forecasts into actions: inventory buffers, procurement timing, and staffing.
- **Outcome**: A practical, traceable forecasting workflow with clear diagnostics and confidence intervals that business stakeholders can trust.

---

## Reproducibility tips
- Set seeds where relevant (NumPy/`random`) for transformations and CV splits.
- Record library versions (`pip freeze > requirements.txt`).
- Keep raw data immutable; write intermediate outputs to separate folders.

---

## Troubleshooting
- If `statsmodels` or `arch` import fails, upgrade/build tools:
  ```bash
  pip install --upgrade pip setuptools wheel
  pip install statsmodels arch
  ```
- On macOS with Apple Silicon, prefer Python 3.10+ and recent wheels.
- If `pmdarima` fails to install, try:
  ```bash
  pip install --upgrade cython numpy
  pip install pmdarima
  ```
- For plotting inside notebooks, ensure:
  ```python
  %matplotlib inline
  ```

---

## Contribution and license
- **Contributions**: Feel free to open issues or submit pull requests with improvements, fixes, or new examples.
- **License**: Specify your preferred license (e.g., MIT). If none is provided, treat this repository as “All rights reserved.”

---

## Git quickstart (for this repo)
```bash
# First-time setup
git add -A
git commit -m "Initial commit"
git branch -M main
git remote -v  # ensure origin points to your GitHub repo

git push -u origin main
```

Happy forecasting!
