<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1B5E20,50:2E7D32,100:0288D1&height=220&section=header&text=Soil%20Moisture%20Prediction&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Machine%20Learning%20for%20Punjab%2C%20Pakistan&descSize=20&descAlignY=60" alt="Soil Moisture Prediction header" width="100%"/>

<a href="https://github.com/AbdulAzeemHashmi/soil-moisture-prediction-ml">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=2E7D32&center=true&vCenter=true&width=760&lines=Two-phase+machine+learning+semester+project;Phase+1%3A+Reproduce+the+base+paper;Phase+2%3A+Forecast+soil+moisture+ahead+of+time;Random+Forest+%7C+Gradient+Boosting+%7C+Neural+Network" alt="Typing animation" />
</a>

<br/>

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9.0-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-3.0.3-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-2.4.4-013243?style=for-the-badge&logo=numpy&logoColor=white)

![Phases](https://img.shields.io/badge/Phases-2-2E7D32?style=flat-square)
![Seed](https://img.shields.io/badge/Random%20Seed-42-0288D1?style=flat-square)
![Data](https://img.shields.io/badge/Dataset-984%20rows-6A1B9A?style=flat-square)
![Years](https://img.shields.io/badge/Years-1982%20to%202022-F9A825?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-success?style=flat-square)

</div>

---

## Table of Contents

1. [Project Summary](#project-summary)
2. [Group Members](#group-members)
3. [Base Paper](#base-paper)
4. [Problem and Research Gap](#problem-and-research-gap)
5. [Project Flow](#project-flow)
6. [Repository Structure](#repository-structure)
7. [Dataset](#dataset)
8. [Tech Stack](#tech-stack)
9. [Phase 1: Base Paper Reproduction](#phase-1-base-paper-reproduction)
10. [Phase 2: Research Extension](#phase-2-research-extension)
11. [Installation and How to Run](#installation-and-how-to-run)
12. [Reproducibility Checklist](#reproducibility-checklist)
13. [Quick Links](#quick-links)

---

## Project Summary

Soil moisture in the top 10 cm of the ground matters a lot for farming, irrigation planning, and drought watch. This project studies it for **Punjab, Pakistan** using machine learning.

The work has two phases:

| Phase | Goal | Main Output |
| :--- | :--- | :--- |
| **Phase 1** | Rebuild the base paper's same-month soil moisture estimation and test Random Forest, Gradient Boosting, and Neural Network models with raw data and t-SNE embeddings | `phase1/Phase_1_Base_Paper.ipynb` |
| **Phase 2** | Turn the task into real ahead-of-time forecasting using only older data (1 month and 2 month lag) | `phase2/Phase_2_Research_Extension.ipynb` and `phase2/Research Paper.pdf` |

---

## Group Members

| Name | Roll Number | GitHub Profile |
| :--- | :--- | :--- |
| Abdul Azeem | 24i2013 | [AbdulAzeemHashmi](https://github.com/AbdulAzeemHashmi) |
| Abdul Rauf | 24i0060 | [abdul-rauf789](https://github.com/abdul-rauf789) |

---

## Base Paper

> **Enhancing Assimilated Soil Moisture Prediction from Environmental Data Using Advanced Machine Learning**
> Arshad et al., 2026, *Environmental Systems Research*, Vol. 15, Article 5

[![Read the paper](https://img.shields.io/badge/Read%20the%20Paper-Springer-EF5B25?style=for-the-badge&logo=springer&logoColor=white)](https://link.springer.com/article/10.1186/s40068-025-00451-1)

---

## Problem and Research Gap

### Background
Surface soil moisture (0 to 10 cm depth) helps with crop planning, irrigation timing, and drought monitoring. Punjab has two very different zones:

| Zone | Climate | Water Source |
| :--- | :--- | :--- |
| **Arid irrigated south** | Very low rainfall | Heavy irrigation |
| **Rainfed north** | Higher monsoon and winter rainfall | Rain |

### Research Gap
The base paper estimates soil moisture using weather and surface data from the **same month**. This is good for filling gaps in old records. But it is not useful for a real forecast, because same-month data does not exist yet when a farmer or water manager needs to plan.

### Problem Statement
1. **Phase 1 (Reproduction):** Can we rebuild the base paper's regional monthly dataset from public sources, and reproduce its comparison of Random Forest, Gradient Boosting, and Neural Network models on raw predictors and on 2D and 3D t-SNE embeddings, using strict chronological validation?
2. **Phase 2 (Research Contribution):** When we only use data available at a clear forecast cutoff (1 month lag and 2 month lag), do these two changes make Gradient Boosting better?
   - Predict **seasonal anomalies** (the gap from the calendar-month average).
   - Add **multi-month hydrologic history** (earlier soil moisture, and 3 and 6 month rolling totals of rainfall, water deficit, and evapotranspiration).

---

## Project Flow

```mermaid
flowchart LR
    A[Public data<br/>NASA FLDAS and TerraClimate] --> B[Build monthly dataset<br/>984 rows]
    B --> C[Phase 1<br/>Same-month estimation]
    B --> D[Phase 2<br/>Ahead-of-time forecasting]
    C --> E[Compare RF, GB, NN<br/>Raw vs t-SNE]
    D --> F[Anomaly target<br/>plus history features]
    E --> G[Holdout test<br/>Oct 2014 to Dec 2022]
    F --> G
    G --> H[Results and<br/>Research Paper PDF]
```

### Why the data split is chronological

```mermaid
gantt
    title Time split used in both phases
    dateFormat YYYY-MM
    axisFormat %Y
    section Training
    Training months (from 1982)       :done, 1982-01, 2014-09
    section Validation
    5 expanding 36-month windows      :active, 1999-10, 2014-09
    section Holdout
    Final holdout (99 months)         :crit, 2014-10, 2022-12
```

No future data is ever used to predict the past.

---

## Repository Structure

<details open>
<summary><b>Click to open or close the folder tree</b></summary>

```text
soil-moisture-prediction-ml/
|-- README.md                                       # Complete project documentation
|-- phase1/
|   |-- Phase_1_Base_Paper.ipynb                    # Phase 1 notebook (base paper reproduction)
|   |-- README.md                                   # Phase 1 guide
|   |-- requirements.txt                            # Phase 1 Python packages
|   |-- data/
|   |   |-- punjab_soil_moisture_monthly_1982_2022.csv   # 984-row monthly dataset
|   |   |-- punjab_soil_moisture_sources.json            # Sources, bands, and checksum
|   |-- results/
|       |-- phase1_metrics.csv                      # Train, validation, and holdout metrics
|       |-- phase1_predictions.csv                  # Holdout predictions for all models
|       |-- published_comparison.csv                # Comparison with base paper R2 values
|       |-- validation_folds.csv                    # 5 expanding validation window scores
|       |-- run_information.json                    # Environment, seed, predictor details
|       |-- figures/
|           |-- phase1_model_comparison.png         # Holdout RMSE across models and features
|           |-- soil_moisture_history.png           # Full 1982 to 2022 moisture series
|-- phase2/
|   |-- Phase_2_Research_Extension.ipynb            # Phase 2 notebook (forecasting extension)
|   |-- Research Paper.pdf                          # 6-page conference-style paper
|   |-- README.md                                   # Phase 2 guide
|   |-- requirements.txt                            # Phase 2 Python packages
|   |-- data/
|   |   |-- punjab_soil_moisture_monthly_1982_2022.csv   # 984-row monthly dataset
|   |   |-- punjab_soil_moisture_sources.json            # Sources, bands, and checksum
|   |-- results/
|       |-- phase2_metrics.csv                      # Lag 1 and Lag 2 model metrics
|       |-- phase2_predictions.csv                  # Holdout forecasts for all models and lags
|       |-- phase2_paired_intervals.csv             # 95% block-bootstrap paired MAE intervals
|       |-- validation_folds.csv                    # 5 expanding validation window scores
|       |-- run_information.json                    # Environment, seed, lag details
|       |-- figures/
|           |-- phase2_hindcasts.png                # Hindcasts and paired intervals
|           |-- soil_moisture_history.png           # Full 1982 to 2022 moisture series
```

</details>

---

## Dataset

The base paper's merged table was not shared, so we rebuilt the monthly regional dataset from public **NASA** and **Climatology Lab** products.

| Item | Value |
| :--- | :--- |
| Time range | January 1982 to December 2022 |
| Months per region | 492 |
| Total rows | **984** |
| Integrity check | SHA-256 checksum, verified by both notebooks |

```text
c57ef06411b1bbcc91df8d4eba7ea7314d986fb7f2fd2a3cb7a5d52d27f51628
```

### Study Regions
Based on OCHA and WFP Pakistan 2022 district boundaries.

| Region | Districts | Mean Annual Rainfall | Mean Soil Moisture |
| :--- | :--- | :--- | :--- |
| **Arid Irrigated** (`arid_irrigated`) | Bahawalpur, Bahawalnagar, Rahim Yar Khan | 162.3 mm | 0.1758 m3/m3 |
| **Rainfed** (`rainfed`) | Attock, Chakwal, Jhelum, Rawalpindi | 803.6 mm | 0.2547 m3/m3 |

### Target and Predictors
**Target:** `soil_moisture_0_10cm_m3_m3` (water content in the top 10 cm of soil, from NASA FLDAS Noah Land Surface Model L4 Global Monthly, 0.1 degree resolution).

**18 environmental predictors:**

<details>
<summary><b>12 predictors from NASA FLDAS</b></summary>

- `rainfall_mm`
- `downward_longwave_radiation_w_m2`
- `net_longwave_radiation_w_m2`
- `surface_pressure_pa`
- `relative_humidity_pct`
- `soil_heat_flux_w_m2`
- `latent_heat_net_flux_w_m2`
- `surface_radiative_temperature_c`
- `soil_temperature_0_10cm_c`
- `air_temperature_c`
- `wind_speed_m_s`
- `downward_shortwave_radiation_w_m2`

</details>

<details>
<summary><b>6 predictors from TerraClimate v1.1 (about 4 km resolution)</b></summary>

- `climate_water_deficit_mm`
- `reference_evapotranspiration_mm`
- `minimum_temperature_c`
- `maximum_temperature_c`
- `vapor_pressure_kpa`
- `vapor_pressure_deficit_kpa`

</details>

### Soil moisture history (1982 to 2022)

<div align="center">
  <img src="phase2/results/figures/soil_moisture_history.png" alt="Regional soil moisture history from 1982 to 2022" width="85%"/>
</div>

---

## Tech Stack

<div align="center">

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit--learn"/>
<img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
<img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" alt="SciPy"/>
<br/>
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" alt="Matplotlib"/>
<img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
<img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS%20Code"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>

</div>

| Area | Packages |
| :--- | :--- |
| Language | Python 3.12 (tested on 3.12.10) |
| Data processing | `numpy==2.4.4`, `pandas==3.0.3`, `scipy==1.17.1` |
| Machine learning | `scikit-learn==1.9.0`, `threadpoolctl==3.6.0` |
| t-SNE (Phase 1) | `openTSNE==1.0.4` |
| Visualization | `matplotlib==3.10.9` |
| Notebook running | `nbformat==5.11.1`, `nbclient==0.11.0`, `ipykernel==7.4.0`, `nbconvert==7.17.2` |

---

## Phase 1: Base Paper Reproduction

![Phase](https://img.shields.io/badge/Phase-1-2E7D32?style=for-the-badge)
![Task](https://img.shields.io/badge/Task-Same--month%20estimation-0288D1?style=for-the-badge)

**File:** `phase1/Phase_1_Base_Paper.ipynb`

**Task:** Estimate `soil_moisture_0_10cm_m3_m3` from the 18 predictors of the same month. Each region is fitted separately.

### Models

| Model | Settings |
| :--- | :--- |
| **Random Forest** | 100 trees, max depth 10, square-root feature sampling |
| **Gradient Boosting** | 100 trees, max depth 3, learning rate 0.1, squared-error loss |
| **Neural Network** | MLP with 1 hidden layer of 64 ReLU units, Adam optimizer, batch size 32, 100 epochs, standardized predictors and target |
| **Calendar Climatology** | Baseline that predicts the training average for that calendar month |

### Feature Representations
- **Raw:** all 18 predictors
- **2D t-SNE**
- **3D t-SNE**

t-SNE is fitted on standardized training data (PCA initialization, perplexity 30). Validation and holdout months are then projected using perplexity 5 with `openTSNE`.

### Validation and Holdout
- 5 expanding validation windows of 36 months each (October 1999 to September 2014)
- Final chronological holdout of 99 months (October 2014 to December 2022)
- 393 training months starting January 1982
- Random seed: `42`

### Key Results (Holdout: Oct 2014 to Dec 2022)
Every model did better with raw predictors than with 2D or 3D t-SNE. The Neural Network with raw predictors had the lowest validation and holdout RMSE in both regions.

| Region | Best Model | Representation | Holdout RMSE (m3/m3) | Holdout MAE (m3/m3) | Holdout R2 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Arid Irrigated | Neural Network | Raw predictors | 0.00544 | 0.00411 | 0.9752 |
| Arid Irrigated | Gradient Boosting | Raw predictors | 0.00846 | 0.00496 | 0.9401 |
| Rainfed | Neural Network | Raw predictors | 0.00872 | 0.00666 | 0.9571 |
| Rainfed | Gradient Boosting | Raw predictors | 0.01387 | 0.01078 | 0.8914 |

<div align="center">
  <img src="phase1/results/figures/phase1_model_comparison.png" alt="Phase 1 holdout RMSE across models and features" width="85%"/>
</div>

> **Note:** Some results differ from the base paper. For example, the paper reports that 2D t-SNE improved Gradient Boosting. Our differences come from different district boundary polygons, TerraClimate v1.1 instead of older CRU and JRA-55 releases, and our strict chronological t-SNE projection.

---

## Phase 2: Research Extension

![Phase](https://img.shields.io/badge/Phase-2-6A1B9A?style=for-the-badge)
![Task](https://img.shields.io/badge/Task-Ahead--of--time%20forecasting-F9A825?style=for-the-badge)

### Research Paper
- **Title:** *Monthly Soil Moisture Forecasting in Punjab With Seasonal Anomalies and Hydrologic History*
- **File:** [`phase2/Research Paper.pdf`](phase2/Research%20Paper.pdf)
- **Format:** 6-page IEEE conference-style paper (Abstract, Introduction, Related Work, Study Regions and Data, Problem Formulation and Proposed Method, Experimental Setup, Results, Discussion, Limitations and Threats to Validity, Conclusion, References)

### The Forecasting Task
We forecast month `t` using only data that is available at a fixed cutoff.

```mermaid
flowchart LR
    subgraph Lag1[Lag 1]
        direction LR
        A1[Inputs up to month t-1] --> B1[Forecast month t]
    end
    subgraph Lag2[Lag 2]
        direction LR
        A2[Inputs up to month t-2] --> B2[Forecast month t]
    end
```

| Setting | Inputs available through | Training months |
| :--- | :--- | :--- |
| **Lag 1** (`lag = 1`) | month `t - 1` | 381 (from January 1983) |
| **Lag 2** (`lag = 2`) | month `t - 2` | 380 (from January 1983) |

### Two Extensions to Gradient Boosting
Both are tested alone and together. Settings stay the same: 100 trees, max depth 3, learning rate 0.1.

1. **Seasonal anomaly target.** Gradient Boosting predicts `y - c(m)`, the gap from the training calendar-month mean `c(m)`. Then `c(m)` is added back to get the final forecast.
2. **Hydrologic history features.**

| Feature Set | Size | Contents |
| :--- | :--- | :--- |
| **Recent** | 21 features | 18 lagged predictors, latest soil moisture, `sin` and `cos` of the target calendar month |
| **History** | 29 features | Recent set plus 1 and 2 month earlier soil moisture, and 3 and 6 month rolling totals of rainfall, climatic water deficit, and reference evapotranspiration |

### Baselines
- **Calendar Climatology**
- **Persistence** (uses the latest available soil moisture)
- **Ridge Regression** (penalty `1.0`, standardized 29 history features)

### Evaluation
- 5 expanding 36-month validation windows
- Same 99-month holdout (October 2014 to December 2022)
- Dry-month MAE (months at or below the calendar-month 20th percentile)
- 95% circular block-bootstrap intervals on paired MAE differences (2,000 draws, 12-month blocks)

### Key Results (Holdout: Oct 2014 to Dec 2022)

**1-month input lag**

| Region | Finding |
| :--- | :--- |
| **Arid irrigated** | Anomaly boosting with history cut holdout RMSE by **3.1%** compared with direct boosting on recent inputs (`0.02402` vs `0.02479` m3/m3). Ridge regression had the lowest RMSE overall (`0.02258` m3/m3). |
| **Rainfed** | Anomaly boosting with history had a higher RMSE than direct boosting on recent inputs (`0.02976` vs `0.02877` m3/m3). |
| **Both regions** | The 95% paired block-bootstrap interval for the MAE difference included zero. |

**2-month input lag**

| Region | Finding |
| :--- | :--- |
| **Rainfed** | Paired MAE favored anomaly boosting with history over direct boosting on recent inputs (difference `-0.00290` m3/m3, 95% CI `-0.00534` to `-0.00041`). Ridge regression still had the lowest RMSE (`0.03180` m3/m3). |

**Across both lags:** the proposed model always beat Persistence in both regions, and beat Climatology in the rainfed region.

<div align="center">
  <img src="phase2/results/figures/phase2_hindcasts.png" alt="Phase 2 hindcast comparison and paired intervals" width="85%"/>
</div>

---

## Installation and How to Run

### Prerequisites
- Python 3.12
- Git (optional, only for cloning)

### Step 1: Clone the repository
```powershell
git clone https://github.com/AbdulAzeemHashmi/soil-moisture-prediction-ml.git
cd soil-moisture-prediction-ml
```

### Step 2: Run Phase 1
```powershell
cd phase1
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=700 Phase_1_Base_Paper.ipynb
```
This checks the dataset checksum, trains all models with seed `42`, and rewrites all CSV files and figures in `phase1/results/`.

### Step 3: Run Phase 2
Go back to the project root first, then:
```powershell
cd phase2
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=700 Phase_2_Research_Extension.ipynb
```
This checks the dataset checksum, runs all lag 1 and lag 2 experiments and the block-bootstrap intervals with seed `42`, and rewrites all CSV files and figures in `phase2/results/`.

### Run in Jupyter or VS Code
Open `phase1/Phase_1_Base_Paper.ipynb` or `phase2/Phase_2_Research_Extension.ipynb`, pick the `.venv` Python 3.12 kernel, and run all cells. Both notebooks already include saved outputs, so you can read them without running anything.

---

## Reproducibility Checklist

| Item | Status |
| :--- | :--- |
| Fixed random seed (`42`) | Yes |
| Pinned package versions | Yes |
| Dataset checksum check | Yes |
| Time-ordered splits only (no leakage from the future) | Yes |
| Saved metrics, predictions, and figures | Yes |
| Executed notebook outputs included | Yes |

---

## Quick Links

| Link | Description |
| :--- | :--- |
| [Phase 1 guide](phase1/README.md) | How to run and read Phase 1 |
| [Phase 2 guide](phase2/README.md) | How to run and read Phase 2 |
| [Research Paper (PDF)](phase2/Research%20Paper.pdf) | 6-page conference-style paper |
| [Base paper](https://link.springer.com/article/10.1186/s40068-025-00451-1) | Original Springer article |
| [NASA FLDAS](https://doi.org/10.5067/5NHC22T9375G) | Source of the target and 12 predictors |
| [TerraClimate](https://www.climatologylab.org/terraclimate.html) | Source of 6 predictors |

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0288D1,50:2E7D32,100:1B5E20&height=120&section=footer" alt="Footer wave" width="100%"/>

</div>