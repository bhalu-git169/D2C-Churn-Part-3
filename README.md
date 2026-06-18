# Part 3: Churn Prediction Model & Model Card

## Project Overview
This repository contains Part 3 of the D2C Customer Churn Intelligence Capstone. The objective is to build, evaluate, and interpret a machine learning classifier capable of predicting customers likely to churn in the next 60 days. Strict measures were taken to prevent data leakage by dropping dates and post-snapshot data prior to training.

## Repository Contents
* `churn_model.ipynb`: The primary Jupyter Notebook showing feature preparation, train/validation/test splitting, training a baseline Logistic Regression model, training a stronger Random Forest model, and evaluating metrics.
* `model.pkl`: The serialized Random Forest model artifact.
* `metrics.json`: A JSON file logging the model's performance metrics (ROC-AUC, F1-Scores) and the business-adjusted decision threshold.
* `error_analysis.md`: An analysis of False Positives and False Negatives, the associated business risks, and a review of 10 specific edge-case customers.
* `model_card.md`: A structured document covering the model's intended use, limitations, ethical risks, and monitoring needs.
* `requirements.txt`: Required Python dependencies.

## Instructions to Run
1. Ensure you have Python installed.
2. Clone this repository to your local machine.
3. Install dependencies by running: `pip install -r requirements.txt`
4. Place the raw dataset CSVs (`customers.csv`, `orders.csv`, `support_tickets.csv`, `web_events_snapshot.csv`, `churn_labels.csv`) in the same root directory.
5. Open `churn_model.ipynb` in Jupyter Notebook or Jupyter Lab.
6. Click **Kernel -> Restart & Run All**. This will process the features, split the data, train both models, plot the feature importance, and automatically save `model.pkl` and `metrics.json` to your directory.
