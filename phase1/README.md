<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1B5E20,100:2E7D32&height=180&section=header&text=Phase%201%3A%20Base%20Paper%20Reproduction&fontSize=34&fontColor=ffffff&animation=fadeIn&fontAlignY=40&desc=Same-month%20soil%20moisture%20estimation&descSize=18&descAlignY=62" alt="Phase 1 header" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=2E7D32&center=true&vCenter=true&width=700&lines=Random+Forest+vs+Gradient+Boosting+vs+Neural+Network;Raw+predictors+vs+2D+and+3D+t-SNE;Strict+chronological+holdout" alt="Typing animation" />

<br/>

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9.0-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Seed](https://img.shields.io/badge/Seed-42-0288D1?style=for-the-badge)

</div>

---

## What this code does

This folder reproduces the base paper's **same-month** comparison of three models:

- Random Forest
- Gradient Boosting
- Neural Network

Each model is tested on **raw predictors**, **2D t-SNE**, and **3D t-SNE**. A simple calendar climatology model is used as a baseline.

The final **99 months** of each region (October 2014 to December 2022) are kept as a chronological holdout. The models never see these months during training.

```mermaid
flowchart LR
    A[984-row Punjab dataset] --> B[Checksum check]
    B --> C[Split by time]
    C --> D[Raw 18 predictors]
    C --> E[2D t-SNE]
    C --> F[3D t-SNE]
    D --> G[RF, GB, NN]
    E --> G
    F --> G
    G --> H[Validation folds]
    H --> I[99-month holdout]
    I --> J[Metrics, predictions, figures]
```

---

## Quick start

Open a terminal in this folder (`phase1`). Use Python 3.12. The notebook already has saved outputs, so you can also just open it and read.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=700 Phase_1_Base_Paper.ipynb
```

Running the notebook will:

1. Check the dataset checksum
2. Train all models with seed `42`
3. Rewrite all result files and figures

Total timeout is set to 700 seconds per cell.

---

## Setup details

| Item | Value |
| :--- | :--- |
| Task | Estimate soil moisture (0 to 10 cm) from 18 predictors of the same month |
| Fitting | Separate model for each region |
| Validation | 5 expanding windows of 36 months (October 1999 to September 2014) |
| Holdout | 99 months (October 2014 to December 2022) |
| Training months | 393, starting January 1982 |
| Random seed | 42 |

### Models

| Model | Settings |
| :--- | :--- |
| Random Forest | 100 trees, max depth 10, square-root feature sampling |
| Gradient Boosting | 100 trees, max depth 3, learning rate 0.1, squared-error loss |
| Neural Network | 1 hidden layer, 64 ReLU units, Adam, batch size 32, 100 epochs, standardized inputs and target |
| Calendar Climatology | Predicts the training average for each calendar month |

### t-SNE settings
- Fitted on standardized training data
- PCA initialization and perplexity 30
- Validation and holdout months are projected with perplexity 5 using `openTSNE`

---

## Results at a glance

Raw predictors beat both t-SNE versions for every model. The Neural Network on raw predictors was best in both regions.

| Region | Best Model | Representation | Holdout RMSE (m3/m3) | Holdout MAE (m3/m3) | Holdout R2 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Arid Irrigated | Neural Network | Raw predictors | 0.00544 | 0.00411 | 0.9752 |
| Arid Irrigated | Gradient Boosting | Raw predictors | 0.00846 | 0.00496 | 0.9401 |
| Rainfed | Neural Network | Raw predictors | 0.00872 | 0.00666 | 0.9571 |
| Rainfed | Gradient Boosting | Raw predictors | 0.01387 | 0.01078 | 0.8914 |

<div align="center">
  <img src="results/figures/phase1_model_comparison.png" alt="Holdout RMSE across models and features" width="85%"/>
  <br/>
  <img src="results/figures/soil_moisture_history.png" alt="Regional soil moisture from 1982 to 2022" width="85%"/>
</div>

> **Why do some results differ from the paper?** Our district polygons are different, we use TerraClimate v1.1 instead of older CRU and JRA-55 releases, and we project t-SNE in a strict time order.

---

## Data and results files

The reconstruction uses [NASA FLDAS](https://doi.org/10.5067/5NHC22T9375G) and [TerraClimate v1.1](https://www.climatologylab.org/terraclimate.html).

| File | What it holds |
| :--- | :--- |
| `data/punjab_soil_moisture_monthly_1982_2022.csv` | 984-row monthly dataset |
| `data/punjab_soil_moisture_sources.json` | Data sources, bands, and checksum |
| `results/phase1_metrics.csv` | Train, validation, and holdout metrics |
| `results/phase1_predictions.csv` | Holdout predictions for all models |
| `results/published_comparison.csv` | Comparison with the paper's R2 values |
| `results/validation_folds.csv` | Scores of the 5 validation windows |
| `results/run_information.json` | Environment, seed, and predictor details |
| `results/figures/` | Model comparison and history plots |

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

[Back to project root](../README.md) | [Go to Phase 2](../phase2/README.md)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2E7D32,100:1B5E20&height=100&section=footer" alt="Footer wave" width="100%"/>

</div>