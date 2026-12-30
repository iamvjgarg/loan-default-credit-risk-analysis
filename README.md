# 🏦 Loan Default & Credit Risk Analysis
### 🇮🇳 Indian Banking Sector | End-to-End Data Analytics Project

<p align="center">

**Excel** | **SQL** | **Python** | **Power BI**

</p>

---

## 🎯 Project Overview

How can banks identify customers who are more likely to default on their loans?

This project explores loan default patterns, customer credit risk, repayment behaviour and overdue amounts using a synthetic Indian vehicle loan dataset. It covers car, two-wheeler and commercial vehicle loans.

The goal is to turn raw data into business insights that can help lenders improve lending decisions and manage credit risk.

> ⚠️ **Disclaimer:** This project uses synthetically generated data for educational and portfolio purposes. All findings are illustrative and do not represent actual banking or customer data.

## ⭐ Main Insight

**Commercial vehicle loans are only 20% of all loans, but they account for 42% of defaults and 69% of the overdue amount.**

## 🎯 Business Objectives

- 📊 Analyse the overall loan portfolio.
- 🔍 Identify customer segments with higher default risk.
- 💳 Evaluate repayment and delinquency patterns.
- 🚗 Identify the loan types contributing most to overdue amounts.
- 📉 Understand the relationship between credit scores and loan defaults.
- 💡 Develop data-driven recommendations for credit risk management.

## 📂 Repository Files

| File | Description |
|---|---|
| `Customers.csv` | Customer details |
| `Loans.csv` | Loan details |
| `Repayments.csv` | Sample of EMI repayment records |
| `Loan_Status.csv` | Loan status, overdue and default details |
| `Loan_Default_And_Credit_Risk_Analysis_Compressed.xlsx` | Excel PivotTable analysis |
| `loan_default_and_credit_risk_analysis.sql` | MySQL queries for the 15 business questions |
| `loan_default_and_credit_risk_analysis.py` | Python analysis and charts |
| `loan_default_and_credit_risk_analysis.pbix` | Interactive Power BI report |
| `loan_default_and_credit_risk_analysis.pdf` | PDF copy of the Power BI report |

## 📁 Dataset Overview

| Dataset | Records | Description |
|---|---:|---|
| 👥 Customers | 50,000 | Customer demographics, employment and credit score |
| 🏦 Loans | 75,000 | Loan amounts, interest rates, tenure and outstanding balances |
| 💰 Repayments | 200,000 | A sample of EMI payment records |
| ⚠️ Loan Status | 75,000 | Default indicators, days past due and overdue amounts |

- **Relationships:** `Customers` connects to `Loans` through `customer_id`. `Loans` connects to `Repayments` and `Loan_Status` through `loan_id`.
- **Snapshot date:** 7 November 2026.
- **Currency:** all monetary values are in Indian Rupees (INR).
- **Default definition:** a loan is counted as defaulted when it is 90 or more days past due.

<details>
<summary><b>📖 Data dictionary (key columns)</b></summary>

| Table | Column | Meaning |
|---|---|---|
| Customers | `customer_id` | Unique customer ID |
| Customers | `age` | Customer age in years |
| Customers | `city`, `state` | Customer location |
| Customers | `employment_type` | Salaried, Self-Employed or Business Owner |
| Customers | `monthly_income_inr` | Monthly income |
| Customers | `credit_score` | Customer credit score |
| Loans | `loan_id` | Unique loan ID |
| Loans | `loan_type` | Car, Two-Wheeler or Commercial Vehicle |
| Loans | `principal_amount_inr` | Loan amount disbursed |
| Loans | `annual_interest_rate_pct` | Yearly interest rate (%) |
| Loans | `tenure_months` | Loan period in months |
| Loans | `emi_amount_inr` | Monthly instalment |
| Loans | `outstanding_balance_inr` | Loan balance still to be repaid |
| Repayments | `repayment_id` | Unique repayment record ID |
| Repayments | `due_date`, `payment_date` | EMI due date and actual payment date |
| Repayments | `emi_due_inr`, `amount_paid_inr` | EMI due and amount paid |
| Repayments | `payment_status` | On Time, Late, Partial or Missed |
| Loan_Status | `loan_status` | Active, Closed, Defaulted or Written Off |
| Loan_Status | `current_dpd` | Current days past due (DPD) |
| Loan_Status | `dpd_bucket` | Current, 1-29 Days, 30-59, 60-89 or 90+ |
| Loan_Status | `overdue_amount_inr` | EMI amount that is past its due date |
| Loan_Status | `default_flag` | 1 = defaulted, 0 = not defaulted |

</details>

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| 📗 Microsoft Excel | Data exploration and PivotTables |
| 🗄️ MySQL | Business analysis queries |
| 🐍 Python (Pandas, Matplotlib) | Data analysis and charts |
| 📊 Power BI | Data model, DAX measures and interactive dashboard |

## 🔄 Project Workflow

1. 🏗️ **Data Generation:** Created synthetic Indian vehicle loan datasets.
2. 📗 **Excel Analysis:** Explored the data using PivotTables.
3. 🗄️ **SQL Analysis:** Answered 15 business questions using joins, aggregations and `CASE` statements.
4. 🐍 **Python Analysis:** Repeated the analysis in Pandas and created charts.
5. 📊 **Power BI:** Developed a three-page interactive dashboard.

## ▶️ How to Run

**SQL**
1. In MySQL, create a database named `loan_risk_analysis_clean`.
2. Import the four CSV files as tables named `customers`, `loans`, `repayments` and `loan_status`.
3. Run `loan_default_and_credit_risk_analysis.sql`.

**Python**
1. Keep the script and the four CSV files in the same folder.
2. Install the libraries: `pip install pandas numpy matplotlib`
3. Run: `python loan_default_and_credit_risk_analysis.py`
4. Close each chart window to continue to the next one.

**Power BI**
1. Open the `.pbix` file in Power BI Desktop. The data is already saved inside it.
2. To refresh it, go to **Transform data > Data source settings** and change the file paths to your own folder.

**Excel**
- Open the workbook to view the PivotTables. The source sheets were removed to reduce the file size, so it cannot be refreshed.

## ❓ Business Questions Analysed

1. What is the overall loan portfolio size?
2. How are loans distributed across loan types?
3. What is the overall loan default rate?
4. Which loan types have the highest default rate?
5. How does employment type influence loan defaults?
6. How does credit score affect default risk?
7. Which age groups have higher default rates?
8. Which states have higher default rates?
9. What is the overall repayment performance?
10. How much overdue amount falls into each DPD bucket?
11. How does loan amount influence default risk?
12. How does interest rate influence default risk?
13. How does loan tenure influence default risk?
14. Which loan types contribute most to overdue amounts?
15. Which cities have higher default rates?

## 📊 Key Findings & Business Insights

### 💼 Overall Loan Portfolio

| KPI | Result |
|---|---:|
| 🏦 Total Loans | **75,000** |
| 💰 Total Disbursed | **₹3,741.74 crore** |
| 📉 Total Outstanding | **₹1,668.41 crore** |
| ⚠️ Defaulted Loans | **6,361** |
| 📊 Default Rate | **8.48%** |

### 🚗 Loan Type

| Loan Type | Loans | Default Rate | Overdue Amount |
|---|---:|---:|---:|
| Commercial Vehicle | 15,340 | **17.58%** | ₹121.44 crore |
| Car | 30,563 | 7.34% | ₹50.29 crore |
| Two-Wheeler | 29,097 | 4.88% | ₹4.41 crore |

### 🔍 Credit Risk Insights

- 📉 **Credit score:** the default rate falls from **23.93%** for poor scores (below 600) to **3.13%** for excellent scores (750 and above).
- 👔 **Employment:** self-employed customers have a default rate of **11.51%**, compared with **6.22%** for salaried customers.
- 🎂 **Age:** customers below 25 have the highest default rate at **11.58%**.
- 📈 **Interest rate:** the default rate rises from **3.91%** for loans below 10% interest to **12.91%** for loans at 15–20%.
- 💰 **Loan amount:** larger loans default more overall, but this is mainly because many of them are commercial vehicle loans. Car loans stay between 7.1% and 7.6% at every loan size, while the commercial vehicle rate falls from 22.7% to 16.1% as loans get larger. Loan type matters more than loan size.

### 💳 Repayment Performance

| Payment Status | Repayments | Share |
|---|---:|---:|
| 🟢 On Time | 160,485 | 80.24% |
| 🔴 Missed | 17,667 | 8.83% |
| 🟠 Late | 16,188 | 8.09% |
| 🟡 Partial | 5,660 | 2.83% |
| **Total** | **200,000** | **100%** |

Commercial vehicle loans have the highest missed payment rate at **16.98%**, compared with 7.51% for cars and 4.97% for two-wheelers.

### 🚨 Overdue Insights

Loans in the 90+ DPD bucket hold about **₹171.45 crore**, or **97%** of the total overdue amount of ₹176.15 crore.

## 📊 Power BI Dashboard

### 1️⃣ Executive Overview

A high-level view of the loan portfolio, default rates, overdue amounts and repayment performance.

![Executive Overview](dashboard_page_1.png)

### 2️⃣ Default Risk Analysis

Default patterns by credit score, employment type, age group, state, loan type, loan amount, interest rate and tenure.

![Default Risk Analysis](dashboard_page_2.png)

### 3️⃣ Repayment & Recovery Analysis

Missed, partial and late payment rates, DPD buckets and overdue amounts by loan type.

![Repayment and Recovery Analysis](dashboard_page_3.png)

## 💡 Business Recommendations

Based on the illustrative analysis:

- 🚗 Review commercial vehicle lending first, because it has the highest default rate and overdue amount.
- 🔍 Strengthen credit assessment for applicants with scores below 600.
- 👔 Use suitable income checks for self-employed borrowers.
- 💰 Assess risk by loan type and credit score rather than by loan size alone.
- 🚨 Contact borrowers early, before their loans reach the 90+ DPD bucket.
- 📊 Use missed and late payments as early warning signals.

## ⚠️ Project Limitations

- All datasets are synthetically generated, so the findings may not reflect real banking behaviour.
- The repayments file is a sample, with about 2.7 records per loan, and 73% of its records are from 2026. It does not show the full repayment history.
- Some groups are small. For example, only 242 loans belong to customers above 60.
- The Excel PivotTables use slightly different age and credit score groups from SQL, Python and Power BI.
- The analysis shows patterns, not causes. Recommendations would need testing on real banking data.

## 🏁 Conclusion

This project demonstrates an end-to-end data analytics workflow using **Excel, SQL, Python and Power BI**.

It showcases my ability to:

- Work with related datasets.
- Write business-focused SQL queries.
- Perform exploratory data analysis in Python.
- Build DAX measures and interactive dashboards.
- Compare results across tools to check accuracy.
- Translate findings into business recommendations.

---

### 👨‍💻 Project Focus

**Domain:** Banking & Financial Services | Credit Risk Analytics

**Skills Demonstrated:** SQL | Python | Excel | Power BI | DAX | Data Visualisation | Business Analysis
