# Heart Disease Classification

Predicting whether a patient has heart disease from 13 clinical measurements (age, sex, chest pain type, cholesterol, max heart rate, etc.) using scikit-learn.

## Results

| Model | Accuracy |
|---|---|
| Logistic Regression (tuned) | ~88.5% test, ~85% 5-fold CV |

- Recall for the disease class: ~0.93 (cross-validated), which matters because missing a sick patient is worse than a false alarm.
- The original goal of 95% accuracy was not reached. With only 303 patients that target is probably unrealistic.
- Most important features: chest pain type, sex, exercise-induced angina, number of major vessels, thalium stress result.

## What's in the notebook

1. Problem definition
2. Data and data dictionary
3. Exploratory data analysis
4. Modelling: Logistic Regression, KNN, Random Forest
5. Hyperparameter tuning (RandomizedSearchCV, GridSearchCV)
6. Evaluation: ROC/AUC, confusion matrix, precision, recall, F1, cross-validation
7. Feature scaling with a Pipeline
8. Saving the model with joblib
9. Conclusion, limitations and next steps

## Data

Cleveland heart disease data from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/heart+Disease), also available on [Kaggle](https://www.kaggle.com/datasets/sumaiyatasmeem/heart-disease-classification-dataset).

## How to run

```bash
pip install -r requirements.txt
jupyter notebook end-to-end-heart-disease-classification.ipynb
```

Make sure `heart-disease.csv` is in the same folder as the notebook.

## Acknowledgement

This project was completed while following the Zero To Mastery "Complete AI, Machine Learning and Data Science" course.
