# Phase 2 code submission

This code tests one-month-ahead hindcasts with four boosting variants and the calendar-month, persistence, and Ridge baselines. Each feature uses one- or two-month-lagged data where applicable. The same-month reproduction summary in the Phase 2 paper comes from the separate Phase 1 code submission.

## Run independently

Open a terminal in this extracted folder. Use Python 3.12. The notebook already contains executed outputs.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=700 Phase_2_Research_Extension.ipynb
```

## Data and results

The data folder contains the 984-row Punjab CSV and its source record. The reconstruction uses [NASA FLDAS](https://doi.org/10.5067/5NHC22T9375G) and [TerraClimate v1.1](https://www.climatologylab.org/terraclimate.html). The notebook verifies the input checksum.

The results folder contains phase2_metrics.csv, phase2_predictions.csv, phase2_paired_intervals.csv, validation_folds.csv, the run metadata, and the figures. Re-running the notebook regenerates these files using seed 42.
