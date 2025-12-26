# Credit Default Risk Prediction (Applied Machine Learning)

This project builds an end-to-end **credit default risk prediction system** using classical machine learning and model explainability techniques.

The goal is to predict whether a credit card customer will default on their payment next month and to **explain why** the prediction was made.

---

## Problem Statement
Given a customer's:
- demographic information
- credit limit
- repayment history
- billing and payment behavior

Predict:
- the probability of default
- the corresponding risk category
- the key factors influencing the prediction

---

## Dataset
- **Source:** UCI Machine Learning Repository  
- **Name:** Default of Credit Card Clients Dataset  
- **Size:** 30,000 customers  

---

## Methodology
1. Data loading and understanding  
2. Exploratory data analysis (EDA)  
3. Data preprocessing and encoding  
4. Model training and evaluation  
5. Model explainability using SHAP  
6. Business interpretation and conclusions  

---

## Models Used
- Logistic Regression (baseline)
- Random Forest (final model)

Evaluation metrics:
- Precision
- Recall
- ROC-AUC

---

## Project Output
For a given customer, the system produces:
- **Probability of default**
- **Risk category (Low / Medium / High)**
- **Feature-level explanation of the decision**

---

## Explainability
SHAP (SHapley Additive Explanations) is used to:
- identify global feature importance
- explain individual predictions

This ensures transparency in a high-stakes domain like credit risk.