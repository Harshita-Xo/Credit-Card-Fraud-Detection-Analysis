# Credit-Card-Fraud-Detection-Analysis

## Overview

This project is an introductory machine learning analysis of credit card transactions. It explores legitimate and fraudulent transactions, handles class imbalance using under-sampling, and builds a Logistic Regression model for fraud classification.

The project was developed in Python using Google Colab.

## Objective

The main objectives of this project are:

- Explore and understand the transaction dataset
- Check the quality and structure of the data
- Analyze legitimate and fraudulent transactions
- Understand class imbalance in fraud data
- Create a balanced dataset using under-sampling
- Build a Logistic Regression classification model
- Evaluate the model using multiple classification metrics

## Dataset

The dataset contains:

- **284,807 transactions**
- **31 columns**
- **30 input features**
- **1 target variable (`Class`)**

The target variable represents:

- `0` — Legitimate transaction
- `1` — Fraudulent transaction

The original dataset contains:

- **284,315 legitimate transactions**
- **492 fraudulent transactions**

This makes the dataset highly imbalanced.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

### 1. Data Loading

Loaded the credit card transaction dataset using Pandas.

### 2. Data Exploration

Examined the dataset using:

- `head()`
- `tail()`
- `info()`
- `describe()`

### 3. Data Quality Checks

Checked the dataset for:

- Missing values
- Duplicate records
- Data structure and data types

### 4. Fraud Analysis

Analyzed the distribution of legitimate and fraudulent transactions and compared their characteristics.

### 5. Handling Class Imbalance

Used under-sampling to create a balanced dataset by selecting **492 legitimate transactions** to match the **492 fraudulent transactions**.

The resulting dataset contains:

- 492 legitimate transactions
- 492 fraudulent transactions
- 984 total transactions

### 6. Feature and Target Preparation

Separated the transaction features from the `Class` target variable.

- `X` — Input features
- `Y` — Target variable

### 7. Train-Test Split

Split the balanced dataset into training and testing data using an **80/20 split**.

### 8. Model Training

Trained a **Logistic Regression** model to classify transactions as legitimate or fraudulent.

### 9. Model Evaluation

Evaluated the model using:

- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-score

## Key Findings

- The original dataset is highly imbalanced, with fraudulent transactions representing a very small portion of the total transactions.
- Under-sampling was used to create a balanced dataset for this classification exercise.
- Logistic Regression was used as a baseline classification model.
- Accuracy was considered together with precision, recall, F1-score, and the confusion matrix to better understand classification performance.

## Important Note

This is an **educational project** created to understand the basic workflow of fraud detection using data analysis and machine learning.

The model is not intended for production fraud detection or real-world transaction decisioning. The balanced dataset was created using under-sampling, so the model results should not be interpreted as production-level performance.

## Repository Structure

```text
credit-card-fraud-detection/
│
├── Credit_Card_Fraud_Detection.ipynb
├── README.md
└── data/
└── credit_data.csv



