# Match Outcome Prediction

## Project Overview

This project was developed as part of a pre-interview assessment to predict match outcomes using historical player performance statistics.

The objective is to build a machine learning classification model capable of forecasting whether a player will **Win** or **Lose** a match based on serving and returning performance metrics.

---

## Dataset

The dataset contains 760 historical match records and includes the following performance variables:

* Percentage First Serve In (%) (PFSI)
* Percentage First Serve Won (%) (PFSW)
* Percentage Second Serve Won (%) (PSSW)
* Percentage First Serve Return Won (%) (PFSRW)
* Percentage Second Serve Return Won (%) (PSSRW)
* Double Faults (DF)
* Aces
* First Serve Speed (FSS)
* Second Serve Speed (SSS)

Target Variable:

* Status (Win / Lose)

---

## Project Workflow

1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Selection
5. Data Preprocessing
6. Model Training
7. Model Evaluation
8. Feature Importance Analysis
9. Match Outcome Prediction

---

## Model

A Random Forest Classifier was used to predict match outcomes.

Reasons for selecting Random Forest:

* Handles structured tabular data effectively
* Robust against overfitting
* Provides feature importance analysis
* Strong predictive performance

---

## Model Performance

Evaluation was conducted using an 80:20 train-test split.

Results:

* Accuracy: 88.82%
* Precision: 0.89
* Recall: 0.89
* F1-Score: 0.89

The confusion matrix indicates balanced performance across both Win and Lose classes.

---

## Key Findings

Feature importance analysis identified the following metrics as the most influential predictors:

1. Percentage First Serve Return Won (%)
2. Percentage First Serve Won (%)
3. Percentage Second Serve Won (%)

The results suggest that overall serving and return effectiveness contribute more significantly to match success than serve speed alone.

---

## New Match Prediction

The trained model was used to predict the outcome of a new match using the following statistics:

* PFSI = 59%
* PFSW = 63%
* PFSRW = 49%
* PSSW = 52%
* PSSRW = 29%
* DF = 1
* Aces = 2
* FSS = 168 km/h
* SSS = 130 km/h

The model generates a predicted match outcome together with the associated prediction probability.

---

## Repository Structure

```text
TASK 3
│
├── Data Task 2.csv
├── Notebook.ipynb
└── README.md
```

---

## Author

Muhammad Danish Aiman Hariss Bin Rosli

