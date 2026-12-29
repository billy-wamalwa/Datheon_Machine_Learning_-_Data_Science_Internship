# California Housing Price Prediction Using Machine Learning

## Project Overview

This project focuses on predicting house prices using the California Housing dataset. It applies data preprocessing, exploratory data analysis, feature engineering, and regularized regression techniques to develop and evaluate predictive models.

## Objectives

- Load the California Housing dataset.

- Handle missing values using appropriate imputation techniques.

- Perform exploratory data analysis and generate correlation heatmaps.

- Standardize continuous numerical variables.

- Encode categorical attributes using appropriate encoding techniques.

- Train Ridge and Lasso regression models.

- Apply GridSearchCV to identify optimal alpha hyperparameters.

- Visualize predicted versus actual values and residual distributions.

## Tools and Libraries

- Python

- Pandas

- NumPy

- Matplotlib

- Seaborn

- Scikit-learn

- Jupyter Notebook

## Machine Learning Models

#### Ridge Regression

A regularized linear regression technique that uses L2 regularization to reduce overfitting and control the magnitude of model coefficients.

#### Lasso Regression

A regularized regression technique that uses L1 regularization and can reduce some feature coefficients to zero, supporting feature selection.

## Model Optimization

GridSearchCV was used to evaluate multiple alpha values through cross-validation and identify the optimal regularization parameter for each model.

## Visualizations

- Correlation heatmaps.

- Actual versus predicted house prices.

- Residual distribution curves.

## Expected Outcomes

- Understand the relationships between housing features.

- Evaluate the effectiveness of Ridge and Lasso regression.

- Identify optimal regularization parameters.

- Assess model performance using prediction plots and residual analysis.

## Project File

Task_2.ipynb – Contains the complete data preprocessing, exploratory analysis, model training, hyperparameter tuning, evaluation, and visualizations.
