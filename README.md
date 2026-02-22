# 📞 Telco Customer Churn Prediction

## 📌 Project Overview
This project aims to predict customer churn for a telecommunications company using machine learning. By identifying mathematical patterns in customer behavior (such as contract type, tenure, and payment methods), the business can proactively identify at-risk customers and offer incentives to improve retention, directly impacting the company's bottom line.

## 📊 Dataset Summary
The dataset contains information about **7,043 customers**, including:
- **Demographics**: Gender, senior citizen status, partners, and dependents.
- **Services**: Phone service, multiple lines, internet service (DSL, Fiber optic), online security, backup, device protection, tech support, and streaming services.
- **Account Information**: Tenure (months with the company), contract type (Month-to-month, One year, Two year), payment method, and paperless billing.
- **Financials**: Monthly charges and total charges.
- **Target Variable**: `Churn` (whether the customer left in the last month).

## 💡 Key Insights from EDA
- **Contract Type**: Customers on **Month-to-month** contracts have the highest churn rate (~43%), while long-term contracts are significantly more stable.
- **Tenure**: Risk is highest in the first **6-12 months**. If a customer stays past the first year, they are likely to remain loyal for a long time.
- **Payment Method**: Customers using **Electronic Checks** show a higher propensity to churn.
- **Charges**: Higher monthly charges correlate with increased churn risk, especially for Fiber Optic users.

## ⚙️ Methodology & Tools
- **Preprocessing**: 
    - Conversion of `TotalCharges` to numeric.
    - Handling categorical variables (One-Hot Encoding).
    - Robust Scaling of numerical features.
- **Imbalance Handling**: Used **SMOTE** (Synthetic Minority Over-sampling Technique) to balance the churn vs. non-churn classes.
- **Models Used**: 
    - Logistic Regression (Baseline & Optimized)
    - XGBoost (Initial Setup)
- **Selection Metric**: Focused primarily on **Recall** (catching as many churners as possible).

## 🚀 Results
The optimized Logistic Regression model achieved:
- **Recall for Churners**: **~79%** (A significant improvement from the 50% baseline).
- **Overall Accuracy**: **~72%**.
  
*Note: We prioritize Recall over Precision because the business cost of a "False Negative" (unpredicted churn) is typically much higher than a "False Positive" (retention offer to a loyal customer).*

## 🛠️ How to Use
1. **Prerequisites**: Python 3.x, Pandas, Numpy, Scikit-learn, Imbalance-learn, Matplotlib, Seaborn, XGBoost.
2. **Setup**:
   ```bash
   pip install -r requirements.txt # (If available)
   ```
3. **Run**:
   Open `Telco-Analysis.ipynb` in Jupyter or VS Code and execute all cells.
   
---
*Project created for telecommunications retention analysis.*
