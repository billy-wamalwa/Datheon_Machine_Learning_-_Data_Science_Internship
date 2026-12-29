# Telco Customer Churn Prediction Using Machine Learning

## 1. Project Overview

Customer churn is a major challenge for telecommunication companies because losing customers directly affects revenue and business growth.

This project focuses on developing machine learning models to predict whether a customer is likely to discontinue telecommunication services. Using the Telco Customer Churn dataset, the project applies data preprocessing, class balancing, model training, and performance evaluation to identify customers at risk of leaving.

Two classification algorithms, Random Forest and XGBoost, are implemented and evaluated to determine their effectiveness in predicting customer churn.

## 2. Project Objectives

The main objectives of this project are:

- Load and explore the Telco Customer Churn dataset.

- Convert TotalCharges into a numeric data type and handle missing values.

- Address class imbalance using SMOTE.

- Train Random Forest and XGBoost classification models.

- Evaluate model performance using cross-validation.

- Plot ROC-AUC curves to compare model classification performance.

- Extract and visualize the top 10 most influential features contributing to customer churn predictions.

## 3. Dataset Description

The project uses the **IBM Telco Customer Churn dataset**, which contains customer information relating to demographic characteristics, subscribed services, account information, and customer churn status.

The target variable is:

- **Churn:** Indicates whether a customer has discontinued the company's services.

 - **Yes:** Customer churned.

 - **No:** Customer remained with the company.

The dataset contains numerical and categorical variables, including:

- Customer demographics.

- Contract information.

- Internet and additional services.

- Payment methods.

- Monthly and total charges.

- Tenure.

## 4. Data Loading and Preprocessing

The dataset is loaded using Pandas.

The preprocessing stage involves:

- Inspecting dataset structure and data types.

- Checking for missing values.

- Converting TotalCharges into a numeric variable.

- Handling missing values resulting from numeric conversion.

- Encoding categorical variables into numerical representations.

- Separating independent variables (X) from the target variable (y).

These steps ensure that the dataset is suitable for machine learning algorithms.

## 5. Handling Class Imbalance

Customer churn datasets often contain an unequal distribution of churned and non-churned customers.

To address this issue, class balancing techniques are applied.

The technique considered include:

- SMOTE (Synthetic Minority Over-sampling Technique): Generates synthetic observations for the minority class to create a more balanced training dataset.

SMOTE is applied to the training data to avoid data leakage during model evaluation.

## 6. Model Development

Two supervised machine learning classification algorithms are implemented.

## 6.1 Random Forest Classifier

Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

It is used to identify patterns associated with customer churn and predict whether a customer is likely to leave.

## 6.2 XGBoost Classifier

XGBoost (Extreme Gradient Boosting) is an optimized gradient boosting algorithm that builds decision trees sequentially, with each subsequent tree attempting to correct errors made by previous trees.

It is used to improve classification performance and identify important predictors of customer churn.

## 7. Model Evaluation and Cross-Validation

Cross-validation is used to evaluate model performance across multiple training and validation subsets.

The models are assessed using relevant classification metrics, including:

- Accuracy

- Precision

- Recall

- F1-score

- ROC-AUC

ROC-AUC curves are plotted to compare the ability of Random Forest and XGBoost to distinguish between customers who churn and those who remain.

A higher ROC-AUC score indicates better class discrimination.

## 8. Feature Importance Analysis

Feature importance analysis is performed to identify the variables that contribute most significantly to the models' predictions.

The top 10 most influential features are extracted from the trained XGBoost model and visualized using a feature importance plot.

The analysis helps identify important churn indicators, such as:

- Contract type.

- Technical support subscription.

- Online security subscription.

- Payment method.

- Internet service type.

This provides useful insights into the factors associated with customer retention and churn.

## 9. Technologies and Libraries

The project uses the following technologies:

- Python

- Pandas

- NumPy

- Matplotlib

- Seaborn

- Scikit-learn

- Imbalanced-learn

- XGBoost

- Jupyter Notebook

## 10. Expected Outcomes

At the end of the project, the following outcomes are expected:

- Cleaned and preprocessed Telco Customer Churn dataset.

- Balanced training data for improved minority-class representation.

- Trained Random Forest and XGBoost classification models.

- Cross-validation results for model performance comparison.

- ROC-AUC curves comparing the classification performance of both models.

- Visualization of the top 10 most influential features associated with customer churn.

## 11. Conclusion

This project demonstrates how machine learning can be applied to customer churn prediction in the telecommunications industry.

By implementing Random Forest and XGBoost, the project explores different approaches to identifying customers who are likely to discontinue their services.

The use of class balancing, cross-validation, ROC-AUC evaluation, and feature importance analysis provides a structured approach to model development and interpretation.

The findings can help telecommunication companies understand factors associated with customer churn and develop data-driven customer retention strategies.

## 12.Project File

Task_3.ipynb – Contains the complete data loading, preprocessing, class balancing using SMOTE, Random Forest and XGBoost model training with cross-validation, ROC-AUC evaluation, and visualization of the top 10 most influential features.

