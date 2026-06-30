# 👨‍💼 Employee Attrition Prediction using Machine Learning

> **Predict employee attrition, identify key resignation factors, estimate business impact, and provide actionable HR retention strategies using Machine Learning, Explainable AI (SHAP), and Power BI.**

---

## 📌 Project Overview

Employee attrition is a major challenge for organizations, leading to increased recruitment costs, loss of experienced talent, and reduced productivity. This project leverages Machine Learning and HR Analytics to predict employees who are likely to leave the organization and uncover the factors driving attrition.

Beyond prediction, the project focuses on **business decision-making** by integrating **Explainable AI (SHAP)**, **employee risk classification**, **attrition cost estimation**, **interactive Power BI dashboards**, and **HR retention recommendations**.

---

# 🚀 Project Highlights

| Metric | Value |
|---------|-------|
| 👥 Total Employees | **1,470** |
| 📉 Attrition Rate | **16.12%** |
| 🤖 Models Trained | Logistic Regression, Decision Tree, Random Forest |
| 🎯 Best Overall Model | **Logistic Regression** |
| 📊 Accuracy | **87.76%** |
| ⚠️ High-Risk Employees Identified | **20** |
| 💰 Estimated Attrition Cost | **₹23.7 Million** |

---

# 🎯 Business Problem

Employee turnover significantly impacts organizational performance through increased hiring expenses, training costs, and productivity loss.

This project aims to answer:

- Which employees are likely to leave?
- What factors contribute most to attrition?
- How can HR proactively reduce employee turnover?
- What is the financial impact of attrition?

---

# 🛠️ Tech Stack

### Programming & Data Analysis

- Python
- Pandas
- NumPy

### Machine Learning

- Scikit-learn
- Logistic Regression
- Decision Tree
- Random Forest

### Visualization

- Matplotlib
- Seaborn
- Power BI

### Explainable AI

- SHAP (SHapley Additive Explanations)

---

# 📂 Project Workflow

```text
IBM HR Dataset
       │
       ▼
Data Cleaning & Preprocessing
       │
       ▼
Exploratory Data Analysis (EDA)
       │
       ▼
Feature Engineering
       │
       ▼
Machine Learning Models
       │
       ▼
Model Evaluation
       │
       ▼
Feature Importance & SHAP Analysis
       │
       ▼
Risk Classification
       │
       ▼
Power BI Dashboard
       │
       ▼
Business Recommendations
```

---

# 📊 Exploratory Data Analysis

The dataset was analyzed to identify trends and patterns associated with employee attrition.

### Key Analyses

- Employee Attrition Distribution
- Department-wise Attrition
- Overtime vs Attrition
- Job Satisfaction Analysis
- Monthly Income Analysis
- Correlation Heatmap
- Job Role Analysis
- Work-Life Balance Analysis
- Years at Company Analysis

---

# 🔍 Key Business Insights

### 📌 Sales department experiences the highest attrition rate.

Employees in the Sales department showed a significantly higher tendency to leave compared to other departments.

---

### 📌 Overtime is a major contributor to employee attrition.

Employees working overtime were substantially more likely to resign, highlighting workload imbalance as a critical retention issue.

---

### 📌 Lower monthly income increases attrition risk.

Employees who left the company earned noticeably lower average salaries than employees who stayed.

---

### 📌 Career stagnation influences resignation.

Longer periods without promotion and fewer total working years were among the strongest predictors of attrition.

---

# 🤖 Machine Learning Models

Three classification models were developed and compared.

| Model | Accuracy | Purpose |
|---------|---------:|-----------------------------|
| Logistic Regression | **87.76%** | Best overall prediction model |
| Decision Tree | 75.85% | Better recall & explainability |
| Random Forest | 82.65% | Feature Importance & SHAP Analysis |

---

# 📈 Model Evaluation

Evaluation metrics used:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

The Logistic Regression model achieved the highest overall accuracy and was selected as the primary prediction model.

---

# 🔍 Feature Importance

The most influential features affecting employee attrition include:

1. Total Working Years
2. Monthly Income
3. Daily Rate
4. Age
5. Hourly Rate
6. Years Since Last Promotion
7. Overtime
8. Number of Companies Worked
9. Percent Salary Hike
10. Training Times Last Year

These insights help HR teams understand the key drivers behind employee resignations.

---

# 🧠 Explainable AI (SHAP)

To improve model transparency, SHAP (SHapley Additive Explanations) was used.

SHAP helps explain:

- Why a prediction was made
- Which features influenced each prediction
- How each feature increased or decreased attrition risk

This makes the model more interpretable and suitable for real-world HR decision-making.

---

# 🚨 Employee Risk Classification

Employees were categorized based on predicted attrition probability.

| Risk Category | Employees |
|--------------|----------:|
| 🟢 Low Risk | 1337 |
| 🟡 Medium Risk | 113 |
| 🔴 High Risk | 20 |

This enables HR teams to prioritize retention strategies for employees at the highest risk.

---

# 💰 Business Impact Analysis

Estimated Employees Left:

**237 Employees**

Estimated Attrition Cost:

# **₹23.7 Million**

Quantifying financial impact helps organizations justify investments in employee retention programs.

---

# 📊 Interactive Power BI Dashboard

A three-page interactive Power BI dashboard was developed to support HR decision-making.

### Dashboard Features

### 📍 Page 1 – Attrition Overview

- Employee Attrition Distribution
- Department-wise Attrition
- Overtime Analysis

---

### 📍 Page 2 – Employee Analytics

- Monthly Income Analysis
- Job Satisfaction Analysis

---

### 📍 Page 3 – Risk & Business Insights

- Employee Risk Classification
- Attrition Cost KPI
- HR Retention Recommendations

---

# 💡 HR Recommendations

Based on model predictions and business insights, the following recommendations were proposed:

- Conduct salary benchmarking and compensation reviews.
- Reduce excessive overtime through workload balancing.
- Provide structured career growth and promotion discussions.
- Strengthen onboarding and mentoring for newer employees.

---

# 📁 Project Structure

```
EmployeeAttrition_GopikaAjith
│
├── dataset/
├── notebooks/
├── screenshots/
├── power bi screenshots/
├── Employee_Risk_Dashboard.csv
├── Retention_Recommendations.csv
├── HR_Attrition_Dashboard.pbix
├── Attrition_Prevention_Suggestions.pdf
└── README.md
```

---

# 🔮 Future Improvements

- Deploy as a Streamlit Web Application
- Real-time HR Analytics Dashboard
- Automated Employee Risk Alerts
- Employee Feedback Sentiment Analysis
- Deep Learning-based Attrition Prediction
- Integration with HRMS Platforms

---

# ⭐ Why This Project Stands Out

Unlike a basic employee attrition prediction project, this solution combines:

✅ Predictive Machine Learning

✅ Explainable AI (SHAP)

✅ Employee Risk Classification

✅ Business Impact Estimation

✅ Interactive Power BI Dashboard

✅ Actionable HR Recommendations

making it a practical **HR Decision Support System** rather than just another machine learning classification project.

---

## 👩‍💻 Author

**Gopika Ajith**

B.Tech Artificial Intelligence & Data Science

College of Engineering Cherthala

---

### ⭐ If you found this project useful, consider giving it a star!
