# Heart Disease Risk Predictor

A machine learning project that predicts the presence of heart disease in patients based on clinical parameters such as age, cholesterol, blood pressure, and chest pain type.

## Dataset

Heart Failure Prediction Dataset, sourced from Kaggle (fedesoriano, 2021). It combines data from 5 hospitals - Cleveland, Hungarian, Switzerland, Long Beach VA, and Statlog - resulting in 918 patient records with 12 clinical features.

Kaggle link: https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction

## Workflow

1. Data loading and overview
2. Exploratory data analysis with visualizations
3. Data preprocessing and cleaning
4. Model training (Logistic Regression, Random Forest, XGBoost)
5. Model evaluation on test set
6. Feature importance analysis using SHAP
7. Model saving for future use

## Key Data Issues Found

The dataset showed zero missing values on the surface, but a closer look revealed real data quality problems:

- 172 patients had Cholesterol recorded as 0, which is not medically possible and represents missing data. These were replaced with the median value instead of being dropped, to avoid losing 19% of the dataset.
- 1 patient had RestingBP recorded as 0, which was removed.
- 13 records had negative Oldpeak values, which were corrected to 0.
- Outliers in Cholesterol, RestingBP, MaxHR, and Oldpeak were handled using the IQR method (capping instead of removing).

## Models Used

- **Logistic Regression** - used as a baseline model, simple and interpretable
- **Random Forest** - an ensemble of decision trees, captures non-linear patterns
- **XGBoost** - a gradient boosting model that builds trees sequentially to correct errors

All three models were trained and compared using 5-fold cross-validation before final evaluation on a held-out test set.

## Results

| Model | Test Accuracy | ROC-AUC |
|---|---|---|
| Logistic Regression | 88.04% | 0.941 |
| Random Forest | 86.96% | 0.934 |
| XGBoost | 85.87% | 0.923 |

Logistic Regression was selected as the final model. Although Random Forest had a marginally higher cross-validation score during training, Logistic Regression generalized better on unseen test data, achieving the highest accuracy and ROC-AUC.

## Key Insights from SHAP Analysis

SHAP values were used to understand which features influenced the model's predictions the most:

- ST_Slope was the strongest predictor - a flat or downward slope was associated with a higher risk of heart disease
- Chest pain type played a major role, with asymptomatic chest pain showing the highest association with disease
- Exercise-induced angina and fasting blood sugar were also significant contributors

These findings align with established clinical understanding of heart disease risk factors.

## Tech Stack

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, SHAP