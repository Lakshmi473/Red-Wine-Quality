# Basic Machine Learning Pipeline (Kaggle Notebook)

## Overview

This project demonstrates a simple machine learning workflow using a dataset from the Kaggle environment. It focuses on training a classification model and evaluating its accuracy.

This is a beginner-level implementation intended for understanding the core steps in machine learning.

---

## What This Project Does

* Loads dataset dynamically from Kaggle input directory
* Preprocesses data (handling missing values and categorical features)
* Splits data into training and testing sets
* Applies feature scaling
* Trains a Logistic Regression model
* Evaluates model performance using accuracy

---

## Tech Stack

* Python
* NumPy
* Pandas
* Scikit-learn

---

## Workflow

1. **Dataset Loading**

   * Automatically detects and loads the first available dataset file

2. **Preprocessing**

   * Converts categorical data using one-hot encoding
   * Fills missing values

3. **Train-Test Split**

   * Splits data into training and testing sets (80/20)

4. **Feature Scaling**

   * Standardizes features using StandardScaler

5. **Model Training**

   * Uses Logistic Regression with increased iterations

6. **Prediction & Evaluation**

   * Predicts test data
   * Calculates accuracy score

---

## How to Run

1. Open the notebook in Kaggle
2. Add your dataset using “Add Data”
3. Run all cells in order
4. Check the printed accuracy

---

## Limitations

* Automatically selects dataset without validation
* Assumes last column is the target variable
* No feature selection or tuning
* Not suitable for production use

---

## Future Improvements

* Explicit dataset selection
* Better preprocessing pipeline
* Hyperparameter tuning
* Model comparison (Random Forest, SVM)
* Error handling and validation

---

## Author

Lakshmi K M
