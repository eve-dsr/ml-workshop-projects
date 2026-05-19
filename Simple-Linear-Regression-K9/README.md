# Simple Linear Regression

Models the linear relationship between Sales and Advertising expenditure for a dietary weight control product using the Ordinary Least Squares method.

## Overview

- **Dataset:** 36 months of Sales and Advertising data
- **Goal:** Predict Advertising spend from Sales figures
- **Method:** Simple Linear Regression (OLS)
- **Metrics:** RMSE and R² Score

## Results

| Metric | Value |
|---|---|
| RMSE | 11.2273 |
| R² Score (test) | 0.5789 |
| Training set score | 0.2861 |

The model shows **underfitting** (low training score), indicating the linear model is insufficient for this data — a polynomial regression would perform better.

## Fitted Equation

```
Advertising = 1.6051 × Sales − 11.1600
```

## Project Structure

```
Simple-Linear-Regression-K9/
├── SLRProject.ipynb    # Full analysis notebook
├── lm_regressor.pkl    # Saved trained model
└── dataset/
    └── SALES.csv       # Sales and Advertising dataset
```

## Requirements

```bash
pip install scikit-learn pandas numpy matplotlib jupyter
```

## Usage

```bash
cd Simple-Linear-Regression-K9
jupyter notebook SLRProject.ipynb
```

## Topics Covered

- Exploratory Data Analysis (EDA)
- Train/test split
- OLS linear regression
- Cost function and residuals
- RMSE and R² evaluation
- Overfitting vs underfitting analysis
- Model persistence with `joblib`

## Tech Stack

- **scikit-learn** — LinearRegression, train_test_split, metrics
- **pandas** — data loading and exploration
- **NumPy** — array operations
- **matplotlib** — scatter plot and regression line visualization
- **joblib** — model serialization
