# 🏦 Week 4 – Bank Loan Approval Prediction

![Python](https://img.shields.io/badge/Python-3-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-orange)
![Project](https://img.shields.io/badge/Project-Major%20Project-green)

## 📌 Project Overview

This major project predicts whether a bank loan application will be approved or rejected based on applicant information, income, loan details, and credit history.

The project compares Random Forest and XGBoost classifiers and selects the better-performing model based on test-set results.

## 🎯 Objectives

- Clean and preprocess loan application data.
- Create useful features for loan approval prediction.
- Train and compare two classification models.
- Evaluate model performance and analyze prediction errors.
- Save the selected model for future use.

## 📊 Dataset Information

| Parameter | Details |
|---|---:|
| Dataset | `LoanApprovalPrediction.csv` |
| Total Records | 614 |
| Original Columns | 13 |
| Missing Values Before Cleaning | 149 |
| Missing Values After Cleaning | 0 |
| Input Features After Encoding | 15 |
| Target Variable | `Loan_Status` |

**Target encoding:** Approved (`Y`) = 1, Not Approved (`N`) = 0.

## 🛠️ Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- XGBoost
- Pickle

## ⚙️ Project Workflow

1. Loaded the dataset and reviewed its structure and statistics.
2. Filled missing values using the mode or median, depending on the column.
3. Removed the unnecessary `Loan_ID` column.
4. Created `TotalIncome` by adding applicant and co-applicant income.
5. Encoded categorical features using `pd.get_dummies()`.
6. Split the data into 491 training records and 123 testing records.
7. Trained Random Forest and XGBoost classifiers.
8. Compared performance using accuracy, precision, recall, and F1 score.
9. Analyzed confusion matrices, feature importance, and incorrect predictions.
10. Saved the selected model and processed dataset.

## 🤖 Model Performance

| Metric | Random Forest | XGBoost |
|---|---:|---:|
| Accuracy | **78.86%** | 75.61% |
| Precision | 76.47% | **76.60%** |
| Recall | **97.50%** | 90.00% |
| F1 Score | **85.71%** | 82.76% |

**Selected model:** Random Forest, based on its higher accuracy, recall, and F1 score on this test split.

## 🔍 Key Findings

- Credit history had the highest feature importance in the Random Forest model, followed by total income and loan amount.
- Random Forest correctly classified 97 of 123 test applications.
- Its 26 errors included 24 false positives and 2 false negatives. The model missed few approved applications but incorrectly predicted approval for 24 rejected applications.

## 💾 Saved Files

- `loan_approval_model.pkl` – Trained Random Forest classifier.
- `Loan_Processed.csv` – Cleaned and encoded dataset.

## 🧠 Skills Gained

- Binary Classification
- Data Cleaning and Missing Value Handling
- Feature Engineering and Encoding
- Random Forest and XGBoost
- Model Evaluation and Error Analysis
- Feature Importance Analysis
- Model Serialization

## 🚀 Conclusion

The project developed and compared two machine learning models for bank loan approval prediction. Random Forest achieved 78.86% test accuracy and was saved as the final model. Its false-positive errors highlight an area for further improvement.

---

**Part of the BEESKILLED Machine Learning & AI Internship.** 
