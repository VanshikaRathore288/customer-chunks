# Customer Churn & Marketing Campaign Analytics Dashboard

An end-to-end business analytics project combining SQL, Python (statistics + ML fundamentals), and Power BI to analyze customer churn behavior and marketing campaign performance — built to demonstrate data-driven decision-making for business stakeholders.

## 📌 Project Overview

This project analyzes a telecom/subscription-style customer dataset to identify why customers churn, which marketing campaigns/segments are most effective, and predicts churn risk using a simple ML model. It combines SQL for data querying, Python for statistical hypothesis testing and a baseline ML model, and Power BI for an interactive stakeholder dashboard.

## 🎯 Objectives

- Identify key drivers of customer churn (contract type, tenure, monthly charges, support tickets, etc.)
- Run A/B / hypothesis tests to validate whether specific factors significantly affect churn
- Build a baseline ML classification model (Logistic Regression) to predict churn risk
- Build an interactive Power BI dashboard for churn KPIs and segment-level insights
- Produce an Excel-based executive summary for non-technical stakeholders

## 🛠️ Tech Stack

- **SQL** — querying, cohort analysis, aggregations, window functions
- **Python** (Pandas, NumPy, SciPy, scikit-learn, Matplotlib/Seaborn) — EDA, hypothesis testing, baseline ML model
- **Power BI** (or Tableau / Looker Studio) — interactive churn dashboard
- **Excel** — pivot tables, conditional formatting, executive summary report

## 📁 Folder Structure

```
customer-churn-analytics/
├── data/                    # Raw and cleaned datasets (CSV)
├── sql/                     # SQL scripts for querying and cohort analysis
│   └── churn_analysis_queries.sql
├── notebooks/                # Python EDA, hypothesis testing, ML model
│   └── churn_analysis_and_prediction.ipynb
├── dashboard/                # Power BI (.pbix) file + setup guide + screenshots
├── excel/                    # Excel summary report with pivot tables
├── images/                   # Dashboard screenshots for README/portfolio
├── requirements.txt
└── README.md
```

## 📊 Dataset

Using the **Telco Customer Churn Dataset** from Kaggle — contains customer demographics, account info (tenure, contract type, monthly/total charges), service usage, and churn label.

Source: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

## 🔍 Key Analysis Performed

1. **SQL Analysis**
   - Churn rate by contract type, payment method, and tenure bucket
   - Monthly cohort analysis: signup month vs. churn month
   - Top segments by revenue at risk (window functions: `RANK()`, cumulative sums)
   - Average tenure and charges comparison: churned vs. retained customers

2. **Python — EDA, Hypothesis Testing & ML**
   - Distribution analysis of tenure, monthly charges, churn by segment
   - Hypothesis Test: Is churn rate significantly different between month-to-month vs. long-term contract customers? (Chi-square test of independence)
   - Hypothesis Test: Do churned customers have significantly higher monthly charges than retained ones? (independent samples t-test)
   - Baseline ML model: Logistic Regression to predict churn probability, with accuracy/precision/recall/confusion matrix evaluation
   - Feature importance: which factors drive churn the most

3. **Power BI Dashboard**
   - KPI cards: Total Customers, Churn Rate, Revenue at Risk, Avg Tenure
   - Churn rate trend by contract type and payment method
   - Segment-level drill-down (demographics, services subscribed)
   - Risk segmentation view based on ML model output

4. **Excel Executive Summary**
   - Pivot table: churn rate by contract type, tenure bucket, payment method
   - Conditional formatting highlighting highest-risk segments
   - Summary sheet with key recommendations for retention strategy

## 📈 Key Insights (fill in after analysis)

- [ ] Which contract type has highest churn and by how much
- [ ] Statistical significance results of both hypothesis tests
- [ ] ML model accuracy and top 3 churn-driving features
- [ ] Revenue at risk from high-probability churners

## 🚀 How to Run

1. Clone the repo: `git clone https://github.com/VanshikaRathore288/customer-chunks.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Load `data/telco_churn.csv` into your SQL environment and run `sql/churn_analysis_queries.sql`
4. Open `notebooks/churn_analysis_and_prediction.ipynb` in Jupyter to run the Python analysis + ML model
5. Open `dashboard/churn_dashboard.pbix` in Power BI Desktop to explore the interactive dashboard

## 📸 Dashboard Preview

*(Add screenshot here after building the dashboard)*

## 👤 Author

**Vanshika Rathore**

📧 [vanshikarathore288@gmail.com](mailto:vanshikarathore288@gmail.com)
🔗 [GitHub — VanshikaRathore288](https://github.com/VanshikaRathore288)
