#  Credit Default Risk Modeling & Decision Optimization

##  Business Problem

Financial institutions face significant financial losses due to customers failing to repay credit obligations. Traditional approval systems often rely on static rules, which are not sufficient to accurately identify high-risk customers.

The challenge is not only to predict whether a customer will default, but to quantify **how risky each customer is**, and use that information to make better credit decisions.

---

##  Objective

This project aims to build a data-driven credit risk framework that:

- Predicts the **Probability of Default (PD)** for each customer  
- Identifies **high-risk customer segments**  
- Improves detection of potential defaulters  
- Optimizes approval decisions using threshold tuning  
- Minimizes **expected financial loss**  

---

##  Business Value

The solution enables financial institutions to:

- Reduce credit losses by identifying risky customers early  
- Make smarter approval/rejection decisions  
- Balance risk vs revenue using threshold optimization  
- Implement a **risk-based customer segmentation strategy**  

---

##  Analytical Approach

The project follows an end-to-end workflow:

1. Exploratory Data Analysis (EDA)  
2. Statistical validation of risk factors  
3. Predictive modeling (Logistic Regression, Decision Tree, Random Forest)  
4. Model evaluation and comparison  
5. Threshold optimization for decision-making  
6. Expected loss calculation and business strategy formulation  

---

##  Key Outcome

A machine learning-based credit risk model was developed that improves detection of defaulters and reduces expected financial loss by approximately **40%** through optimized decision thresholds. 

---

##  Dataset Overview

- **Dataset:** UCI Credit Card Default Dataset  
- **Total Customers:** 30,000  

### Features

- **Demographics:** AGE, SEX, EDUCATION  
- **Financials:** LIMIT_BAL, BILL_AMT  
- **Behavior:** PAY_X (repayment history)  

###  Target Variable

- **default.payment.next.month**
  - `1 = Default`
  - `0 = No Default`

---

##  Data Preparation & Feature Engineering

### ✔ Data Cleaning

- Corrected invalid categories in:
  - EDUCATION  
  - MARRIAGE  
- Removed unnecessary column:
  - ID  

### ✔ Feature Engineering

- Created **Utilization Ratio**  
utilization = BILL_AMT1 / LIMIT_BAL

- Handled outliers using capping  

### ✔ Encoding

- Applied one-hot encoding for:
  - SEX  
  - EDUCATION  
  - MARRIAGE  

---

##  Statistical Risk Validation

### 🔹 Repayment Behavior (PAY_0)

- Strong association with default  
- Chi-square test → **p-value ≈ 0**  

 Delayed payments → higher default risk  

![Repayment Behavior](images/default_vs_pay_delay.png)
---

### 🔹 Credit Limit (LIMIT_BAL)

- Correlation with default: **-0.15**  

 Higher limit → lower risk  

![Credit Limit vs Default Rate](images/CREDITLIMITSYSTEM.png)
---

### 🔹 Utilization Ratio

- Positive correlation with default  

 Higher usage → higher risk  
![](images/CREDIT_UTILIZATION_SEGMENT.png)
---

### 🔹 T-Test

- Significant difference between defaulters & non-defaulters  

 Financial strength matters  

## Model Development & Evaluation

| Model                         | Accuracy | Recall (Defaulters) | ROC-AUC |
| ----------------------------- | -------- | ------------------- | ------- |
| Logistic Regression           | ~80%     | ~25%                | ~0.72   |
| Decision Tree (Baseline)      | ~72%     | ~40%                | —       |
| Decision Tree (Pruned)        | ~82%     | ~36%                | —       |
| Decision Tree (Balanced)      | ~76–78%  | ~56–57%             | —       |
| ✅ Random Forest (Final Model) | ~77%     | ~59%                | ~0.77   |

![](images/roc_curve2.png)
##  Key Insight

- Accuracy alone is misleading  
- Recall is critical in risk modeling  

---

##  Key Drivers of Default Risk

![](images/features.png)

### Top Features (Random Forest)

- PAY_0 (Repayment delay)  
- BILL_AMT1  
- AGE  
- LIMIT_BAL  
- Payment history variables  

 **Insight:** Repayment behavior is the strongest predictor  

---

## Threshold Optimization

Default threshold (0.5) was not optimal.

| Threshold | Recall | Business Impact |
|----------|--------|----------------|
| 0.5      | Low    | Misses defaulters |
| 0.3      | Medium | Balanced |
| 0.2      | High   | Better risk detection |

 Lower threshold → better identification of risky customers  

## 💰 Expected Loss Estimation

### Formula
  Expected Loss = PD × Exposure × LGD

 
### Where:

- **PD** = Probability of Default  
- **Exposure** = LIMIT_BAL  
- **LGD** = 50%  

### Results

| Scenario | Expected Loss |
|----------|-------------|
| Threshold = 0.3 | ~6.19 Million |
| Threshold = 0.2 | ~3.74 Million |

 ~40% reduction in expected loss  

---

##  Business Decision Framework

### Risk-Based Segmentation

| Risk Level | PD Range | Action |
|-----------|---------|--------|
| Low       | < 0.2   | Approve |
| Medium    | 0.2–0.6 | Conditional Approval |
| High      | > 0.6   | Reject |

---

###  Strategy Insights

- Prioritize recall over accuracy  
- Lower thresholds reduce losses  
- Use tiered decision-making instead of binary approval  

##  Final Model Selection

###  - Random Forest

**Why?**

- Highest recall (~59%)  
- Strong ROC-AUC (~0.77)  
- Stable performance  

👉 Best for risk-sensitive decision making  

---

##  Final Recommendations

- Deploy Random Forest model  
- Use optimized threshold (0.2 – 0.3)  
- Implement risk-based approval system  

### Continuously Monitor:

- Model performance  
- Default trends  
- Data drift  

---

##  Project Impact

- ✔ Improved detection of high-risk customers  
- ✔ Reduced expected loss by ~40%  
- ✔ Built an end-to-end decision system  

---

##  Final Summary

A machine learning-based credit risk model was developed to improve default detection and optimize lending decisions. By combining predictive modeling with threshold optimization and business rules, the system significantly reduces financial risk while enabling smarter approvals.  