# 🔄 Retention Revenue Intelligence

> **End-to-end churn prediction and CLV scoring system built to identify 
> ₹3,33,912 in annual recoverable revenue across 7,032 SaaS customers.**

![Dashboard Preview](dashboard/dashboard_page1_executive_overview.png)

---

## 📌 Business Problem

The telecom customer dataset shows an observed churn proportion of **26.6% (1,869 out of 7,032 customers)**. This represents the proportion of customers labeled as churned in the dataset, rather than an annualized churn rate — with nearly **₹1,39,131 Churned Customer  MRR**. 

The business needed answers to three questions:
1. **Who** is most likely to churn?
2. **Which customers** represent the highest revenue risk?
3. **Where** should the retention team focus first to maximise MRR recovery?

This project delivers all three — using SQL analysis, machine learning, 
and an operational Power BI dashboard.

---
### Metric Definition — Churned Customer MRR

| Attribute | Description |
|---|---|
| Definition | Total monthly charges associated with customers who have already churned |
| Formula | SUM(MonthlyCharges) WHERE Churn_Flag = 1 |
| Population | Churned customers |
| Time Horizon | Monthly revenue equivalent |
| Currency | USD assumed for presentation; original source documentation does not explicitly specify the currency, and no currency conversion has been applied. |
| Calculated Value | 139,131 |

**Interpretation:**

This metric represents the monthly revenue associated with
customers who have already churned. It does not represent
predicted future revenue at risk or cumulative historical
revenue loss.

**Limitation:**

This metric should not be used directly to estimate
recoverable revenue through future retention interventions.
Such estimates require an assessment of churn risk among
currently active customers.
## 💡 Key Findings

| Finding | Detail |
|---------|--------|
| Overall churn rate | 26.6% — 1 in 4 customers lost |
| Monthly revenue at risk | ₹1,39,131 (30.5% of total MRR) |
| Highest risk segment | Month-to-month + Fiber optic + Electronic check — **60.4% churn rate** |
| Observed retention by tenure | 46.7% among customers with 0–6 months of tenure versus 88.1% among those with 36+ months; cross-sectional association, not a survival estimate. |
| Model selected | Logistic Regression (AUC 0.835, Churn Recall 0.57) |
| Annual recoverable MRR | **₹3,33,912** at 20% retention rate |

---

## 🎯 Business Recommendations

**1. Contact top 20 high-priority customers immediately**
All Month-to-month contracts, churn probability > 0.80, MonthlyCharges > ₹100.
Retaining 20% = ₹1,000+/month from 20 targeted calls.

**2. Auto-pay incentive for Electronic check customers**
Highest-risk payment method. Offer ₹5/month discount to switch to auto-pay.
Revenue protected: ₹68,282 × 10% = **₹6,828/month — net positive from day one.**

**3. Contract upgrade campaign — months 1–6**
17-point retention jump after month 6 (46.7% → 64.1%).
Offer 10% discount on annual contract within first 6 months.
Converting 15% of at-risk cohort = **₹12,100/month recovered.**

---

## 🔍 Project Walkthrough

### Part 1 — SQL Analysis
8 business-driven queries covering:
- Overall churn rate and MRR at risk
- Churn by contract type, tenure, internet service, payment method
- High-risk segment identification (Contract × Internet × Payment)
- Cohort retention curve — pinpointing the 0–6 month danger zone

### Part 2 — Machine Learning
Two models trained and compared:

| Metric | Random Forest | Logistic Regression |
|--------|--------------|---------------------|
| AUC-ROC | 0.836 | 0.835 |
| Recall (Churned) | 0.48 | **0.57** |
| Precision (Churned) | **0.64** | 0.63 |

**Model comparison:** Logistic Regression achieved higher churn-class recall (57%) than Random Forest (48%), with comparable AUC-ROC scores (0.835 vs. 0.836). Among the 374 actual churners in the held-out test set, this represents approximately 34 more correctly identified churners. Future identification counts and recoverable revenue depend on the scoring population, model performance and retention intervention effectiveness.

**Preliminary calibration check:** The mean predicted churn probability (26.7%) is close to the observed churn rate (26.6%). However, aggregate agreement alone does not establish reliable probability calibration across risk groups. Further validation using a calibration curve on held-out data is required.

### Part 3 — CLV Scoring & Retention Priority Matrix
Every customer scored on two metrics:
- **Predicted CLV** = MonthlyCharges × (1 − churn_probability) × 24
- **Retention Priority Score** = churn_probability × MonthlyCharges

Priority tiers derived from score distribution:

| Tier | Customers | Recoverable MRR |
|------|-----------|----------------|
| High Priority | 2,390 | ₹21,805 |
| Medium Priority | 2,321 | ₹5,370 |
| Low Priority | 2,321 | ₹651 |
| **Total** | **7,032** | **₹27,826/month** |

### Part 4 — Power BI Dashboard
Two-page operational dashboard:
- **Page 1:** Executive overview — churn KPIs, segment heatmap, retention curve
- **Page 2:** Retention priority — top 10 contact list, CLV by contract, 
  recoverable MRR by tier, recommended actions

![Retention Priority Dashboard](dashboard/dashboard_page2_retention_priority.png)

---

## 🛠️ Tech Stack

| Layer | Tools |
|-------|-------|
| Data processing | Python, Pandas |
| SQL analysis | SQLite, DuckDB |
| Machine learning | Scikit-learn (LR, RF) |
| Visualisation | Power BI Desktop, DAX |
| Environment | Google Colab |
| Version control | Git, GitHub |

---

## 📁 Repository Structure

```
retention-revenue-intelligence/
│
├── data/
│   ├── raw/                          
│   └── cleaned/                      
│       ├── telco_churn_cleaned.csv
│       ├── telco_churn_scored.csv    
│       ├── segment_summary.csv
│       ├── cohort_retention.csv
│       └── top50_priority_contacts.csv
│
├── sql/
│   └── 01_churn_analysis.sql        
│
├── notebooks/
│   └── Retention_Revenue_Intelligence.ipynb
│
├── dashboard/
│   ├── Retention_Revenue_Intelligence.pbix
│   ├── dashboard_page1_executive_overview.png
│   └── dashboard_page2_retention_priority.png
│
└── README.md
```

## ▶️ How to Run

1. Clone the repo
```bash
git clone https://github.com/AchalaJain/retention-revenue-intelligence
```

2. Open `notebooks/Retention_Revenue_Intelligence.ipynb` in Google Colab

3. Update `PROJECT_PATH` in cell 1 to your Google Drive path

4. Run all cells in order

5. Open `dashboard/Retention_Revenue_Intelligence.pbix` in Power BI Desktop

---

## 📊 Dataset

**IBM Telco Customer Churn** — [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- 7,032 customers × 21 features
- Contains demographics, services, contract type, payment method, churn status

---

*Built by [Achala Jain](https://www.linkedin.com/in/achala-jain-325377258) 
— Data Analyst | SQL · Python · Power BI · Databricks*
