# Model Card: D2C Churn Prediction (60-Day)

## 1. Intended Use
* **Primary Purpose:** To predict the probability that an existing customer will churn within the next 60 days.
* **Target Audience:** The Marketing and Customer Success teams, to prioritize proactive retention campaigns and white-glove support outreach.
* **Out of Scope:** This model should *not* be used to completely automate high-value discount distribution without human oversight, nor should it be used to restrict support resources for "guaranteed to churn" customers.

## 2. Data Used
* **Sources:** Historical snapshots of customer demographics, order history, support tickets, and web/app activity.
* **Leakage Prevention:** All temporal data (e.g., `snapshot_date`) was strictly dropped before training to ensure the model only learns from past behaviour, not future outcomes.

## 3. Model Approach & Performance
* **Architecture:** Random Forest Classifier. Chosen for its ability to handle non-linear relationships and provide clear feature importance.
* **Performance Metrics:** The model achieved an ROC-AUC score of ~0.76 on validation data, successfully beating the baseline Logistic Regression model. 
* **Threshold Tuning:** The default classification threshold of 0.50 resulted in a low recall (missing too many churners). The threshold was manually adjusted to 0.40 to prioritize recall and ensure fewer at-risk customers slip through the cracks.

## 4. Limitations & Ethical Risks
* **Limitations:** The model struggles with "Silent Churners"—high-spending customers who churn without ever submitting a support ticket. It also occasionally misses high-friction "Whales".
* **Ethical Risks:** If the model inadvertently relies heavily on demographic proxies (like `skin_type`), it could result in unequal distribution of retention discounts, treating certain demographics less favourably.

## 5. Monitoring Needs
* **Data Drift:** Track average `total_spend` and `total_tickets` month-over-month. If the overarching economy changes, spending patterns will drift, degrading model accuracy.
* **Prediction Drift:** Monitor the percentage of customers classified as "High Risk". If it suddenly jumps from 20% to 50%, the model must be paused and retrained.