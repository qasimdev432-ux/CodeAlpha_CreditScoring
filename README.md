# Credit Scoring Model Using Machine Learning

## Project Overview

This project was developed as part of the **CodeAlpha Machine Learning Internship**. It uses machine learning techniques to predict whether a person has good or bad credit risk based on financial information from the German Credit Dataset.

The project includes data preprocessing, feature engineering, model training, evaluation, model comparison, and saving the final trained model.

## Dataset

- **Dataset:** German Credit Dataset
- **Source:** OpenML
- **Total Records:** 1,000
- **Original Features:** 20
- **Features After Engineering:** 23
- **Target Variable:** Credit Risk (`good` or `bad`)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Google Colab

## Project Workflow

1. Data loading and exploration.
2. Data cleaning and preprocessing.
3. Numerical feature scaling.
4. Categorical feature encoding using One-Hot Encoding.
5. Feature engineering.
6. Model training and comparison.
7. Hyperparameter tuning.
8. Model evaluation using accuracy, precision, recall, F1-score, confusion matrix, and ROC-AUC.
9. Saving and testing the final model pipeline.

## Feature Engineering

Three additional features were created using the existing dataset:

1. **credit_duration_ratio:** Credit amount divided by loan duration.
2. **positive_credit_history:** A binary indicator based on whether the credit history is labelled `existing paid`.
3. **credit_load:** Existing credits divided by number of dependents, with zero dependents handled safely.

These features increased the dataset from 20 to 23 features.

## Machine Learning Models

The following models were trained and compared:

1. Logistic Regression
2. Random Forest Classifier
3. Tuned Random Forest Classifier
4. Feature-Engineered Random Forest Classifier

## Model Performance

The final feature-engineered Random Forest achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 74.0% |
| Bad Credit Precision | 57% |
| Bad Credit Recall | 53% |
| Bad Credit F1-score | 55% |
| Good Credit Precision | 81% |
| Good Credit Recall | 83% |
| Good Credit F1-score | 82% |
| ROC-AUC | 0.787 |

### Model Comparison

| Model | Accuracy |
|---|---:|
| Logistic Regression | 70.5% |
| Random Forest | 73.5% |
| Tuned Random Forest | 70.5% |
| Feature-Engineered Random Forest | 74.0% |

Feature engineering improved the model's accuracy from 70.5% to 74.0% and ROC-AUC from 0.782 to 0.787 compared with the tuned Random Forest.

## ROC Curve

The ROC curve was used to evaluate the model's ability to distinguish between good-credit and bad-credit cases across different classification thresholds.

The final model achieved a **ROC-AUC score of 0.787**.

## Project Files

- `Credit_Scoring_Model.ipynb` — Complete project notebook containing code, preprocessing, feature engineering, training, and evaluation.
- `credit_scoring_model.pkl` — Saved feature-engineered machine learning pipeline.

## How to Run the Project

1. Clone or download this repository.
2. Open `Credit_Scoring_Model.ipynb` in Google Colab or Jupyter Notebook.
3
