# Credit Scoring Model

## Project Overview
This project was completed as part of the CodeAlpha Machine Learning Internship. It uses machine learning to predict whether a person has good or bad credit risk based on the German Credit dataset.

## Dataset
- **Dataset:** German Credit Dataset
- **Source:** OpenML
- **Records:** 1,000
- **Features:** 20
- **Target:** Good or Bad credit risk

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Google Colab

## Machine Learning Models
Three models were trained and compared:
1. Logistic Regression
2. Random Forest
3. Tuned Random Forest

## Model Performance

| Model | Accuracy | Bad Recall | Bad F1-score |
|---|---:|---:|---:|
| Logistic Regression | 70.5% | 45% | 48% |
| Random Forest | 73.5% | 35% | 44% |
| Tuned Random Forest | 70.5% | 53% | 52% |

The tuned Random Forest achieved better recall for the bad-credit class than the original Random Forest model.

## Project Workflow
1. Loaded and explored the dataset.
2. Separated features and target.
3. Preprocessed numerical and categorical data.
4. Trained multiple machine learning models.
5. Evaluated models using accuracy, precision, recall, F1-score, and confusion matrices.
6. Compared model performance.
7. Saved and tested the final model pipeline.

## Project Files
- `Credit_Scoring_Model.ipynb` — Jupyter notebook containing the project code.
- `credit_scoring_model.pkl` — Saved machine learning pipeline.

## How to Run
1. Download or clone this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.

The tuned Random Forest achieved a ROC-AUC score of 0.782, indicating a reasonable ability to distinguish between good-credit and bad-credit cases.
4. Install the required Python libraries if needed.
5. Run the notebook cells in order.

## Disclaimer
This project is for educational purposes only and should not be used to make real-world lending decisions.
