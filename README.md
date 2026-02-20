# Loan Approval Prediction System

## Overview
This project builds a machine learning classification model to predict loan approval status using Logistic Regression.

## Problem Statement
Banks need to assess whether a loan applicant should be approved based on financial and demographic information. This project predicts loan approval using supervised learning.

## Dataset
Loan Prediction Dataset (Kaggle)

## Steps Performed
- Data cleaning and missing value handling
- Categorical variable encoding
- Feature scaling using StandardScaler
- Logistic Regression model training
- Model evaluation using Accuracy, Precision, Recall, F1-score
- ROC Curve and AUC analysis

## Results
- Accuracy: 78.8%
- ROC-AUC: 0.75
- High recall (0.99) for approved loans
- Precision-recall tradeoff analyzed

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run
1. Clone repository
2. Install dependencies:
   pip install -r requirements.txt
3. Open notebooks/EDA.ipynb
4. Run all cells