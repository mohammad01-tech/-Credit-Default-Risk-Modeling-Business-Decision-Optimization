# 🏦 Credit Default Risk Modeling & Business Decision Optimization

---

## 📌 Project Overview

This project builds an **end-to-end credit risk modeling system** to predict customer default and optimize lending decisions.

The solution combines:

-  Machine Learning models  
-  Statistical validation  
-  Business decision strategies  
-  Expected loss optimization  

 **Goal:** Minimize financial risk while maximizing loan approvals

---

##  Business Problem

A financial institution is experiencing a steady increase in credit card defaults, leading to rising financial losses and increased risk exposure. Traditional rule-based credit approval systems are no longer sufficient to accurately assess customer risk, especially with a growing and diverse customer base.

The bank needs a data-driven solution to proactively manage credit risk by analyzing customer demographics, credit behavior, and repayment history. The objective is not only to predict potential defaulters but also to support smarter lending decisions that balance profitability with risk control.

Key challenges include:

Predict which customers are likely to default in the next billing cycle
Identify high-risk customer segments based on behavioral and financial patterns
Optimize approval and rejection decisions using probability-based risk scoring
Minimize expected financial losses while maintaining a healthy approval rate
Improve overall credit portfolio quality through data-driven insights

-  The ultimate goal is to build a robust credit risk framework that enables the institution to make informed, scalable, and profitable lending decisions.

---

##  Dataset

-  **Source:** UCI Credit Card Dataset  
-  **Records:** 30,000 customers  
-  **Features:** 25 variables  
-  **Target:** `default.payment.next.month`  

###  Key Insights:

- Default rate: **22.12%**  
- No missing values  
- Includes:
  - Demographics  
  - Credit usage  
  - Repayment history  

---

##  Data Preprocessing

- Removed irrelevant feature: `ID`  
- Cleaned categorical variables (`EDUCATION`, `MARRIAGE`)  
- Applied **One-Hot Encoding**  
- Created new feature:
  -  **Credit Utilization Ratio**

---

##  Exploratory Data Analysis (EDA)

###  Key Findings:

- `PAY_0` (repayment delay) is the **strongest predictor**  
- Lower credit limit → higher default risk  
- Higher utilization → increased risk  
- Older customers show slightly higher default probability  

![](images/default_vs_pay_delay.png)
![](images/output.png)
![](images/roc_curve.png)
---

##  Statistical Validation

Performed statistical tests to validate insights:

- ✅ **Chi-Square Test** → Strong dependency with default  
- ✅ **Correlation Analysis**  
- ✅ **T-Test** → Significant differences between groups  

 Confirms that patterns are **statistically significant**

---

##  Models Used

### 🔹 Logistic Regression (Baseline)

- Accuracy: ~80%  
- ROC-AUC: ~0.72  
- Recall (Default): ❌ 25%  

---

### 🔹 Decision Tree

- Applied pruning  
- Improved interpretability  
- Limited recall improvement  

---

### 🔹 Random Forest (Final Model)

| Metric     | Value   |
|------------|--------|
| Accuracy   | ~77%   |
| Recall     | ~59% ✅ |
| Precision  | ~0.48  |


##  Model Comparison

| Model | Accuracy | Recall |
|------|--------|--------|
| Logistic Regression | 0.80 | 0.25 |
| Decision Tree | 0.78 | 0.57 |
| Random Forest | 0.77 | 0.59 |

## 🏆 Final Model Selection

Random Forest was selected as the final model because it achieved the highest recall (~59%), making it most effective in identifying high-risk customers, which is critical in credit risk applications.
---

##  Model Optimization

### 🔹 Hyperparameter Tuning

Used `GridSearchCV`:

- `max_depth = 6`  
- `n_estimators = 100`  

---

### 🔹 Cross-Validation

- ROC-AUC ≈ **0.77**  

  Ensures model robustness and generalization

---

##  Feature Importance

###  Top Predictors:

- `PAY_0` (repayment delay) 🔥  
- `BILL_AMT1`  
- `LIMIT_BAL`  
- `AGE`  

 **Key Insight:**  
Past repayment behavior is the strongest indicator of default

![](images/features.png)

---

##  Threshold Optimization (Key Highlight)

Default threshold (**0.5**) resulted in poor recall.

###  Optimized Threshold = **0.3**

| Metric   | Before | After |
|----------|--------|-------|
| Recall   | 0.25   | 0.47+ |
| Accuracy | 0.81   | 0.80  |

  Significantly improved detection of risky customers

---

##  Business Decision Strategy

###  Decision Rule:

- If **Probability ≥ Threshold** → ❌ Reject  
- Else → ✅ Approve  

###  Outcome:

- Reduced risky approvals  
- Improved credit allocation  
- Data-driven decision-making  

---

##  Expected Loss Analysis

###  Formula:
          Expected Loss = PD × Credit Limit × LGD

Where:
- **PD** = Probability of Default  
- **LGD** = Loss Given Default  

### ✅ Result:

- Significant reduction in financial risk  
- Improved decision accuracy  

---
## 💡 Business Impact

- Improved default detection from 25% → 59%
- Reduced expected financial loss
- Enabled data-driven credit approval decisions
- Identified key risk drivers (repayment behavior)

## 🚀 Key Learnings

- Importance of **recall in risk problems**  
- Handling **imbalanced datasets**  
- Trade-off between **precision & recall**  
- Business impact of ML models  
- **Threshold tuning > model change**  

---

## 📂 Project Structure

![](images/1.png)

---



**Built an end-to-end Credit Default Risk Model on 30K+ customers using Logistic Regression, Decision Tree, and Random Forest, improving default detection from 25% to 59%. Applied threshold optimization and expected loss analysis to reduce financial risk and enable data-driven credit decisions.**

---