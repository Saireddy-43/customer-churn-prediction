# Customer Churn Prediction Using Machine Learning

## 1. Project Overview

This project predicts whether a telecommunications customer is likely to leave the company (Churn) using Machine Learning algorithms.

The main objective is to identify customers who may leave and help businesses improve customer retention.

## 2. Dataset

- Dataset: IBM Telco Customer Churn
- Source: [Kaggle Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- Target variable: Churn
- 0 = No Churn
- 1 = Churn

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

## 4. Machine Learning Algorithms

1. Logistic Regression
2. Decision Tree
3. Support Vector Machine (SVM)

## 5. Project Workflow

1. Data Understanding
2. Exploratory Data Analysis (EDA)
3. Data Cleaning and Preprocessing
4. Missing Value Handling
5. Categorical Feature Encoding
6. Feature Scaling using StandardScaler
7. Train-Test Split
8. Model Training
9. Model Evaluation
10. Hyperparameter Tuning using Pipeline and GridSearchCV
11. Customer Churn Prediction

## 6. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

### Original vs Tuned Logistic Regression

| Metric | Original | Tuned |
|---|---:|---:|
| Accuracy | 80.34% | 74.45% |
| Precision | 65.30% | 51.22% |
| Recall | 55.35% | 78.34% |
| F1 Score | 59.91% | 61.95% |

The tuned model improved Recall and F1 Score compared with the original Logistic Regression model.

## 7. Hyperparameter Tuning

GridSearchCV with 5-fold cross-validation was used to tune Logistic Regression.

Parameters:
- C
- class_weight
- solver

F1 Score was used as the model selection metric.

## 8. Sample Prediction

The saved model was used to predict a customer's churn probability.

Example:
- Prediction: No Churn
- Stay Probability: 88.98%
- Churn Probability: 11.02%

## 9. Project Structure

```text
customer-churn-prediction/
│
├── data/
├── 01_data_understanding.ipynb
├── 02_exploratory_data_analysis.ipynb
├── 03_data_preprocessing.ipynb
├── 04_logistic_regression.ipynb
├── 05_decision_tree.ipynb
├── 06_svm.ipynb
├── 07_model_comparison.ipynb
├── 08_logistic_regression_tuning.ipynb
├── 09_new_customer_prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## 10. How to Run

1. Clone this repository.
2. Install the required libraries using `pip install -r requirements.txt`.
3. Download the dataset from Kaggle.
4. Place the dataset in the data folder.
5. Run the Jupyter notebooks in numerical order.

## 11. Conclusion

This project demonstrates how machine learning classification algorithms can be used to predict customer churn. It includes data preprocessing, model comparison, hyperparameter tuning, and predictions on customer data.