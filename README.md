# Medical Insurance Cost Prediction using Decision Tree Regression

## Project Overview

This project aims to predict medical insurance charges using machine learning.
A **Decision Tree Regression** model was implemented to analyze how different factors such as age, BMI, smoking status, and region influence insurance costs.

The project includes **Exploratory Data Analysis (EDA)**, **data preprocessing**, **model training**, and **model evaluation**.

---

## Dataset

The dataset used in this project is the **Medical Cost Personal Dataset**.

Features included in the dataset:

* age → Age of the individual
* sex → Gender
* bmi → Body Mass Index
* children → Number of children covered by insurance
* smoker → Smoking status
* region → Residential region

Target variable:

* **expenses** → Medical insurance charges

---

## Exploratory Data Analysis (EDA)

Several visualizations were used to understand the data:

* Distribution of insurance expenses
* Smoking status vs insurance charges
* Age vs insurance expenses
* BMI vs insurance expenses
* Region vs insurance expenses
* Correlation heatmap

Key insights:

* Smokers have significantly higher insurance costs than non-smokers.
* Insurance expenses tend to increase with age.
* Higher BMI values are associated with higher insurance charges.
* Regional differences exist but are not very significant.

---

## Data Preprocessing

The following preprocessing steps were applied:

* Checked for missing values
* Removed duplicate records
* Encoded categorical variables using **One-Hot Encoding**
* Split the dataset into training and testing sets

---

## Model

The machine learning model used:

**Decision Tree Regression**

The model was trained using **Scikit-learn**.

---

## Model Evaluation

The model performance was evaluated using the following metrics:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

Model results:

MAE ≈ 2846
RMSE ≈ 6099
R² ≈ 0.79

This indicates that the model explains about **79% of the variance** in insurance costs.

---

## Feature Importance

Feature importance analysis showed that:

* Smoking status is the most influential factor affecting insurance charges.
* BMI and age also play significant roles in predicting medical expenses.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## Conclusion

The Decision Tree Regression model performed well in predicting insurance expenses.
Smoking status, BMI, and age were identified as the most important factors influencing medical insurance costs.

This project demonstrates how machine learning can be used to analyze real-world healthcare data and build predictive models.
