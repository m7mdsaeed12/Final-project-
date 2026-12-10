# 📊 Customer Churn Prediction & Retention Analytics (`ChurnAnalytics-DS`)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange?logo=scikit-learn)
![Pandas](https://img.shields.io/badge/Library-Pandas-150458?logo=pandas)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📌 1. Project Overview & Objectives
**Customer Churn** is one of the most critical metrics for telecom and subscription-based companies. Retaining an existing customer is significantly cheaper than acquiring a new one.

This project aims to:
- **Analyze customer behavioral patterns** using Exploratory Data Analysis (EDA).
- **Identify root causes of customer churn** across contract types, payment methods, and service tiers.
- **Build & Evaluate Predictive Machine Learning Models** to detect high-risk customers before they cancel.
- **Provide Actionable Business & Retention Recommendations** for customer service and marketing teams.

---

## 📂 2. Project Architecture & Notebook Workflow
The main analysis is executed inside [`KKBox_Customer_Churn_Prediction.ipynb`](./KKBox_Customer_Churn_Prediction.ipynb), structured into the following key phases:

1. **Data Preprocessing & Cleaning:**
   - Handling missing values in `TotalCharges`.
   - Data type conversions and binary/one-hot encoding.
   - Outlier inspection and feature scaling.
2. **Exploratory Data Analysis (EDA):**
   - Churn rate distributions.
   - Univariate and bivariate relationships (Tenure, Monthly Charges, Internet Service, Contract Type vs. Churn).
   - Correlation matrix & feature relationships.
3. **Machine Learning Modeling:**
   - Logistic Regression (Baseline Model).
   - Random Forest Classifier (Ensemble Model).
   - Gradient Boosting / XGBoost Classifier.
   - Model Evaluation using Accuracy, Precision, Recall, F1-Score, Confusion Matrix, and ROC-AUC Curve.
4. **Model Interpretation & Feature Importance:**
   - Key drivers of churn (e.g., Month-to-month contracts, Fiber optic service, Tenure length).
5. **Retention Dashboard Simulation & Strategic Recommendations:**
   - Customer segmentation based on churn probability.
   - Targeted retention strategies for decision-makers.

---

## 🛠️ 3. Technologies & Libraries Used
- **Programming Language:** Python 3.10+
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn
- **Notebook Environment:** Jupyter Notebook / Google Colab

---

## 👥 4. Team Members & Contributions

| # | Name (الاسم) | Email (البريد الإلكتروني) | Phone (رقم الهاتف) | Role |
|---|---|---|---|---|
| 1 | **Mohamed Saeed** (محمد سعيد) | `saeedm308@gmail.com` | `01211915165` | Team Leader / Data Scientist |
| 2 | **Ahmed Sameh** (أحمد سامح) | `ahmedlila.dev@gmail.com` | `01066156547` | Data Engineer / Analyst |
| 3 | **Youssef Hany** (يوسف هاني) | `214ucph@gmail.com` | `01118921272` | ML Engineer |
| 4 | **Mahmoud Mounir** (محمود منير) | `UGN_942@tnu.edu.eg` | `01223491976` | Data Analyst |
| 5 | **Ahmed Attia Elkazaz** (أحمد عطيه القزاز) | `ahmedelkazaz189@gmail.com` | `01090047889` | Business / Technical Documentation |
| 6 | **Ziad Taha** (زياد طه) | — | `+20 12 03860993` | BI / Dashboard Specialist |

---

## 🚀 5. How to Run the Notebook
1. **Clone the repository:**
   ```bash
   git clone https://github.com/m7mdsaeed12/Final-project-.git
   cd ChurnAnalytics-DS
   ```
2. **Install required dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook KKBox_Customer_Churn_Prediction.ipynb
   ```

---

## 💡 6. Key Business Recommendations
- **Incentivize Long-Term Contracts:** Transition month-to-month subscribers to 1-year/2-year plans with discounts.
- **Proactive Onboarding for New Customers:** Focus on the first 12 months (highest churn risk period).
- **Service Quality & Pricing Adjustments:** Address high churn in Fiber Optic users by reviewing pricing/service stability.
- **Automated Payment Encouragement:** Encourage Credit Card / Bank Transfer auto-pay over electronic checks.
