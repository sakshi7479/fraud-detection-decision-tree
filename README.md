# Fraud Detection with Decision Tree

**Task 8: Feature Engineering and Model Tuning**  
**Data Analyst Intern** – Sakshi Solanki

## 📌 Project Overview
This project focuses on detecting fraudulent transactions using a **Decision Tree Classifier** with proper **Feature Engineering** and **Hyperparameter Tuning (GridSearchCV)** – exactly as per the internship Task 8 requirement.

## 🎯 Key Achievements
- Created realistic synthetic dataset (100,000 transactions)
- Performed advanced Feature Engineering
- Used GridSearchCV for hyperparameter tuning
- Achieved **99.89% accuracy** and **0.90 F1-score** on fraud class
- ROC-AUC: **0.9821**

## 📊 Model Performance
| Metric              | Score    |
|---------------------|----------|
| Accuracy            | 0.9989   |
| Fraud F1-Score      | 0.9000   |
| ROC-AUC             | 0.9821   |
| Best CV F1-Score    | 0.9012   |

## 🛠 Features Engineered
- `Amount_log`
- `High_Amount_Flag`
- `Amount_Ratio`
- `Risk_Score`

## 🚀 How to Run
```bash
pip install -r requirements.txt
jupyter notebook
