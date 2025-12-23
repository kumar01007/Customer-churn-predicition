# Customer Churn Prediction

This project focuses on predicting customer churn using machine learning and survival analysis techniques. The goal is to identify high-risk customers early and provide actionable insights to improve customer retention strategies.

---

##  Project Overview
Customer churn is a critical challenge for subscription-based and service-driven businesses. In this project, a predictive model is developed to classify customers likely to churn and analyze the factors contributing to churn behavior.

---

##  Key Features
- Built a churn prediction model using **LightGBM**
- Addressed class imbalance using **SMOTE**
- Applied **Cox Proportional Hazards (CoxPH)** survival analysis to study churn risk over time
- Used **SHAP** for model interpretability and feature importance
- Achieved **93% accuracy** with a **weighted F1-score of 0.916**

---

##  Tech Stack
- **Programming Language:** Python  
- **Libraries & Tools:**  
  - LightGBM  
  - Scikit-learn  
  - Imbalanced-learn (SMOTE)  
  - Lifelines (CoxPH)  
  - SHAP  
  - Pandas, NumPy, Matplotlib  

---

##  Methodology
1. Data preprocessing and feature engineering
2. Handling class imbalance using SMOTE
3. Training and tuning a LightGBM classifier
4. Evaluating performance using accuracy and F1-score
5. Survival analysis using CoxPH to identify high-risk customer segments
6. Model explainability using SHAP values

---

##  Results
- **Accuracy:** 93%
- **Weighted F1-score:** 0.916
- Identified key churn drivers such as customer lifetime value, engagement metrics, and service usage patterns

---


