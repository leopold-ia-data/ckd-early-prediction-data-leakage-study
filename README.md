# Early Prediction vs Diagnosis of Chronic Kidney Disease: A Machine Learning Data Leakage Case Study



# Project Description

This project explores the use of machine learning for the detection and classification of Chronic Kidney Disease (CKD) stages.

The main objective is not only to achieve high predictive performance but also to analyze a common problem in medical machine learning projects: **Data Leakage**.

The study shows how strongly diagnostic-related biological variables can lead to artificially perfect performance, without reflecting true early prediction capability.

The project compares two situations:

- Models using the full set of renal biomarkers  
- Models after removing variables strongly linked to clinical diagnosis  

This approach makes it possible to distinguish:

- a diagnostic model  
- from a truly predictive model  



# Project Objectives

This project aims to answer the following questions:

- Can machine learning predict CKD stages?
- Do models learn real early prediction or simply reproduce implicit medical diagnosis in the data?
- How can Data Leakage be detected in a medical dataset?
- What is the influence of renal biomarkers on model performance?



# Dataset

## General Information

| Element              | Value |
|----------------------|-------|
| Number of observations | 4800 |
| Number of variables   | 36 |
| Target variable       | Target |



## Target Classes

- Healthy Kidney  
- Mild CKD  
- Moderate CKD  
- Severe CKD  
- Kidney Failure  



# Clinical Description of Variables

| Group                 | Variables |
|----------------------|----------|
| Demographic data      | Age, Gender, BMI |
| Vital signs           | Systolic_BP, Diastolic_BP, Heart_Rate |
| Kidney function       | eGFR, Serum_Creatinine, Blood_Urea_Nitrogen |
| Urinary variables     | Urine_Albumin, Urine_Protein, Albumin_Creatinine_Ratio |
| Electrolytes          | Sodium, Potassium, Calcium, Phosphorus |
| Hematology            | Hemoglobin, RBC_Count, WBC_Count |
| Risk factors          | Diabetes, Hypertension, Smoking_Status |



# Methodology

## 1. Exploratory Data Analysis (EDA)

The following steps were performed:

- Missing values check  
- Data type analysis  
- Class imbalance analysis  
- Distribution analysis  
- Skewness analysis  
- Target vs variables analysis  
- Correlation heatmap  
- Multicollinearity analysis  



# Statistical Tests

## Categorical Variables

- Chi-square test  
- Cramér’s V  

## Numerical Variables

- ANOVA  
- Eta squared  

These analyses showed that several biological biomarkers are strongly associated with the target variable.



# Multicollinearity Analysis

The project highlights severe multicollinearity between renal biomarkers.

Variance Inflation Factor (VIF) analysis showed extremely high values for several clinical variables.

This indicates:

- strong redundancy between variables  
- highly interdependent biological signals  
- structured physiological relationships between features  



# Data Leakage Detection

Initial models achieved perfect performance:

- Accuracy = 1.00  
- Recall = 1.00  
- F1-score = 1.00  

This revealed a major **Data Leakage** problem.

Indeed, several variables used in the models are directly involved in the clinical definition of CKD stages:

- eGFR  
- Serum_Creatinine  
- Blood_Urea_Nitrogen  
- Urine_Protein  
- Albumin_Creatinine_Ratio  
- Urine_Albumin  

Therefore, the models were not performing real prediction but reproducing clinical diagnosis rules already present in the dataset.



# Variables Removed to Reduce Data Leakage


drop_cols = [
    'Serum_Albumin', 'eGFR', 'Serum_Creatinine', 'Hemoglobin',
    'Urine_Protein', 'Albumin_Creatinine_Ratio', 'Systolic_BP',
    'Urine_Albumin', 'Blood_Urea_Nitrogen', 'Diastolic_BP',
    'Phosphorus', 'Packed_Cell_Volume', 'Bicarbonate',
    'Potassium'
]



Modeling Scenarios
Scenario 1: Full Multiclass Classification
Healthy Kidney
Mild CKD
Moderate CKD
Severe CKD
Kidney Failure
Scenario 2: Binary Classification
0 = Healthy Kidney
1 = CKD

Objective: distinguish healthy vs diseased individuals.

Scenario 3: Stage Classification
Mild
Moderate
Severe

Objective: predict disease severity.

Models Used
Logistic Regression
Decision Tree
Random Forest
Gradient Boosting
AdaBoost
SVM
Techniques Used
StandardScaler
OneHotEncoder
SMOTE
Pipelines
GridSearchCV
RandomizedSearchCV
Threshold tuning
Permutation importance
Main Results
Before removing biomarkers

Models achieved perfect performance.

However, these results were artificial and caused by Data Leakage.

After removing biomarkers

Performance dropped significantly.

Models struggled to:

detect advanced stages
correctly classify minority classes
maintain stable precision-recall balance

This shows that:

renal biomarkers are essential for diagnosis
remaining variables have low predictive power
early prediction is more difficult than diagnosis
Scientific Conclusion

This study shows the importance of distinguishing:

a diagnostic model
from a truly predictive model

The initial perfect performance was caused by Data Leakage rather than real generalization.

After removing key biomarkers, performance became more realistic but significantly weaker.

This demonstrates that:

feature quality is more important than model choice
biological biomarkers dominate prediction
general risk factors alone are insufficient for early CKD prediction
Limitations
Cross-sectional dataset
No longitudinal data
Severe class imbalance
Strong multicollinearity
Heavy dependence on clinical biomarkers
Future Work
Use longitudinal patient data
Integrate real hospital datasets
Apply explainable AI (SHAP, LIME)
Deep learning approaches
Survival analysis
Add early predictive biomarkers
Technologies Used
Python
pandas
numpy
matplotlib
seaborn
scikit-learn
imbalanced-learn
scipy
statsmodels
Author

Léopold Adangnonsi
Data Science, Statistics and AI enthusiast focused on healthcare applications.