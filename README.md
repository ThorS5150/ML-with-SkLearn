## Customer Churn Prediction with Scikit-Learn

Predictive ML pipeline for customer churn prediction in the telecommunications sector. This project demonstrates an end-to-end ML workflow: from data cleaning through feature engineering to model evaluation.

### Project Overview

**Objective**: Identify customers with high churn risk
- **Dataset**: Telco Churn (5,043 customers, 22 features)
- **Target Variable**: Binary classification (Churn: Yes/No)
- **Challenge**: Class imbalance (~27% churn rate)

### Workflow

1. **Exploratory Data Analysis (EDA)**
   - Churn distribution and feature correlations
   - Numerical features (Tenure, MonthlyCharges) vs. categorical (Contract Type)

2. **Data Preprocessing**
   - Removal of identifiers (customerID)
   - Handling missing values (TotalCharges)
   - Target encoding (Churn: 0/1)

3. **Feature Engineering**
   - StandardScaler for numerical features
   - OneHotEncoder for categorical features
   - Pipeline integration for reproducibility

4. **Class Imbalance Handling**
   - SMOTE (Synthetic Minority Over-sampling Technique)

5. **Modeling**
   - RandomForestClassifier (feature importance analysis)
   - LogisticRegression (baseline)
   - Evaluation: ROC-AUC, Confusion Matrix, Classification Report

### Key Findings

- **Tenure**: Strong negative correlation with churn (new customers churn more frequently)
- **Contract Type**: Month-to-month contracts show significantly higher churn risk
- **Numerical Features**: Charges and service utilization are strong predictors

### Usage

```python
# Train and evaluate model
python Customer_Churn.ipynb

# Requirements: pandas, scikit-learn, imbalanced-learn, matplotlib, seaborn
```

### Application

Enables proactive retention strategies by identifying at-risk customer segments for targeted interventions.









