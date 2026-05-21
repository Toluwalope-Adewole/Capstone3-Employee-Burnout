# Capstone3-Employee-Burnout
# Employee Attrition Classifier

**Domain:** HR Analytics · Classification
**Portfolio Project**

---

## Overview

A Random Forest classifier that predicts whether an employee
is likely to leave an organisation, using IBM HR Analytics
data. Includes a burnout risk scoring function that outputs
a personalised risk percentage for any employee profile.

---

## Problem

High employee turnover is expensive. This model gives HR
teams a data-backed early warning system to identify at-risk
employees before they resign.

---

## Workflow

1. Loaded IBM HR Analytics Employee Attrition dataset
2. Explored attrition distribution and key correlations
3. One-hot encoded all categorical variables
4. Split data 80/20 for training and testing
5. Trained Random Forest Classifier (100 estimators)
6. Evaluated with accuracy, classification report,
   and confusion matrix
7. Built predict_proba function for burnout risk scoring

---

## Key Feature

The model outputs a burnout risk score (0–100%) for any
employee record — useful as a prioritisation tool for
HR teams, not just a binary classifier.

---

## Tools

Python · pandas · scikit-learn · Matplotlib · Seaborn
Google Colab

---

## Dataset

IBM HR Analytics Employee Attrition dataset.
Target variable: Attrition (Yes/No)

---

## Author

Adewole Toluwalope Olumide
Agricultural Economist & Data Scientist
Lagos, Nigeria
github.com/Adewole-Toluwalope
