# Telco Customer Churn Analysis & Prediction

**Course:** Business Intelligence  
**Sector:** Telecommunications  
**ML Topic:** Binary Classification (`Churn`: Yes / No)  
**Models:** Logistic Regression, Decision Tree, Random Forest  

## Team Members
| Student Name | Student ID |
|---|---|
| Jasmine Abdelhalim | 23012644 |
| Enas Mohamed Abdelfattah | 23011832 |
| Alaa Abdelrahman Mohamed | 23013336 |
| Dina Emad Saad | 23016860 |
| Mostafa El-Desouky Mohamed | 202000000 |

---

## Executive Power BI Dashboard
![Power BI Executive Dashboard](dashboard/powerbi_dashboard.jpg)

---

## Project Structure (5 Phases)
```text
telco-churn-project/
├── docs/
│   ├── Phase1_Problem_Definition.pdf    # Phase 1: Problem Definition & Dataset Overview
│   └── Phase1_Problem_Definition.md
├── data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv   # Raw Kaggle / IBM dataset (7,043 × 21)
│   └── telco_churn_cleaned.csv                # Cleaned dataset (7,043 × 22)
├── notebooks/
│   ├── 01_EDA.ipynb                     # Phase 2: Data Exploration, Cleaning & EDA
│   └── 02_ML_Models.ipynb               # Phase 4: Classification Models & Evaluation
├── dashboard/
│   ├── powerbi_dashboard.jpg            # Phase 3: Exported dashboard snapshot
│   └── *.pbix                           # Phase 3: Interactive Power BI dashboard file
├── presentation/
│   ├── Telco_Customer_Churn_Presentation.pdf  # Full project documentation (PDF)
│   ├── Telco_Customer_Churn_Presentation.pptx # Editable PowerPoint slides
│   └── charts/                          # High-resolution exported EDA & ML charts
└── README.md
```

---

## Key EDA Findings
- **Overall Churn:** **26.54%** (1,869 / 7,043 customers), representing **$139.13K/month (30.5%)** in lost monthly revenue.
- **Contract Type:** Month-to-month contracts have **42.7%** churn vs **11.3%** (1-year) and **2.8%** (2-year).
- **Tenure:** First-year customers (`0-12` months) churn at **47.4%**, dropping to **6.6%** after 5 years (`61-72`).
- **Payment & Services:** **Electronic check** (**45.3%**) and **Fiber optic** (**41.9%**) show the highest churn rates; **Online Security** and **Tech Support** cut churn nearly in half.
- **Demographics:** Senior citizens churn at **41.7%** (vs **23.6%**); gender has no impact (**26.9%** vs **26.2%**).

---

## Machine Learning Results (Phase 4)
All models were trained on an 80/20 stratified split using `class_weight='balanced'` and 5-fold `GridSearchCV` (for tree models):

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.740 | 0.507 | 0.786 | 0.616 | 0.842 |
| Decision Tree | 0.740 | 0.507 | **0.794** | 0.619 | 0.835 |
| **Random Forest** 🏆 | **0.763** | **0.537** | 0.770 | **0.633** | **0.845** |

**Best Model:** **Random Forest** achieves the highest F1-score (**0.633**), ROC-AUC (**0.845**), and Accuracy (**76.3%**) with the fewest false positives.

---

## Dataset Source
[Telco Customer Churn — Kaggle (IBM Sample Data)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
