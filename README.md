# House Price Prediction Project

House Price Prediction using Regression Models  
by **Rizki Anwar Syaifullah**

**Dataset Source:** [Kaggle – Ames Housing Dataset](https://www.kaggle.com/c/house-prices-advanced-regression-techniques)

---

## Problem Statement
House pricing is influenced by multiple factors such as **living area, quality, garage size, and year built**. Mispricing properties can lead to **financial risks** for both buyers and sellers. An accurate predictive model is essential for **real estate valuation** and **investment strategies**.

---

## Goals
Our project aims to:
1. **Explore key predictors** → Identify features most correlated with house prices.  
2. **Feature Engineering** → Create meaningful features like floor percentage, basement finish %, and house age.  
3. **Data Transformation** → Handle missing values and log-transform skewed data.  
4. **Model Development** → Train and compare multiple regression models.  
5. **Performance Benchmark** → Select the best model based on R² and RMSE.  

---

## Metric Evaluation
- **R² Score** → Variance explained by the model.  
- **RMSE (Root Mean Square Error)** → Average error in prediction.  
- **Adjusted R²** → Adjusted score based on number of predictors.  

---

## Prerequisites
Make sure you have the following installed:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost lightgbm statsmodels
