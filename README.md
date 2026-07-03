# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview

This project focuses on predicting residential house prices using the Ames Housing dataset. It involves comprehensive data preprocessing, exploratory data analysis (EDA), feature engineering, and the development of multiple machine learning regression models to estimate house prices based on various property characteristics.

The objective is to identify the key factors influencing house prices and build an accurate predictive model that can assist buyers, sellers, and real estate professionals in making data-driven decisions.

---

## 📊 Dataset

* **Dataset:** Ames Housing Dataset
* **Records:** 1,460 residential properties
* **Target Variable:** `SalePrice`
* **Features:** 79 housing attributes including location, construction quality, living area, basement details, garage information, exterior quality, and sale information.

---

## ⚙️ Project Workflow

* Data Cleaning and Missing Value Treatment
* Exploratory Data Analysis (EDA)
* Univariate and Bivariate Analysis
* Correlation Analysis
* Feature Engineering and Encoding
* Feature Scaling (where required)
* Model Building
* Hyperparameter Tuning
* Model Evaluation and Comparison

---

## 🤖 Machine Learning Models

The following regression models were implemented and compared:

* Linear Regression
* Ridge Regression
* Lasso Regression
* Decision Tree Regressor
* Random Forest Regressor
* Gradient Boosting Regressor
* XGBoost Regressor

Hyperparameter tuning was performed using **GridSearchCV** and **RandomizedSearchCV** to improve model performance.

---

## 📈 Results

| Model                                   |   R² Score |
| --------------------------------------- | ---------: |
| Linear Regression                       |     0.6989 |
| Ridge Regression                        |     0.7167 |
| Lasso Regression                        |     0.7002 |
| Decision Tree Regressor                 |     0.4911 |
| Random Forest Regressor (Tuned)         |     0.7729 |
| XGBoost Regressor (Tuned)               |     0.7782 |
| **Gradient Boosting Regressor (Tuned)** | **0.7813** |

**Best Model:** Gradient Boosting Regressor (Tuned)

---

## 🔍 Key Insights

* Overall quality (`OverallQual`) is the strongest predictor of house price.
* Larger above-ground living area (`GrLivArea`) is associated with higher sale prices.
* Garage capacity and total basement area significantly influence property value.
* Houses located in premium neighborhoods generally command higher prices.
* Construction quality, kitchen quality, and exterior quality have a strong impact on sale price.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Google Colab / Jupyter Notebook

---

## 🎯 Project Outcome

The tuned **Gradient Boosting Regressor** achieved the best performance with an **R² score of 0.7813**, explaining approximately **78%** of the variance in house prices. The project demonstrates a complete end-to-end machine learning workflow, from data preprocessing and visualization to model optimization and evaluation.
