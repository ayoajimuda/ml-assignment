# Predicting the next-day gold ETF price

CMP6202 Artificial Intelligence and Machine Learning Project, individual report (2026–27).

This repository holds the code and data behind the report. It predicts the next trading day's closing price of a gold ETF from market, currency and US economic data. Six regression algorithms (linear, polynomial, Ridge, Lasso, KNN and random forest) are compared with a naive "tomorrow = today" baseline.

## Contents

| File | Description |
|---|---|
| `gold_price.ipynb` | The complete analysis: cleaning, EDA (RQ1–RQ6), modelling, evaluation, improvements and walk-forward validation. Section numbers match the report. |
| `datasets/financial_regression.csv` | The raw dataset: *Gold Price Regression* by franciscogcc on Kaggle (https://www.kaggle.com/datasets/franciscogcc/financial-data). |
| `requirements.txt` | Python packages needed to run the notebook. |

## How to run

1. Install Python 3.11 or later, then the packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Keep the folder layout below. The notebook reads the data from `../datasets/financial_regression.csv`, relative to the notebook, so put the notebook in a `notebooks/` folder next to `datasets/`:
   ```
   repo/
   ├── datasets/financial_regression.csv
   └── notebooks/gold_price.ipynb
   ```
   Alternatively, change `DATA_PATH` in the second code cell.
3. Open the notebook in Jupyter and choose **Kernel → Restart & Run All**. A full run takes a few minutes, mostly for the random forest tuning and the walk-forward check.

All random steps use `RANDOM_STATE = 42`, so the results in the report can be reproduced exactly.

## Notebook structure

1. Dataset identification and 3.3 data cleaning (non-trading days removed, slow-moving indicators forward-filled, target created)
2. Exploratory data analysis on the training set only: train/validation/test split (70/15/15), univariate analysis, six research questions, multivariate analysis (VIF, rank correlations, interest-rate regimes)
4. Predictive modelling: naive and dummy baselines, then six algorithms tuned on the validation set
5. Evaluation: test-set scores, bootstrap confidence intervals against the baseline, 5-fold cross-validation, overfitting and residual analysis, change target, engineered features, walk-forward validation
6. Conclusion and summary of results
