<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4A148C,50:6A1B9A,100:0288D1&height=180&section=header&text=Phase%202%3A%20Research%20Extension&fontSize=36&fontColor=ffffff&animation=fadeIn&fontAlignY=40&desc=Ahead-of-time%20soil%20moisture%20forecasting&descSize=18&descAlignY=62" alt="Phase 2 header" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=6A1B9A&center=true&vCenter=true&width=720&lines=Forecast+with+1+month+and+2+month+input+lag;Seasonal+anomaly+target;Hydrologic+history+features" alt="Typing animation" />

<br/>

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9.0-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Paper](https://img.shields.io/badge/Paper-6%20pages-B71C1C?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)

</div>

---

## What this code does

Phase 1 estimates soil moisture from data of the **same month**. That cannot work for a real forecast, because that data is not available yet.

Phase 2 fixes this. It forecasts soil moisture for month `t` using only older data, with two input lags:

- **Lag 1:** inputs up to month `t - 1`
- **Lag 2:** inputs up to month `t - 2`

It tests four Gradient Boosting variants and three baselines (Calendar Climatology, Persistence, and Ridge Regression). All features use data that is lagged by 1 or 2 months where needed.

> The same-month reproduction summary in the Phase 2 paper comes from the separate Phase 1 code. See [Phase 1](../phase1/README.md).

```mermaid
flowchart TD
    A[Monthly data up to cutoff] --> B{Choose lag}
    B -->|Lag 1| C[Inputs to month t-1]
    B -->|Lag 2| D[Inputs to month t-2]
    C --> E[Four boosting variants<br/>plus 3 baselines]
    D --> E
    E --> F[5 validation windows]
    F --> G[99-month holdout]
    G --> H[Block-bootstrap<br/>paired MAE intervals]
```

---

## Quick start

Open a terminal in this folder (`phase2`). Use Python 3.12. The notebook already has saved outputs, so you can also just open it and read.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=700 Phase_2_Research_Extension.ipynb
```

Running the notebook will:

1. Check the dataset checksum
2. Run all lag 1 and lag 2 experiments with seed `42`
3. Compute the block-bootstrap intervals
4. Rewrite all result files and figures

---

## The four boosting variants

We change Gradient Boosting in two ways. Settings stay fixed: 100 trees, max depth 3, learning rate 0.1.

| Variant | Target | Features |
| :--- | :--- | :--- |
| Direct + Recent | Soil moisture | Recent (21) |
| Direct + History | Soil moisture | History (29) |
| Anomaly + Recent | Gap from calendar-month mean | Recent (21) |
| **Anomaly + History** (proposed) | Gap from calendar-month mean | History (29) |

### Change 1: Seasonal anomaly target
The model predicts `y - c(m)`, where `c(m)` is the training average for calendar month `m`. After that, `c(m)` is added back to give the final forecast.

### Change 2: Hydrologic history features

| Feature Set | Size | Contents |
| :--- | :--- | :--- |
| **Recent** | 21 | 18 lagged predictors, latest soil moisture, `sin` and `cos` of the target calendar month |
| **History** | 29 | Recent set plus 1 and 2 month earlier soil moisture, and 3 and 6 month rolling totals of rainfall, climatic water deficit, and reference evapotranspiration |

### Baselines

| Baseline | Idea |
| :--- | :--- |
| Calendar Climatology | Predict the training average for that calendar month |
| Persistence | Use the latest available soil moisture |
| Ridge Regression | Penalty `1.0`, standardized 29 history features |

---

## Evaluation setup

| Item | Value |
| :--- | :--- |
| Lag 1 training months | 381 (from January 1983) |
| Lag 2 training months | 380 (from January 1983) |
| Validation | 5 expanding windows of 36 months |
| Holdout | 99 months (October 2014 to December 2022) |
| Extra metric | Dry-month MAE (months at or below the calendar-month 20th percentile) |
| Confidence intervals | 95% circular block bootstrap, 2,000 draws, 12-month blocks, on paired MAE differences |
| Random seed | 42 |

---

## Results at a glance

**1-month input lag**

| Region | Finding |
| :--- | :--- |
| Arid irrigated | Anomaly + History cut holdout RMSE by **3.1%** vs Direct + Recent (`0.02402` vs `0.02479` m3/m3). Ridge was lowest overall (`0.02258` m3/m3). |
| Rainfed | Anomaly + History had a higher RMSE than Direct + Recent (`0.02976` vs `0.02877` m3/m3). |
| Both regions | The 95% paired interval for the MAE difference included zero. |

**2-month input lag**

| Region | Finding |
| :--- | :--- |
| Rainfed | Paired MAE favored Anomaly + History over Direct + Recent (difference `-0.00290` m3/m3, 95% CI `-0.00534` to `-0.00041`). Ridge still had the lowest RMSE (`0.03180` m3/m3). |

**Across both lags:** the proposed model always beat Persistence in both regions, and beat Climatology in the rainfed region.

<div align="center">
  <img src="results/figures/phase2_hindcasts.png" alt="Hindcast comparison and paired intervals" width="85%"/>
  <br/>
  <img src="results/figures/soil_moisture_history.png" alt="Regional soil moisture from 1982 to 2022" width="85%"/>
</div>

---

## Research paper

- **Title:** *Monthly Soil Moisture Forecasting in Punjab With Seasonal Anomalies and Hydrologic History*
- **File:** [`Research Paper.pdf`](Research%20Paper.pdf)
- **Format:** 6-page IEEE conference-style paper

---

## Data and results files

The reconstruction uses [NASA FLDAS](https://doi.org/10.5067/5NHC22T9375G) and [TerraClimate v1.1](https://www.climatologylab.org/terraclimate.html).

| File | What it holds |
| :--- | :--- |
| `data/punjab_soil_moisture_monthly_1982_2022.csv` | 984-row monthly dataset |
| `data/punjab_soil_moisture_sources.json` | Data sources, bands, and checksum |
| `results/phase2_metrics.csv` | Lag 1 and Lag 2 model metrics |
| `results/phase2_predictions.csv` | Holdout forecasts for all models and lags |
| `results/phase2_paired_intervals.csv` | 95% block-bootstrap paired MAE intervals |
| `results/validation_folds.csv` | Scores of the 5 validation windows |
| `results/run_information.json` | Environment, seed, and lag details |
| `results/figures/` | Hindcast and history plots |

---

## Common problems

| Problem | Fix |
| :--- | :--- |
| `py -3.12` not found | Install Python 3.12 and try again |
| Checksum error | Do not edit the CSV file in `data/` |
| Run takes long | Keep the timeout at 700 or higher |
| Wrong kernel in VS Code or Jupyter | Select the `.venv` Python 3.12 kernel |

---

<div align="center">

[Back to project root](../README.md) | [Go to Phase 1](../phase1/README.md)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0288D1,50:6A1B9A,100:4A148C&height=100&section=footer" alt="Footer wave" width="100%"/>

</div>