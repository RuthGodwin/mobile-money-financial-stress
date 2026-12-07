# Mobile Money Financial Stress Prediction

## Project Overview

This project explores how mobile money transaction data can be used to identify early warning signs of financial hardship.

The project applies machine learning classification techniques to predict whether a customer is likely to experience liquidity stress within the next 30 days, using historical mobile money transaction patterns.

## Problem Statement

Can mobile money transaction behaviour help identify customers who may experience financial hardship?

Changes in account balances, transaction activity, payment behaviour and withdrawal patterns may provide useful signals about a customer's financial situation.

This project investigates whether these patterns can support the early identification of potential liquidity stress.

## Project Objectives

- Explore mobile money transaction data.
- Identify patterns in customer transaction behaviour.
- Examine changes in account balances and withdrawal activities.
- Perform data cleaning and preprocessing.
- Engineer relevant features from monthly transaction records.
- Build machine learning classification models.
- Evaluate model performance using Log Loss and ROC-AUC.

## Dataset Description

The dataset contains customer demographic information and six months of mobile money transaction history.

Key variables include:

| Feature | Description |
|---|---|
| ID | Unique customer identifier |
| ARPU | Average revenue per user |
| Age | Customer age |
| Gender | Customer gender |
| Region | Customer geographical region |
| Smartphone | Smartphone ownership indicator |
| Segment | Customer segment |
| Earning Pattern | Customer earning pattern |
| X_90_D_Activity_Rate | Customer activity rate |
| Paybill Volume | Monthly paybill transaction volume |
| Paybill Total Value | Total monthly paybill transaction value |
| Withdraw Highest Amount | Highest recorded withdrawal amount |
| Withdraw Agents | Number of withdrawal agents used |
| Daily Average Balance | Average daily account balance |
| Liquidity Stress Next 30D | Target variable indicating future liquidity stress |

## Tools and Technologies

- Python
- JupyterLab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. **Data Loading:** Importing the training and testing datasets.
2. **Data Exploration:** Examining dataset structure, data types, distributions and missing values.
3. **Data Cleaning:** Handling missing values and checking data quality.
4. **Feature Engineering:** Extracting useful information from monthly transaction records.
5. **Data Preprocessing:** Preparing numerical and categorical variables for machine learning.
6. **Model Development:** Training classification models.
7. **Model Evaluation:** Assessing predictive performance using Log Loss and ROC-AUC.
8. **Prediction:** Generating predictions for the test dataset.

## Model Evaluation Metrics

The project uses:

- **Log Loss:** Measures the quality of predicted probabilities. Lower values indicate better performance.
- **ROC-AUC:** Measures how well the model distinguishes between customers with and without the target outcome. Higher values indicate better discrimination.

## Project Significance

Early identification of potential financial stress may help financial service providers:

- Identify customers who may need financial support.
- Understand changes in customer transaction behaviour.
- Improve customer risk monitoring.
- Develop more informed financial inclusion strategies.

## Limitations

- Transaction behaviour alone cannot fully explain an individual's financial circumstances.
- Model predictions do not establish that a customer is experiencing financial hardship.
- The quality of predictions depends on the available data and its representativeness.
- Additional validation is necessary before using predictions in real financial decisions.

## Project Status

Machine learning project in development.

Model performance results and final findings will be added after evaluation.

## Author

**Ruth Godwin-Okoh**, **Ahmed Musa Ahmed**, **Wilson Icheku**, **Abdullahi Suraj-deen**
