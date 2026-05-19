# Explainable Counterfactual Machine Learning Framework for Personalized Obesity Risk Prediction

## Overview
This project presents an Explainable AI-based framework for personalized obesity risk prediction and lifestyle optimization using Machine Learning and Counterfactual Explanations. The system combines predictive modeling with Explainable Artificial Intelligence (XAI) to identify obesity risk levels and generate actionable lifestyle recommendations.

The framework integrates machine learning models such as Random Forest, XGBoost, SVM, and Ensemble Voting Classifier along with the DiCE framework to provide personalized counterfactual explanations for preventive healthcare and obesity management. :contentReference[oaicite:0]{index=0}

---

## Models Used

### Classification Models
- Random Forest
- XGBoost
- Support Vector Machine (SVM)
- Ensemble Voting Classifier

### Explainable AI (XAI)
- DiCE (Diverse Counterfactual Explanations)
- SHAP Feature Importance

---

## Dataset Details
The project uses the publicly available Obesity Dataset proposed by Koklu and Sulak (2024).

### Dataset Information
- Total Samples: 1,610
- Total Features: 15
- Target: Multiclass Obesity Risk Levels

### Features Included
- Age
- Height
- Sex
- Physical Activity
- Fast Food Consumption
- Vegetable Intake
- Snacking Frequency
- Water Intake
- Smoking Habits
- Transportation Mode
- Time Spent on Technology

The dataset was preprocessed using:
- StandardScaler Normalization
- Integer Encoding
- Stratified Data Splitting
- Pipeline-based preprocessing to avoid data leakage

:contentReference[oaicite:1]{index=1}

---

## Tech Stack
- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- TensorFlow / Keras
- DiCE-ML
- SHAP
- Matplotlib
- Seaborn

---

## Performance Highlights
| Model | Accuracy |
|---|---|
| Random Forest | 86.95% |
| Ensemble Voting Classifier | 84.70% |
| XGBoost | 81.98% |
| SVM | 74.30% |

The Random Forest model achieved the best predictive performance and was further integrated with the DiCE framework to generate personalized counterfactual lifestyle recommendations. The primary objective of this project is not solely to maximize prediction accuracy, but to provide interpretable, actionable, and human-understandable counterfactual explanations that support personalized preventive healthcare and lifestyle optimization. :contentReference[oaicite:2]{index=2}
