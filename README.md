# Analysis of the Impact of Renewable Energy Sources on Power Grid Stability

> Bachelor's thesis project — Technical University of Košice, Faculty of Electrical Engineering and Informatics, 2026
> **Author:** Volodymyr Piatnytskyi | **Supervisor:** Ing. Erik Kajáti, PhD.

---

## Overview

This project quantitatively analyzes the impact of growing renewable energy source (RES) penetration on the stability of the power grid using machine learning and explainable AI. The study is based on real historical operational data from the **German power grid (2023)**, sourced via the official ENTSO-E Transparency Platform.

The core deliverable is an XGBoost regression model that predicts **system imbalance** (MW) — the real-time difference between total supply and demand — and interprets the influence of individual operational factors using the **LIME** (Local Interpretable Model-agnostic Explanations) method.

---

## Key Results

| Metric | Value |
|---|---|
| R² (coefficient of determination) | **0.9162** |
| MAE (mean absolute error) | **681.82 MW** |
| RMSE (root mean square error) | **916.47 MW** |

- The model explains **91.6%** of the variance in system imbalance.
- The most influential predictor is `Imbalance_lag_1h` — reflecting the physical inertia of the power system.
- The **rate of change of residual load** (`Forecast_Residual_Load_Ramp`) ranked 2nd, confirming that grid stability is threatened more by the *speed* of RES fluctuation than by its absolute volume.
- Solar forecasts proved more informative than wind forecasts, consistent with the sharper daily ramp profile of photovoltaics.

---

## Project Structure

```
├── notebooks/
│   ├── 00-data-collection-API.ipynb        # ENTSO-E API data collection
│   ├── 01-data-preperation.ipynb           # Preprocessing & master dataset assembly
│   ├── 02-data-understanding-and-EDA.ipynb # Exploratory data analysis
│   ├── 03-feature-engineering.ipynb        # Feature engineering (17 features)
│   └── 04-modeling.ipynb                   # XGBoost training, evaluation & LIME
├── data/
│   ├── raw/                                # Raw CSV files from ENTSO-E
│   └── processed/                          # Cleaned datasets & final modeling input
└── README.md
```

---

## Data Sources

All data was collected via the **ENTSO-E Transparency Platform REST API** using the [`entsoe-py`](https://github.com/EnergieID/entsoe-py) Python client.

| Dataset | API Method | Resolution | Records |
|---|---|---|---|
| Actual generation by source | `query_generation()` | 15 min | 35 041 |
| Actual system load | `query_load()` | 15 min | 35 040 |
| RES & load forecasts | `query_wind_and_solar_forecast()` / `query_load_forecast()` | 15 min | 35 040 |
| Cross-border physical flows | `query_crossborder_flows()` | 15 min | 35 040 |

**Geographic scope:** Germany (DE), calendar year 2023  
**Neighboring countries included:** DK, NL, PL, AT, CH, CZ, FR, BE, NO, SE

---

## Methodology

### Target Variable
System imbalance is defined as:

```
Imbalance(t) = (Generation(t) + Import(t)) − (Export(t) + Load(t))
```

A positive value indicates a generation surplus; negative indicates a deficit.

### Feature Engineering (4 groups)

1. **Forecast errors** — deviations between predicted and actual load, wind, and solar output; aggregated net forecast error.
2. **Residual load features** — forecasted residual load, its rate of change (ramp), total RES forecast, and expected RES penetration ratio.
3. **Autoregressive features** — imbalance lags at 1h, 2h, and 24h; 3-hour rolling mean and standard deviation (computed with `shift(1)` to prevent data leakage).
4. **Cyclic time features** — sine/cosine encoding of hour and month; day of week.

### Model: XGBoost Regressor

Hyperparameters were tuned using `GridSearchCV` with 5-fold cross-validation:

| Parameter | Search Space | Selected Value |
|---|---|---|
| `n_estimators` | 300, 500, 800 | 500 |
| `learning_rate` | 0.01, 0.05, 0.1 | 0.05 |
| `max_depth` | 4, 5, 6 | 5 |
| `subsample` | 0.8, 0.9 | 0.8 |
| `colsample_bytree` | 0.8, 0.9 | 0.8 |

The dataset was split **chronologically (80/20)** with `shuffle=False` to respect time-series structure.

### Explainability: LIME

Three critical operational scenarios were analyzed with LIME (10 most influential features per scenario):
- **Scenario 1:** Hour with maximum forecasted RES output (65 775 MW)
- **Scenario 2:** Hour with maximum residual load ramp-rate (13 250 MW/h)
- **Scenario 3:** Hour with maximum system load (73 298 MW — February 1, 2023, 10:00)

---

## Setup & Installation

### Prerequisites
- Python 3.10+
- VS Code with Jupyter extension (or any Jupyter-compatible environment)

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv

# macOS / Linux
source venv/bin/activate

# Windows (PowerShell)
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install --upgrade pip
pip install ipykernel notebook pandas entsoe-py xgboost scikit-learn lime matplotlib seaborn numpy
```

### 4. Configure the ENTSO-E API key

In `00-data-collection-API.ipynb`, replace the placeholder with your own key:

```python
API_KEY = 'your-api-key-here'
```

You can obtain a free API key by registering at [transparency.entsoe.eu](https://transparency.entsoe.eu/).

### 5. Run the notebooks in order

```
00 → 01 → 02 → 03 → 04
```

> **Note:** If you already have the raw data, you can skip notebook `00` and start from `01`.

---

## Main Findings

- Germany was a **net electricity exporter** throughout 2023 (mean imbalance: +2 398 MW), with a strongly right-skewed distribution — large surpluses are common; large deficits are rare and regulated.
- **January** was the only month with a negative median imbalance (~−500 MW), driven by low solar output and high winter consumption.
- **April–May** showed the highest surplus outliers (up to 13 000 MW), coinciding with episodes of extreme RES generation at low demand.
- Grid stability is **not primarily threatened by the volume of renewable generation**, but by the **speed of its change** — a key operational insight for TSO flexibility planning.
- Maximum grid load (73 298 MW) was paradoxically accompanied by near-zero imbalance (357 MW), demonstrating that multi-factor compensation is essential to stability assessment.

---

## Technologies Used

- **Python 3.11**
- `entsoe-py` — ENTSO-E API client
- `pandas`, `numpy` — data processing
- `xgboost` — gradient boosted tree model
- `scikit-learn` — model evaluation & hyperparameter tuning
- `lime` — local model interpretability
- `matplotlib`, `seaborn` — visualization
- Jupyter Notebooks

---

## References

1. Hatziargyriou et al. — *Definition and Classification of Power System Stability – Revisited Extended*, IEEE Trans. Power Systems, 2021.
2. Chen & Guestrin — *XGBoost: A Scalable Tree Boosting System*, KDD 2016.
3. Ribeiro, Singh & Guestrin — *"Why Should I Trust You?": Explaining the Predictions of Any Classifier*, KDD 2016.
4. ENTSO-E Transparency Platform — https://transparency.entsoe.eu/
5. Ruggles & Caldeira — *Wind and solar generation may reduce the inter-annual variability of peak residual load*, Applied Energy, 2022.

---

## License

This project was developed as part of a bachelor's thesis at the Technical University of Košice. For academic and educational use.