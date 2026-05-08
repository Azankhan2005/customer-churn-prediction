# 🏦 Customer Churn Prediction — Bank Customers

Predicting which bank customers are likely to leave using supervised machine learning.

## 📊 Dataset
- **Source:** Churn Modelling Dataset
- **Size:** 10,000 customers × 14 features
- **Target:** `Exited` (1 = churned, 0 = stayed)

## 🔬 Features Used
| Feature | Type | Description |
|---------|------|-------------|
| CreditScore | Numeric | Customer credit score |
| Geography | Categorical (OHE) | Country: France, Germany, Spain |
| Gender | Categorical (LE) | Male / Female |
| Age | Numeric | Customer age |
| Tenure | Numeric | Years with the bank |
| Balance | Numeric | Account balance |
| NumOfProducts | Numeric | Number of bank products |
| HasCrCard | Binary | Has credit card? |
| IsActiveMember | Binary | Is active member? |
| EstimatedSalary | Numeric | Estimated annual salary |

## 🤖 Models Trained
- Logistic Regression (baseline)
- **Random Forest** ✅
- **Gradient Boosting** 🏆 (best performer)

## 📈 Results
| Model | Accuracy | ROC-AUC |
|-------|----------|---------|
| Logistic Regression | ~81% | ~0.77 |
| Random Forest | ~86% | ~0.86 |
| Gradient Boosting | ~87% | ~0.87 |

## 🔑 Key Insights
1. **Age** is the most important churn predictor
2. **Inactive members** churn at far higher rates
3. **German customers** churn at ~32% vs ~16% elsewhere
4. Customers with **only 1 product** are high-risk

## 🚀 How to Run

```bash
git clone <your-repo-url>
cd churn_prediction_repo
pip install -r requirements.txt
jupyter notebook customer_churn_prediction.ipynb
```

## 📦 Requirements
See `requirements.txt`
