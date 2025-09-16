# Credit Risk Prediction & Default Analysis 💳

This notebook explores a **Credit Risk dataset** and builds machine learning models to predict whether a loan will default.

**Dataset:** 32,581 loan records with 12 features, including personal, employment, and loan information.  
**Goal:** Predict `loan_status` (0 = Non-default, 1 = Default).  

**Approach:**
- Exploratory Data Analysis (EDA) of numerical and categorical features
- Handling missing values, encoding categorical features, and feature scaling
- Baseline model with Logistic Regression
- Advanced models: Random Forest and XGBoost
- Evaluation using classification metrics, ROC-AUC, and feature importance

# Conclusion & Next Steps

In this notebook, we:  
- Explored the **Credit Risk Dataset** (numerical & categorical features, correlations).  
- Preprocessed data (imputation, encoding, scaling) and handled class imbalance with **SMOTE**.  
- Built and evaluated **baseline and advanced models**: Logistic Regression, Random Forest, and XGBoost.  
- Achieved strong predictive performance with XGBoost (ROC AUC ~0.85+) and identified key features affecting credit risk.  

### Next Steps
- Tune hyperparameters using **Optuna** or GridSearchCV for optimal performance.  
- Experiment with other resampling methods or class weighting for imbalanced data.  
- Explore **ensemble models** combining tree-based classifiers for further improvement.  
- Deploy the model to a Kaggle Kernel or web app for interactive testing.  

This notebook provides a strong foundation for **credit risk prediction challenges**.

**Dataset link:** https://www.kaggle.com/datasets/laotse/credit-risk-dataset/code
