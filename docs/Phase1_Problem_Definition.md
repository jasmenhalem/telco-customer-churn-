# Phase 1: Problem Definition

| Field | Value |
|---|---|
| **Title** | Telco Customer Churn Analysis & Prediction |
| **Business sector** | Telecommunications |
| **Machine learning topic** | Classification (binary: Churn = Yes / No) |
| **Machine learning techniques** | 1. Logistic Regression  2. Decision Tree  3. Random Forest |
| **Project Dataset Link** | https://www.kaggle.com/datasets/blastchar/telco-customer-churn |
| **Github Link** | https://github.com/jasmenhalem/telco-customer-churn- |

## Problem Description
Customer churn (customers leaving the company) is one of the most expensive problems
in the telecom industry; acquiring a new customer costs far more than keeping an existing one.
The company is losing a large share of its customers and monthly revenue, but does not know
**who** is likely to leave or **why**.

This project aims to:
1. Analyze customer data to discover the main factors that drive churn
   (contract type, tenure, charges, services, payment method...).
2. Build an interactive Power BI dashboard that tracks churn KPIs for management.
3. Build and compare machine learning models that predict whether a customer will churn,
   so the retention team can target at-risk customers with offers before they leave.

## Project Dataset Description
- **Source:** IBM sample dataset, published on Kaggle.
- **Size:** 7,043 rows (customers) × 21 columns.
- **Target:** `Churn` (Yes / No): whether the customer left within the last month.
- **Feature groups:**
  - **Demographics:** `gender`, `SeniorCitizen`, `Partner`, `Dependents`
  - **Account info:** `customerID`, `tenure` (months with the company), `Contract`,
    `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`
  - **Services:** `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`,
    `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`
- **Known data quality issues:** `TotalCharges` is stored as text and has 11 blank values
  (new customers with tenure = 0); `SeniorCitizen` is encoded as 0/1 while the other
  categorical columns use Yes/No; the target is imbalanced (about 26.5% churn).

## Analysis Questions
1. What is the overall churn rate, and how much monthly revenue is lost to churn?
2. Does contract type (month-to-month / one year / two year) affect churn?
3. Are new customers (low tenure) more likely to churn than long-term customers?
4. Do customers with higher monthly charges churn more?
5. Which payment method has the highest churn rate?
6. Does the internet service type (DSL / Fiber optic) affect churn?
7. Do add-on services (Online Security, Tech Support) reduce churn?
8. Do demographics (senior citizens, partner, dependents) affect churn?
