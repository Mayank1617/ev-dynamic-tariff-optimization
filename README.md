# Agentic AI-Based Dynamic Tariff Optimization for EV Charging Networks

Open Project 2026 — Society of Business

An end-to-end pipeline that ingests EV charging data, predicts demand, sets
dynamic tariffs, and monitors the system. All logic lives in a single notebook:
`EV_Tariff_Optimization_Notebook.ipynb`.

## Pipeline Overview

The notebook runs in 5 phases (top to bottom):

1. **Phase 1 — Data Preprocessing & Feature Engineering**: cleans the ACN
   session data and the UrbanEV interval data, engineers lag/rolling features.
2. **Phase 2 — Exploratory Data Analysis**: generates 7 analysis figures.
3. **Phase 3 — Demand Prediction Agent**: trains Gradient Boosting / XGBoost /
   LightGBM models to predict station utilization and congestion.
4. **Phase 4 — Tariff Pricing Agent**: converts demand forecasts into dynamic
   tariffs (surge when utilization > 80%, discount when < 30%).
5. **Phase 5 — Monitoring & Learning Agent**: tracks accuracy/drift and scores
   stations.

## Repository Structure

```
.
├── README.md
├── environment.yml                       # conda environment (recommended)
├── requirements.txt                      # pip alternative
├── EV_Tariff_Optimization_Notebook.ipynb # all pipeline code (5 phases)
├── docs/
│   ├── ProblemStatement.pdf              # OP'26 case prompt
│   └── EV_Dynamic_Tariff_Presentation.pptx
├── data/                                 # raw datasets (not committed — see data/README.md)
│   └── README.md
└── outputs/                              # generated results, figures, models
```

## Prerequisites

- macOS (or Linux) with **Anaconda or Miniconda** installed
- ~2 GB free disk space
- The raw data files placed in `data/` — see [`data/README.md`](data/README.md)
  for the download sources and the list of expected files.

## Setup

### 1. Create the Python environment

A dedicated conda environment keeps dependencies isolated and reproducible.
From the repository root:

```bash
conda env create -f environment.yml
```

(Or build it manually:)

```bash
conda create -y -n evtariff python=3.11
conda install -y -n evtariff -c conda-forge \
    "numpy<2" "pandas=2.2" "scikit-learn=1.4" \
    xgboost lightgbm matplotlib seaborn openpyxl \
    jupyter nbconvert ipykernel
```

> **Note:** Install `lightgbm` via **conda-forge**, not `pip install lightgbm`.
> Pip compiles it from source and fails on macOS without the OpenMP library
> (`libomp`). The conda-forge build ships a prebuilt binary that just works.

### 2. Add the data

Download the datasets (see [`data/README.md`](data/README.md)) and place the
files in `data/`. Paths in the notebook are **relative** (`data/` for inputs,
`outputs/` for results), so no path editing is needed — just launch Jupyter
from the repository root.

## Running the Pipeline

### Option A — Run everything at once (headless)

```bash
conda run -n evtariff jupyter nbconvert --to notebook --execute \
    --inplace --ExecutePreprocessor.timeout=1800 \
    EV_Tariff_Optimization_Notebook.ipynb
```

This executes all 5 phases in order and saves the outputs (both into the
notebook itself and as files in `outputs/`). Takes a few minutes.

### Option B — Run interactively

```bash
conda run -n evtariff jupyter lab
```

Then open `EV_Tariff_Optimization_Notebook.ipynb` and run the cells top to
bottom (the phases are sequential — each depends on files written by the
previous one).

## Outputs

All results land in `outputs/`:

**Processed data**
- `acn_processed.csv` — cleaned ACN sessions
- `urban_processed.csv.gz` — processed UrbanEV data (gzip-compressed)
- `urban_ml_ready.csv.gz` — UrbanEV data with ML features (gzip-compressed)
- `station_info.csv` — station metadata

**Figures (EDA + agents)**
- `fig1_acn_temporal.png` … `fig7_30day_trend.png` — exploratory analysis
- `fig8_demand_agent.png` — demand model performance
- `fig9_tariff_agent.png` — tariff pricing results
- `fig10_monitoring_agent.png` — monitoring dashboard

**Model artifacts & results**
- `best_reg_model.pkl`, `congestion_clf.pkl` — trained models
- `demand_model_comparison.csv`, `feature_importance.csv`
- `demand_predictions.csv` — per-interval demand forecasts
- `dynamic_tariffs.csv` — computed dynamic tariffs
- `station_scores.csv`, `station_tariff_summary.csv`
- `evaluation_metrics.csv`, `monitoring_daily_metrics.csv`

> The two large UrbanEV files are saved as `.csv.gz` to save disk space.
> pandas reads them transparently — no extra steps needed. To read one manually:
> `pd.read_csv('outputs/urban_ml_ready.csv.gz')`.

## Notes & Assumptions

- **Baseline tariff:** ₹15/kWh
- **Time periods:** Peak 7–10am & 5–9pm · Shoulder 10am–5pm · Off-peak 9pm–7am
- **Surge/discount:** surge when utilization > 80%, discount when < 30%,
  capped at 0.6x–2.0x
- Sessions longer than 48 hours are excluded as anomalous
- UrbanEV prices are in CNY/kWh (Shenzhen dataset)
```