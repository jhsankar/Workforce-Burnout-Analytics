# Workforce-Burnout-Analytics
Identifying workplace burnout, examining key drivers through exploratory data analysis, predictive analysis, and predictive optimization.

## Overview
This project analyzes employee burnout using a combination of exploratory data analysis, predictive modeling, and prescriptive optimization. The goal is to (1) identify key drivers of burnout, (2) predict burnout risk (Burn Rate), and (3) propose actionable, resource-constrained recommendations to reduce burnout.

## Data
- Source: Public employee burnout dataset
- Target: **Burn Rate** (continuous, 0–1)
- Key predictors: Mental Fatigue Score, Resource Allocation, Designation, WFH Setup Available, Gender, Company Type, and Date-of-Joining features (join_month/join_day)

> Note: Raw data files are not included in this repository. To reproduce results, download the dataset and place `train.csv` and `test.csv` in a local `data/` folder.

## Methods
### Exploratory Data Analysis (EDA)
- Summary statistics for target and key features
- Correlation and relationship plots (fatigue/workload vs burnout)
- Multicollinearity check via correlation heatmap

### Predictive Modeling
- Preprocessing: column cleanup, binary encoding, date feature extraction, median imputation
- Models evaluated (5-fold CV): Ridge (baseline), Random Forest, Histogram Gradient Boosting (selected)
- Best model: Histogram Gradient Boosting (lowest MAE; highest R²)

### Model Interpretation
- Permutation importance is used to rank feature drivers
- Mental Fatigue Score and Resource Allocation emerge as the dominant predictors

### Prescriptive Component (Optimization)
- Uses burnout segmentation (k-means clusters) to inform a resource reallocation strategy
- Objective: reduce burnout in the highest-risk group under feasibility constraints

## How to Run
1. Download the dataset and save `train.csv` and `test.csv` into `data/.`
2. Open the notebook in `notebooks/.`
3. Run cells top-to-bottom to reproduce results and generate predictions

## Outputs
- Cross-validated model performance (MAE, RMSE, R²)
- Feature importance ranking (permutation importance)
- Test predictions CSV (if generated in notebook)

## Limitations
- Burn Rate is a proxy for burnout and may not represent a clinical diagnosis
- Snapshot data limits causal interpretation (reverse causality possible)
- Generalizability depends on organizational context and available features
