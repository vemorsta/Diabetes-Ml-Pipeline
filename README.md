
# Diabetes Prediction - Machine Learning

## Project Overview

This project develops a machine learning pipeline for diabetes prediction using structured medical data. It covers data exploration, preprocessing, missing-value imputation, IQR-based outlier analysis, correlation analysis, and feature scaling with RobustScaler.

Four classification models — Logistic Regression, Random Forest, Gradient Boosting, and SVM — are implemented using Scikit-learn Pipelines. PCA is also evaluated as a dimensionality-reduction technique but excluded from the final pipelines due to limited performance benefits.

Hyperparameter tuning is performed using GridSearchCV with Cross-Validation. Models are evaluated using Accuracy, Precision, Recall, F1-score, and ROC-AUC.

## Project Workflow

- Exploratory Data Analysis (EDA)
- Identification of medically invalid zero values
- Missing-value handling using median imputation
- Outlier analysis using the IQR method
- Feature correlation analysis
- Feature scaling with RobustScaler
- Model training and comparison
- Hyperparameter optimization using GridSearchCV
- Model evaluation using classification metrics and confusion matrix


## Key Decisions

- PCA was tested with Logistic Regression and SVM but excluded from the final pipelines due to limited performance improvement.
- Outliers were analyzed using the IQR method but not removed, as removal would discard a substantial portion of the training data and disproportionately affect the diabetes class.
- Scikit-learn Pipelines were used to ensure consistent preprocessing and prevent data leakage during model evaluation.


## Project Structure

```text
Diabetes-Ml_Pipeline/
│
├── Diabetes_ML_Pipeline.ipynb
├── README.md
│
└── results/
    ├── Correlation_Matrix.png
    └── Confusion_Matrix.png
    └── Boxplot_After_Outlier_Treatment.png
    └── Feature_Distributions.png
```
