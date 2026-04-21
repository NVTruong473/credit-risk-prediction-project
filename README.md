
# Credit Risk Prediction Project

A Machine Learning project to predict whether a customer may default on a loan using financial and demographic data.

## Project Objective

The goal of this project is to build a classification model that helps identify risky loan applicants, allowing better credit decision-making.

## Dataset

German Credit Dataset (UCI Repository)

- 1000 customer records
- 20 input features
- Binary target:
  - 0 = Safe Customer
  - 1 = Risky Customer

## Project Workflow

1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Encoding
5. Train/Test Split
6. Feature Scaling
7. Model Training
8. Hyperparameter Tuning
9. Threshold Optimization
10. Model Explainability
11. Model Saving

## Models Compared

- Logistic Regression
- Decision Tree
- Random Forest

## Final Best Model

Logistic Regression

## Key Results

- ROC AUC: 0.79+
- Threshold tuning improved Recall and F1-score
- Important features identified:
  - Status
  - Savings
  - Credit History
  - Duration
  - Credit Amount

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Output Files

- credit_risk_model.pkl
- scaler.pkl

## Business Value

This model can help banks and fintech companies reduce default risk and improve loan approval decisions.

## Author

Nguyen Van Truong
