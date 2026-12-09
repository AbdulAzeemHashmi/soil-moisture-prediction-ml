# Phase 1 code submission

This code reproduces the paper's same-month Random Forest, Gradient Boosting, and neural-network comparison with raw predictors and 2D/3D t-SNE. The final 99 months per region form the chronological holdout.

## Run independently

Open a terminal in this extracted folder. Use Python 3.12. The notebook already contains executed outputs.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=700 Phase_1_Base_Paper.ipynb
```

## Data and results

The data folder contains the 984-row Punjab CSV and its source record. The reconstruction uses [NASA FLDAS](https://doi.org/10.5067/5NHC22T9375G) and [TerraClimate v1.1](https://www.climatologylab.org/terraclimate.html). The notebook verifies the input checksum.

The results folder contains phase1_metrics.csv, phase1_predictions.csv, published_comparison.csv, validation_folds.csv, the run metadata, and the figures. Re-running the notebook regenerates these files using seed 42.
