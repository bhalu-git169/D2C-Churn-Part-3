# Error Analysis: Churn Prediction Model

## 1. False Positives (Predicted Churn, Actually Retained)
**Business Risk:** Wasted retention budget. If we blindly send 30% off discounts to these customers, we are cannibalizing our own revenue because they were going to stay anyway. 

**Specific Customer Examples:**
* **CUST00006:** (Prob: 0.40, Spend: $3987, Tickets: 2) - Model flagged them due to support friction, but their high spend indicates strong brand loyalty that outweighed the friction.
* **CUST00027:** (Prob: 0.49, Spend: $2666, Tickets: 1) - Borderline prediction. A single ticket was enough to push them close to the default 0.50 threshold.
* **CUST00048:** (Prob: 0.46, Spend: $2860, Tickets: 1) - Similar to above, slight friction caused a false alarm.
* **CUST00156:** (Prob: 0.45, Spend: $4831, Tickets: 1) - Massive spender. The model may over-penalize support tickets even for "Whale" customers.
* **CUST00191:** (Prob: 0.48, Spend: $945, Tickets: 0) - Lower spend compared to the others. The model likely flagged them due to low engagement/frequency rather than friction.

## 2. False Negatives (Predicted Retained, Actually Churned)
**Business Risk:** Revenue leakage. These are customers who slipped through the cracks. Because the model thought they were safe, the business took no action, resulting in the permanent loss of high-value buyers.

**Specific Customer Examples:**
* **CUST00116:** (Prob: 0.29, Spend: $5635, Tickets: 0) - Huge loss. Zero support tickets made the model think they were happy, but they churned silently. 
* **CUST00188:** (Prob: 0.27, Spend: $5810, Tickets: 3) - Despite 3 support tickets, the model missed this massive spender. This indicates the model might weigh recent purchase activity higher than support friction.
* **CUST00209:** (Prob: 0.34, Spend: $3422, Tickets: 1) - Slipped away under the 0.40 threshold.
* **CUST00377:** (Prob: 0.36, Spend: $2214, Tickets: 0) - Another silent churner with zero tickets.
* **CUST00464:** (Prob: 0.29, Spend: $6495, Tickets: 3) - The most concerning miss. Extremely high spend and high friction, yet a very low churn probability. This proves the model cannot be used as the *only* tool for VIP retention.