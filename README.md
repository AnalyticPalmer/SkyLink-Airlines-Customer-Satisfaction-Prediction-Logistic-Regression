# SkyLink Airlines Customer Satisfaction Prediction

## Project Overview

This capstone project develops an interpretable Machine Learning solution for predicting airline customer satisfaction using Logistic Regression.

SkyLink Airlines currently relies on manual review of customer feedback to determine whether passengers are satisfied with their travel experience. As passenger volumes increase, manual review becomes slow, expensive, and difficult to scale.

The goal of this project is to automate customer satisfaction prediction while maintaining transparency and interpretability through Logistic Regression.

---

## Business Problem

The airline wants to identify customers who are likely to be dissatisfied so that customer service teams can intervene proactively.

Current challenges include:

* Manual review of customer feedback
* Slow decision-making process
* Inconsistent customer classification
* Lack of measurable performance metrics

---

## Project Objectives

* Generate a realistic airline customer satisfaction dataset containing 20,000 passenger records
* Perform Exploratory Data Analysis (EDA)
* Handle missing values using imputation
* Standardize features using StandardScaler
* Train a Logistic Regression classification model
* Optimize model performance using hyperparameter tuning
* Evaluate performance using Recall, Precision, Accuracy, and F1 Score
* Analyze results using a Confusion Matrix
* Interpret feature importance using Logistic Regression coefficients

---

## Dataset Description

The project generates a synthetic airline customer satisfaction dataset with 20,000 records.

### Features

| Feature                 | Description                 |
| ----------------------- | --------------------------- |
| Customer_ID             | Unique passenger identifier |
| Age                     | Passenger age               |
| Gender                  | Male/Female                 |
| Customer_Type           | Loyal or Disloyal customer  |
| Travel_Type             | Business or Personal travel |
| Flight_Distance         | Flight distance in miles    |
| Departure_Delay_Minutes | Departure delay             |
| Arrival_Delay_Minutes   | Arrival delay               |
| Seat_Comfort            | Rating from 1–5             |
| Inflight_Service        | Rating from 1–5             |
| Food_Quality            | Rating from 1–5             |
| Cleanliness             | Rating from 1–5             |
| Wifi_Service            | Rating from 1–5             |
| Satisfaction            | Target Variable (0 or 1)    |

### Target Variable

* 1 = Satisfied
* 0 = Neutral or Dissatisfied

---

## Project Workflow

### Phase 1: Data Engineering & Exploratory Analysis

* Generate synthetic dataset
* Inspect data quality
* Perform descriptive statistics
* Conduct correlation analysis
* Handle missing values
* Encode categorical variables
* Split data into training and testing sets
* Standardize features

### Phase 2: Model Development

* Train baseline Logistic Regression model
* Apply class weighting
* Perform hyperparameter tuning using GridSearchCV
* Optimize regularization parameter (C)
* Train final model

### Phase 3: Model Evaluation

* Generate predictions
* Optimize classification threshold
* Build confusion matrix
* Plot precision-recall curve
* Evaluate model performance

---

## Machine Learning Model

### Algorithm

Logistic Regression

### Why Logistic Regression?

* Interpretable coefficients
* Fast training
* Easy deployment
* Suitable for binary classification
* Business-friendly explanations

---

## Evaluation Metrics

The project evaluates performance using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Precision-Recall Curve

---

## Expected Results

| Metric    | Expected Score |
| --------- | -------------- |
| Accuracy  | ~91%           |
| Precision | ~89%           |
| Recall    | ~92%           |
| F1 Score  | ~90%           |

---

## Feature Importance

Expected strongest positive predictors:

* Inflight Service
* Seat Comfort
* Cleanliness
* Food Quality
* Wifi Service

Expected strongest negative predictors:

* Departure Delay Minutes
* Arrival Delay Minutes

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## Project Structure

```text
SkyLink-Airlines-Customer-Satisfaction/
│
├── Customer_Satisfaction.ipynb
├── airline_customer_satisfaction.csv
├── README.md
├── requirements.txt
└── images/
    ├── confusion_matrix.png
    └── precision_recall_curve.png
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/AnalyticPalmer/SkyLink-Airlines-Customer-Satisfaction-Prediction-Logistic-Regression.git
```

Navigate into the project folder:

```bash
cd SkyLink-Airlines-Customer-Satisfaction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

---

## Business Impact

Before:

* Manual review process
* Slow feedback analysis
* Difficult scaling

After:

* Automated customer classification
* Real-time satisfaction prediction
* Improved customer retention strategy
* Scalable machine learning workflow

---

## Conclusion

This project demonstrates how Logistic Regression can be used to automate airline customer satisfaction prediction while maintaining transparency and interpretability. The solution provides actionable insights that can help airlines improve customer experience and operational efficiency.
