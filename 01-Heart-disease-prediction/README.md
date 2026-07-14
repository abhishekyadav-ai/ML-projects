# Heart Disease Prediction using Decision Trees

A machine learning project that predicts the presence of heart disease using the Cleveland Heart Disease dataset from the UCI Machine Learning Repository.

The project focuses on building an interpretable Decision Tree classifier while demonstrating the complete machine learning workflow, including data preprocessing, model training, pruning, cross-validation, and evaluation.

---

## Dataset

This project uses the **Cleveland Heart Disease** dataset from the UCI Machine Learning Repository.


- **Dataset:** Cleveland Heart Disease Dataset
- **Source:** https://archive.ics.uci.edu/dataset/45/heart+disease

The dataset contains **303 patient records** with **13 clinical features** commonly used for heart disease classification. The target variable indicates the presence or absence of heart disease.

---

## Project Workflow

- Importing and exploring the dataset
- Understanding feature distributions
- Identifying and handling missing values
- Splitting features and target labels
- One-Hot Encoding categorical variables
- Building a preliminary Decision Tree
- Cost-Complexity Pruning
- Selecting the optimal `ccp_alpha` using Cross-Validation
- Training the final Decision Tree
- Evaluating model performance
- Interpreting the resulting Decision Tree

---

## Project Structure

```
01-Heart-disease-prediction
│
├── heart+disease/
│   └── processed.cleveland.data
│tentReference[oaicite:1]{index=1}
├── heart_disease_prediction.ipynb
└── README.md
```

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## Machine Learning Concepts Covered

- Exploratory Data Analysis (EDA)
- Missing Value Handling
- Feature Engineering
- One-Hot Encoding
- Decision Tree Classification
- Cost-Complexity Pruning
- Cross-Validation
- Model Evaluation

---

## Objective

The objective of this project is to understand the complete workflow of building an interpretable Decision Tree classifier, from data preprocessing to model evaluation, while learning the importance of pruning and cross-validation for improving generalization.

---
