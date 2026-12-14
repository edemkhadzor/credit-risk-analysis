# Credit Risk Analysis

**Project status: In progress**

## Project Overview

My first end-to-end data analytics and machine learning project, exploring a dataset of 30,000 credit customers to investigate the factors associated with payment defaults.

The project aims to identify key indicators of credit risk, develop a predictive model and communicate findings that could support lending decisions.

## Project Objectives

- Explore and assess the quality of financial data.
- Identify relationships between customer characteristics, repayment behaviour and default risk.
- Develop and evaluate a logistic regression model.
- Investigate how classification thresholds affect lending decisions.
- Communicate findings through data visualisations and analytical reporting.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Preliminary Findings

- Approximately 22.1% of customers in the dataset defaulted.
- Customers with previous repayment delays had a default rate of 50.3%, compared with 13.8% for customers without delays.
- Customers with lower credit limits generally exhibited higher default rates.
- Age showed a weaker relationship with default risk than repayment behaviour.
- The logistic regression model achieved a validation ROC-AUC of approximately 0.73.

## Methodology and Process Improvements

The initial analysis focused on identifying relationships between individual customer characteristics and default risk before progressing to multivariable predictive modelling.

The model evaluation process was improved by introducing a separate validation dataset and ensuring that feature scaling was fitted exclusively on training data. This reduced the risk of data leakage and supported more reliable model comparisons.

## Current Progress

- [x] Exploratory data analysis
- [x] Data visualisation
- [x] Baseline logistic regression
- [x] Model performance evaluation
- [x] Classification threshold analysis
- [x] Training, validation and test separation
- [ ] Further feature engineering
- [ ] Hyperparameter optimisation
- [ ] Final model comparison
- [ ] Final analytical report

## Use of Generative AI

Generative AI has been used throughout this project to support learning, code development, debugging and methodological understanding, with an emphasis on interpreting results and understanding the analytical decisions involved.

## Next Steps

Further develop the model through feature engineering, compare alternative modelling approaches and investigate how predictive performance translates into practical lending decisions.
