# Capstone3-Employee-Burnout
# Employee Burnout Prediction

**Domain:** HR Analytics · Regression
**Programme:** 3MTT/DeepTech_Ready Data Science Cohort 3

---

## Overview

A machine learning model that predicts employee burn rate
using internal HR data. Built to help organisations move
from reactive HR to proactive, data-driven workforce care.

**Best Model:** Random Forest Regressor
**MAE:** ~0.05 · **RMSE:** ~0.07 · **R²:** ~0.88

---

## Problem

Prolonged workplace stress leads to burnout — causing
reduced productivity, increased absenteeism, higher
turnover, and damage to team morale. This model estimates
a continuous burn rate score (0–1) for each employee so
HR teams can identify and support at-risk staff early.

---

## Workflow

**Phase 1 — Problem Understanding**
Defined burnout indicators: emotional exhaustion, reduced
motivation, cynicism, and absenteeism. Mapped dataset
features to known burnout risk factors.

**Phase 2 — EDA and Preprocessing**
- Loaded train.csv and test.csv HR datasets
- Explored distributions, correlations, and missing values
- Imputed missing values using median imputation
- Encoded categorical variables
- Engineered a tenure feature from date columns

**Phase 3 — Model Development**
- Trained Linear Regression, Random Forest Regressor,
  and Gradient Boosting Regressor
- Applied 80/20 train-test split (random_state=42)
- Evaluated with MAE, RMSE, and R² score
- Saved best model using joblib

**Phase 4 — Explainability with SHAP**
- Applied SHAP values to the Random Forest model
- Generated feature importance plots
- Identified top drivers of burnout

**Phase 5 — Insights and Recommendations**
- Produced a full report with immediate, medium-term,
  and long-term HR recommendations
- Proposed a Streamlit burnout risk dashboard for
  real-time HR monitoring

---

## Results

| Metric | Score |
|--------|-------|
| MAE | ~0.05 |
| RMSE | ~0.07 |
| R² | ~0.88 |

---

## Top Burnout Predictors (SHAP)

1. Mental Fatigue Score
2. Resource Allocation
3. Tenure
4. WFH Setup Available
5. Company Type (Service vs Product)

---

## Key Insights

- Mental fatigue score had the strongest correlation
  with burnout
- Employees without proper WFH setup showed higher
  burnout rates
- New employees (under 1 year tenure) displayed high
  burnout, likely due to onboarding stress
- Extreme workloads — too low or too high — both
  correlated with higher burnout

---

## Tools

Python · pandas · NumPy · scikit-learn · SHAP · joblib
Matplotlib · Seaborn · Google Colab

---

## Dataset

HR dataset with employee demographics, mental fatigue
scores, resource allocation, WFH availability, and tenure.
Target variable: Burn Rate (continuous, 0–1)
Files: train.csv · test.csv · cleaned_train.csv

---

## Author

Adewole Toluwalope Olumide
Agricultural Economist & Data Scientist
Lagos, Nigeria
github.com/Adewole-Toluwalope
