# Retail Sales Forecasting Using Machine Learning

## Project Overview

This project forecasts weekly retail sales using historical
Walmart store and department sales data.

The objective is to improve sequential one-week-ahead forecasts
compared with a naive previous-week-sales baseline.

## Dataset

Source: Walmart Recruiting - Store Sales Forecasting (Kaggle)

Files: train.csv, features.csv, stores.csv, test.csv

The historical training dataset contains 421,570 observations
from 45 stores, covering February 2010 to October 2012.

### Dataset Download and Setup

The datasets are available from the [Walmart Recruiting - Store Sales Forecasting competition on Kaggle](https://www.kaggle.com/competitions/walmart-recruiting-store-sales-forecasting/data).

To prepare the project:

1. Visit the Kaggle competition data page and sign in if required.
2. Review and accept the applicable competition rules and data terms.
3. Download the dataset files.
4. Extract the CSV files into the project's `data/` directory.

Expected folder structure:

```text
retail-sales-forecasting-ml/
├── data/
│   ├── train.csv
│   ├── features.csv
│   ├── stores.csv
│   └── test.csv
├── notebooks/
├── reports/
└── requirements.txt
```

**Note:** The original datasets are intentionally excluded from Git tracking. The reported model evaluation uses a chronological holdout from `train.csv`, not the competition's `test.csv`.

Run the notebook from the `notebooks/` directory so that its relative project paths resolve correctly.

## Methodology

1. Data loading, validation, and merging
2. Missing-value analysis and preprocessing
3. Calendar and cyclical feature engineering
4. Historical sales lag and rolling features
5. Chronological training, validation, and test splitting
6. Training and comparing regression models
7. Random Forest hyperparameter tuning
8. Final chronological test evaluation
9. Feature importance and error diagnostics

## Models Evaluated

- Naive baseline
- Linear Regression
- Ridge Regression
- Decision Tree Regression
- Random Forest Regression

## Selected Model

Random Forest Regressor

- n_estimators: 50
- max_depth: 18
- min_samples_leaf: 50
- min_samples_split: 20
- max_features: 0.7
- bootstrap: True
- random_state: 42

## Final Test Results

| Metric | Naive Baseline | Random Forest | Improvement |
|---|---:|---:|---:|
| MAE | 1,525.50 | 1,211.36 | 20.59% |
| RMSE | 3,444.10 | 2,662.65 | 22.69% |
| WMAE | 1,670.37 | 1,298.28 | 22.28% |

Results use 38,009 comparable test observations.

![Final Test Performance](reports/figures/final_test_performance.png)

## Feature Importance

The top impurity-based features were:

- Sales_Lag_1: 61.56%
- Sales_Lag_2: 16.94%
- Sales_Rolling_Mean_4: 16.67%

![Feature Importance](reports/figures/random_forest_feature_importance.png)

## Additional Diagnostics

### Holiday Performance

- Non-holiday MAE improvement: 19.92%
- Holiday MAE improvement: 26.17%

![Holiday Performance](reports/figures/holiday_vs_nonholiday_performance.png)

### Residual Analysis

Mean test residual: -126.70.
The model showed a modest overall overprediction tendency.

![Residual Diagnostics](reports/figures/random_forest_residual_diagnostics.png)

### Sales-Range Performance

Observations above 60K represented 5.24% of test records
but contributed 45.41% of total squared error.

![Sales-Range Performance](reports/figures/sales_range_performance.png)

### Permutation Importance

![Permutation Importance](reports/figures/random_forest_permutation_importance.png)

## Business Insights and Practical Implications

The final Random Forest model achieved a **22.28% reduction in Weighted Mean Absolute Error (WMAE)** compared with the naive baseline on the held-out test period.

This result suggests that machine learning can improve short-term weekly retail sales forecasting using historical store-department sales patterns.

### 1. Inventory Planning

More accurate weekly sales forecasts could help retailers estimate future product demand and make better inventory replenishment decisions.

This may help reduce the risk of stock shortages and excessive inventory, although these operational benefits have not been directly measured in this project.

### 2. Holiday and Seasonal Planning

The Random Forest model improved prediction accuracy over the baseline for both holiday and non-holiday observations.

These improvements suggest potential value for planning inventory and staffing around periods of changing customer demand.

### 3. Importance of Historical Sales

Previous-week sales contributed approximately **61.56%** of the Random Forest model's aggregated feature importance.

This indicates that recent historical sales patterns were especially useful for predictions in this model.

Feature importance reflects the model's predictive behavior and should not be interpreted as proof of causation.

### 4. High-Sales Forecasting Challenges

Observations with weekly sales above 60,000 represented approximately **5.24%** of the test data but contributed **45.41%** of total squared prediction error.

This indicates that exceptional high-sales observations remain challenging to predict accurately.

Future improvements could investigate additional seasonal features, alternative regression models, and strategies for handling unusual demand patterns.

### Business Conclusion

The results demonstrate that a time-aware machine learning approach can outperform a simple forecasting baseline on historical retail sales data.

The model could support short-term retail planning, but its operational value would require further validation using real business outcomes and more recent data.

## Limitations

- Sequential one-week-ahead forecasting is assumed.
- Actual historical sales must be available before prediction.
- Results do not represent a 13-week forecast made in advance.
- Missing historical features use median imputation.
- Historical sales features are correlated.
- Model tuning used one chronological validation period.
- High-sales observations contribute heavily to squared error.

## Installation

Create a Python virtual environment and install dependencies:

    pip install -r requirements.txt

Open notebooks/retail_sales_forecasting.ipynb in Jupyter or VS Code.

## Project Files

- data/: original datasets
- notebooks/: analysis notebook
- models/: saved Random Forest pipeline
- reports/figures/: visualizations
- requirements.txt: Python dependencies

## Tools

Python, Pandas, NumPy, Matplotlib, Scikit-learn,
Joblib, Jupyter Notebook, and VS Code.
