# Soil Moisture Prediction Using Machine Learning

This repository contains our two-phase machine learning semester project based on the research paper **"Enhancing Assimilated Soil Moisture Prediction from Environmental Data Using Advanced Machine Learning"** (Arshad et al., 2026, *Environmental Systems Research*).

- **Phase 1**: Reproduction and chronological evaluation of the base paper's same-month soil moisture estimation models using reconstructed public climate and land-surface datasets for Punjab, Pakistan.
- **Phase 2**: A research extension that converts the task into true ahead-of-time monthly soil moisture forecasting under strict input lag cutoffs, along with a 6-page conference-style research paper (`phase2/Research Paper.pdf`).

---

## Group Members

| Name | Roll Number | GitHub Profile |
| :--- | :--- | :--- |
| Abdul Azeem | 24i2013 | [AbdulAzeemHashmi](https://github.com/AbdulAzeemHashmi) |
| Abdul Rauf | 24i0060 | [abdul-rauf789](https://github.com/abdul-rauf789) |

## Base Paper Reference

- **Title**: Enhancing Assimilated Soil Moisture Prediction from Environmental Data Using Advanced Machine Learning
- **Journal**: Environmental Systems Research, Vol. 15, Article 5 (2026)
- **Link**: [https://link.springer.com/article/10.1186/s40068-025-00451-1](https://link.springer.com/article/10.1186/s40068-025-00451-1)

---

## Problem Details and Problem Statement

### Background
Surface soil moisture (0 to 10 cm depth) is critical for agricultural planning, irrigation scheduling, and drought monitoring. In Punjab, Pakistan, moisture behavior differs strongly between the **arid irrigated south** (low rainfall, heavy irrigation dependence) and the **rainfed north** (higher monsoon and winter rainfall).

### Research Gap in the Base Paper
The base paper estimates monthly soil moisture using environmental variables measured in the **same month**. While useful for filling gaps in historical records, same-month weather and surface flux measurements are not yet available when a farmer or water manager needs to issue a forecast ahead of time.

### Problem Statement
1. **Phase 1 (Reproduction)**: Can we reconstruct the base paper's regional monthly dataset from public sources and reproduce its comparison of Random Forest, Gradient Boosting, and Neural Network models across raw predictors and 2D/3D t-SNE embeddings under strict chronological validation?
2. **Phase 2 (Research Contribution)**: When predictions are restricted to observations available at an explicit forecast cutoff (1-month lag and 2-month lag), does modifying Gradient Boosting to predict **seasonal anomalies** (departures from the calendar-month mean) and adding **multi-month hydrologic history** (earlier soil moisture and 3- and 6-month rolling totals of rainfall, water deficit, and evapotranspiration) improve forecast accuracy compared to direct Gradient Boosting and standard baselines?

---

## Repository Structure

```text
soil-moisture-prediction-ml/
|-- README.md                                       # Complete project documentation
|-- phase1/
|   |-- Phase_1_Base_Paper.ipynb                    # Phase 1 notebook (base paper reproduction)
|   |-- README.md                                   # Phase 1 quick-start instructions
|   |-- requirements.txt                            # Phase 1 Python dependencies
|   |-- data/
|   |   |-- punjab_soil_moisture_monthly_1982_2022.csv   # 984-row regional monthly dataset
|   |   |-- punjab_soil_moisture_sources.json            # Data sources, bands, and checksum
|   |-- results/
|       |-- phase1_metrics.csv                      # Train, validation, and holdout metrics
|       |-- phase1_predictions.csv                  # Holdout predictions for all models
|       |-- published_comparison.csv                # Comparison against base paper R2 values
|       |-- validation_folds.csv                    # 5 expanding validation window scores
|       |-- run_information.json                    # Environment, seed, and predictor metadata
|       |-- figures/
|           |-- phase1_model_comparison.png         # Holdout RMSE across models and features
|           |-- soil_moisture_history.png           # Full 1982-2022 regional moisture series
|-- phase2/
|   |-- Phase_2_Research_Extension.ipynb            # Phase 2 notebook (forecasting extension)
|   |-- Research Paper.pdf                          # 6-page conference-style research paper
|   |-- README.md                                   # Phase 2 quick-start instructions
|   |-- requirements.txt                            # Phase 2 Python dependencies
|   |-- data/
|   |   |-- punjab_soil_moisture_monthly_1982_2022.csv   # 984-row regional monthly dataset
|   |   |-- punjab_soil_moisture_sources.json            # Data sources, bands, and checksum
|   |-- results/
|       |-- phase2_metrics.csv                      # Lag 1 and Lag 2 model performance metrics
|       |-- phase2_predictions.csv                  # Holdout forecasts for all models and lags
|       |-- phase2_paired_intervals.csv             # 95% block-bootstrap paired MAE intervals
|       |-- validation_folds.csv                    # 5 expanding validation window scores
|       |-- run_information.json                    # Environment, seed, and lag metadata
|       |-- figures/
|           |-- phase2_hindcasts.png                # Hindcast comparison and paired intervals
|           |-- soil_moisture_history.png           # Full 1982-2022 regional moisture series
```

---

## Dataset Description

Because the base paper's original merged table was not directly bundled, we reconstructed the monthly regional dataset from public NASA and Climatology Lab products for **January 1982 to December 2022** (492 months per region, **984 rows total**). Both notebooks verify the CSV integrity using SHA-256 checksum (`c57ef06411b1bbcc91df8d4eba7ea7314d986fb7f2fd2a3cb7a5d52d27f51628`).

### Study Regions (OCHA/WFP Pakistan 2022 District Boundaries)
- **Arid Irrigated (`arid_irrigated`)**: Bahawalpur, Bahawalnagar, and Rahim Yar Khan (mean annual rainfall: 162.3 mm; mean soil moisture: 0.1758 m3/m3).
- **Rainfed (`rainfed`)**: Attock, Chakwal, Jhelum, and Rawalpindi (mean annual rainfall: 803.6 mm; mean soil moisture: 0.2547 m3/m3).

### Target and Predictors
- **Target Variable**: `soil_moisture_0_10cm_m3_m3` (volumetric water content in the upper 10 cm of soil, from NASA FLDAS Noah Land Surface Model L4 Global Monthly at 0.1 degree resolution).
- **18 Environmental Predictors**:
  - **12 from NASA FLDAS**: `rainfall_mm`, `downward_longwave_radiation_w_m2`, `net_longwave_radiation_w_m2`, `surface_pressure_pa`, `relative_humidity_pct`, `soil_heat_flux_w_m2`, `latent_heat_net_flux_w_m2`, `surface_radiative_temperature_c`, `soil_temperature_0_10cm_c`, `air_temperature_c`, `wind_speed_m_s`, `downward_shortwave_radiation_w_m2`.
  - **6 from TerraClimate v1.1 (~4 km resolution)**: `climate_water_deficit_mm`, `reference_evapotranspiration_mm`, `minimum_temperature_c`, `maximum_temperature_c`, `vapor_pressure_kpa`, `vapor_pressure_deficit_kpa`.

---

## Tech Stack

- **Language**: Python 3.12 (tested on Python 3.12.10)
- **Data Processing**: `numpy==2.4.4`, `pandas==3.0.3`, `scipy==1.17.1`
- **Machine Learning**: `scikit-learn==1.9.0`, `threadpoolctl==3.6.0`
- **Dimensionality Reduction (Phase 1)**: `openTSNE==1.0.4`
- **Visualization**: `matplotlib==3.10.9`
- **Notebook Execution**: `nbformat==5.11.1`, `nbclient==0.11.0`, `ipykernel==7.4.0`, `nbconvert==7.17.2`

---

## Phase 1: Base Paper Implementation

### Methodology and Setup
- **File**: `phase1/Phase_1_Base_Paper.ipynb`
- **Task**: Same-month estimation of `soil_moisture_0_10cm_m3_m3` from the 18 contemporaneous environmental predictors, fitted separately for each region.
- **Models**:
  - **Random Forest**: 100 trees, maximum depth 10, square-root feature sampling.
  - **Gradient Boosting**: 100 trees, maximum depth 3, learning rate 0.1, squared-error loss.
  - **Neural Network**: Feed-forward MLP with 1 hidden layer of 64 ReLU units, Adam optimizer, batch size 32, 100 epochs (with standardized predictors and target).
  - **Calendar Climatology**: Baseline predicting the training calendar-month mean.
- **Feature Representations**: Raw 18 predictors, 2D t-SNE, and 3D t-SNE (fitted on standardized training data using PCA initialization and perplexity 30, then projected onto validation/holdout months at perplexity 5 using `openTSNE`).
- **Validation and Holdout**: 5 expanding 36-month validation windows (October 1999 to September 2014), followed by a final chronological holdout of 99 months (October 2014 to December 2022; 393 training months starting January 1982). Random seed fixed at `42`.

### Phase 1 Key Results (Holdout: Oct 2014 to Dec 2022)
In our chronological reconstruction, every model performed better with raw predictors than with 2D or 3D t-SNE embeddings. The Neural Network with raw predictors achieved the lowest validation and holdout RMSE in both regions:

| Region | Best Model | Representation | Holdout RMSE (m3/m3) | Holdout MAE (m3/m3) | Holdout R2 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Arid Irrigated | Neural Network | Raw predictors | 0.00544 | 0.00411 | 0.9752 |
| Arid Irrigated | Gradient Boosting | Raw predictors | 0.00846 | 0.00496 | 0.9401 |
| Rainfed | Neural Network | Raw predictors | 0.00872 | 0.00666 | 0.9571 |
| Rainfed | Gradient Boosting | Raw predictors | 0.01387 | 0.01078 | 0.8914 |

*(Note: Differences from the base paper's reported R2 values, such as 2D t-SNE improving Gradient Boosting in the published paper, reflect differences in district boundary polygons, TerraClimate v1.1 vs older CRU/JRA-55 releases, and our strict chronological t-SNE projection.)*

---

## Phase 2: Research Contribution and Conference Paper

### Research Paper
- **Title**: *Monthly Soil Moisture Forecasting in Punjab With Seasonal Anomalies and Hydrologic History*
- **File**: `phase2/Research Paper.pdf`
- **Format**: 6-page IEEE conference-style paper with Abstract, Introduction, Related Work, Study Regions and Data, Problem Formulation and Proposed Method, Experimental Setup, Results, Discussion, Limitations and Threats to Validity, Conclusion, and References.

### Proposed Method and Experimental Setup
- **File**: `phase2/Phase_2_Research_Extension.ipynb`
- **Task**: True ahead-of-time monthly soil moisture forecasting under two explicit input availability lags:
  - **1-month lag (`lag = 1`)**: Inputs available through month `t - 1` (381 training months starting January 1983).
  - **2-month lag (`lag = 2`)**: Inputs available through month `t - 2` (380 training months starting January 1983).
- **Two Extensions to Gradient Boosting** (tested separately and together, keeping 100 trees, max depth 3, learning rate 0.1):
  1. **Seasonal Anomaly Target**: Train Gradient Boosting to predict the departure `y - c(m)` from the training calendar-month mean `c(m)`, then add `c(m)` back to obtain the final forecast.
  2. **Hydrologic History Features**: Compare the **recent** 21-feature set (18 lagged predictors, latest soil moisture, and `sin`/`cos` of target calendar month) against the **history** 29-feature set (adding 1- and 2-month earlier soil moisture plus 3-month and 6-month rolling totals of rainfall, climatic water deficit, and reference evapotranspiration).
- **Baselines**: Calendar Climatology, Persistence (latest available soil moisture), and Ridge Regression (penalty `1.0`, standardized 29 history features).
- **Evaluation**: 5 expanding 36-month validation windows and the same 99-month holdout (October 2014 to December 2022), plus dry-month MAE (months at or below the calendar-month 20th percentile) and 95% circular block-bootstrap confidence intervals (2,000 draws, 12-month blocks) on paired MAE differences.

### Phase 2 Key Results (Holdout: Oct 2014 to Dec 2022)
- **1-Month Input Lag**:
  - In the **arid irrigated** region, anomaly boosting with history reduced holdout RMSE by **3.1%** compared to direct boosting with recent inputs (`0.02402` vs `0.02479` m3/m3). Ridge regression achieved the lowest holdout RMSE overall (`0.02258` m3/m3).
  - In the **rainfed** region, anomaly boosting with history increased holdout RMSE compared to direct boosting with recent inputs (`0.02976` vs `0.02877` m3/m3).
  - In both regions, the 95% paired block-bootstrap interval for MAE difference between the proposed model and direct recent boosting included zero.
- **2-Month Input Lag**:
  - In the **rainfed** region, the paired MAE comparison favored anomaly boosting with history over direct boosting with recent inputs (MAE difference `-0.00290` m3/m3, 95% CI `-0.00534` to `-0.00041`), although Ridge regression achieved the lowest holdout RMSE (`0.03180` m3/m3).
  - Across both lags, the proposed model consistently outperformed Persistence in both regions and outperformed Climatology in the rainfed region.

---

## Installation and How to Run

### Prerequisites
- Python 3.12 installed on your system
- Git (optional, for cloning the repository)

### 1. Clone the Repository
```powershell
git clone https://github.com/AbdulAzeemHashmi/soil-moisture-prediction-ml.git
cd soil-moisture-prediction-ml
```

### 2. Run Phase 1 (Base Paper Implementation)
Open a PowerShell terminal in the project root folder and run:

```powershell
cd phase1
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=700 Phase_1_Base_Paper.ipynb
```

Re-running the notebook verifies the dataset checksum, runs all models with seed `42`, and regenerates all CSVs and PNG figures in `phase1/results/`.

### 3. Run Phase 2 (Research Extension)
Open a PowerShell terminal in the project root folder and run:

```powershell
cd phase2
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=700 Phase_2_Research_Extension.ipynb
```

Re-running the notebook verifies the dataset checksum, runs all lag 1 and lag 2 experiments and block-bootstrap intervals with seed `42`, and regenerates all CSVs and PNG figures in `phase2/results/`.

### Running Interactively in Jupyter or VS Code
You can also open `phase1/Phase_1_Base_Paper.ipynb` or `phase2/Phase_2_Research_Extension.ipynb` directly in VS Code or Jupyter Notebook, select the `.venv` Python 3.12 kernel, and run all cells. Both notebooks already contain executed outputs for quick inspection.
