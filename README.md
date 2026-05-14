# Customer Churn Prediction — IBM Telco Dataset

A binary classification project that predicts which telecom customers are likely to cancel their subscription, enabling the business to take proactive retention action before churn occurs.

**Tools:** Python · pandas · scikit-learn · matplotlib · seaborn  
**Models:** Logistic Regression · Random Forest  
**Dataset:** IBM Telco Customer Churn — 7,043 customers · 21 features

---

## Project Overview

Customer churn is one of the most costly problems in subscription-based businesses. Acquiring a new customer costs 5-7x more than retaining an existing one.

This project builds a binary classification model using real telecom customer data to identify at-risk customers before they leave, enabling targeted retention campaigns that reduce cost and protect revenue.

**Business Question:** Which customers are most likely to cancel their subscription, and what is driving the decision?

---

## Results

| Model | Accuracy | ROC-AUC | CV Mean |
|---|---|---|---|
| **Logistic Regression** | **80.62%** | **0.8418** | 80.44% +/- 1.41% |
| Random Forest | 79.91% | 0.8400 | 79.69% +/- 1.28% |

Logistic Regression is the recommended model — marginally higher accuracy and AUC, consistent cross-validation performance, and more interpretable for business stakeholders.

### Logistic Regression — Classification Report

| Class | Precision | Recall | F1-Score |
|---|---|---|---|
| Retained | 0.85 | 0.89 | 0.87 |
| Churned | 0.66 | 0.56 | 0.61 |

### Random Forest — Classification Report

| Class | Precision | Recall | F1-Score |
|---|---|---|---|
| Retained | 0.84 | 0.90 | 0.87 |
| Churned | 0.66 | 0.51 | 0.57 |

---

## Top 5 Churn Predictors

| Feature | Importance Score |
|---|---|
| Tenure | 0.1662 |
| Total Charges | 0.1558 |
| Monthly Charges | 0.1216 |
| Tech Support | 0.0796 |
| Online Security | 0.0684 |

---

## Key Findings

- Customers with shorter tenure are significantly more likely to churn — the first 12 months are the highest risk period
- Higher monthly charges increase churn risk, but total charges shows the opposite — longer customers spend more overall and are less likely to leave
- Customers without tech support or online security are at higher churn risk — these services increase stickiness
- Month-to-month contract customers churn at roughly 3x the rate of two-year contract customers

### High-Risk Segments

| Segment | Recommended Action |
|---|---|
| Month-to-month contracts | Offer annual plan discounts at 3, 6 and 9 month marks |
| Tenure under 12 months | Early onboarding and engagement program |
| No tech support or online security | Bundle these into retention offers |
| Fibre optic customers | Investigate service quality — high churn despite premium pricing |
| Electronic check payment | Offer autopay incentives |

---

## How to Run

**Google Colab** — open the notebook directly, dataset loads automatically from a public URL.

**Local**
```bash
git clone https://github.com/avnoor1/customer-churn-prediction.git
cd customer-churn-prediction
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook customer_churn_prediction.ipynb
```

---

## Dataset

IBM Telco Customer Churn — publicly available via the IBM GitHub repository.  
7,043 customers · 21 features covering demographics, account information and service usage.

---

## Author

**Avnoor Thind**  
Master of Business Analytics (Data Science) — La Trobe University  
[LinkedIn](https://www.linkedin.com/in/avnoor-thind-63ba1219b) · [GitHub](https://github.com/avnoor1)
