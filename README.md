# OTT Subscriber Churn & Customer Intelligence Analysis

An end-to-end data analytics pipeline built with **SQLite** and **Python** to identify high-risk subscribers, quantify revenue leakage, and uncover behavioral churn drivers across relational customer, subscription, and support tables.

---

## Business Problem
Subscription streaming platforms rely on subscriber retention to protect recurring revenue. This project analyzes multi-table customer data to answer three core business questions:
1. **Who is churning?** Which subscription tiers, contract structures, and regions experience the highest attrition?
2. **When do they leave?** How does customer tenure correlate with cancellation risk?
3. **Why do they churn?** How strongly do support complaints, escalations, and CSAT scores drive cancellations?

---

## Tech Stack
* **Database & Querying:** SQLite (`sqlite3`), relational joins across `db_customer`, `db_subscription`, and `db_support`
* **Data Cleaning & Analysis:** Python 3, Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn

---

## Database Schema
The analysis integrates three normalized tables from `customer_churn.db`:
* **`db_customer`**: Customer demographics and geographic fields (`customerid`, `country`, `state`, `gender`, `dob`, `interests`, `pincode`)
* **`db_subscription`**: Plan tiers, billing cadence, tenure dates, and financial metrics (`plan_type`, `contract_type`, `subscription_start_date`, `cancellation_date`, `cancellation_reason`, `monthly_charges`, `cltv`, `churn_score`)
* **`db_support`**: Customer service interactions (`complaint_date`, `escalations`, `csat_score`, `comment`)

---

## Key KPIs Tracked
* **Overall Churn & Retention Rate** segmented by plan tier (`Basic`, `Standard`, `Premium`), contract cadence (`Monthly` vs. `Annual`), and state
* **Average Revenue Per User (ARPU)** and **Monthly Recurring Revenue (MRR) at Risk** (`churn_score > 70`)
* **Customer Lifetime Value (CLTV) Lost** from churned cohorts
* **Support Escalation Rate** and churn correlation for customers with `>= 1` escalation vs. `0` escalations

---

## Key Findings & Recommendations
* **Contract Cadence Drives Attrition:** Monthly-contract subscribers churn at **55.6%** compared to **8.3%** for annual-contract subscribers (6.7x higher). *Recommendation: Introduce targeted mid-tenure incentives to migrate high-usage monthly subscribers onto annual plans.*
* **Revenue & CLTV Concentration:** Overall churn sits at **28.6%** (71.4% retention), with the majority of cancellations concentrated in the Basic tier, while high-risk segments account for **$73.94/mo in MRR leakage** and **$2,047 in lost CLTV**. *Recommendation: Prioritize proactive retention outreach for high-CLTV accounts flagged with elevated churn scores.*
* **Geographic & Temporal Spikes:** Cancellation volume spiked in **September 2024** and concentrated heavily in **Karnataka**. *Recommendation: Audit September 2024 pricing changes, regional outages, and competitor promotions in high-churn states.*
* **Support Escalations Signal Risk:** Churned subscribers exhibited disproportionate support complaint and escalation volume. *Recommendation: Trigger automated CS follow-ups whenever a subscriber logs an escalated ticket.*

---

## Repository Structure
```text
├── data/
│   └── customer_churn.db          # Relational SQLite database
├── notebooks/
│   └── churn_analysis.ipynb       # SQL extraction, Pandas cleaning, feature engineering & EDA
├── images/                        # Exported Matplotlib/Seaborn charts
└── README.md
