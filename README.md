# Disease Prediction (Breast Cancer)

CodeAlpha Machine Learning Internship, Task 4.

## Objective
Predict whether a tumor is malignant or benign from medical data using classification algorithms.

## Dataset
Breast Cancer Wisconsin (Diagnostic) dataset from the UCI ML Repository, loaded through scikit-learn. 569 samples, 30 features.

## Approach
- Data inspection (shape, missing values, class balance)
- Train/test split (80/20, stratified) and feature scaling
- Models: Logistic Regression, Random Forest, XGBoost
- Evaluation: Accuracy, Precision, Recall, F1-Score, ROC-AUC, confusion matrix, ROC curve
- Feature importance using Random Forest

## Results
Logistic Regression performed best with about 98% accuracy and only 2 misclassified samples out of 114 test samples. Random Forest and XGBoost also performed well.

## Tools
Python, Pandas, Scikit-learn, XGBoost, Matplotlib, Seaborn

## Author
Hamza Imran
