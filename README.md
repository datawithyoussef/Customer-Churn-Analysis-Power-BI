# Customer Churn Analysis (Power BI)

An analysis of **6,687 customers** of **Databel**, a fictitious telecom company, presented in a 5-page **Power BI** dashboard. **1,796** customers churned (**26.86%**), representing **$66,094** in lost monthly revenue.

This project is based on a DataCamp case study, and the data was provided already cleaned.

## Objectives
- Measure the churn rate and understand why customers leave.
- Identify the customer segments that churn the most.
- Analyze how contracts, payment methods, tenure and support calls relate to churn.
- Review data usage, international usage and plan fit.

## Dashboard

### 1. Key Insights
![Key Insights](images/1-key-insights.png)

Headline numbers, main findings, recommended actions, churn reasons and average service calls.

### 2. Churn Overview
![Churn Overview](images/2-overview.png)

Churn reasons, churn rate by contract type and the top 10 states by churn rate.

### 3. Who Churns
![Who Churns](images/3-who-churns.png)

Churn by age, senior and under-30 customers, and group size. Filterable by account length.

### 4. Contract & Service
![Contract and Service](images/4-contract-service.png)

Churn by payment method, contract and tenure, plus service calls of churned and retained customers. Filterable by contract and payment method.

### 5. Usage & Plans
![Usage and Plans](images/5-usage-plans.png)

Extra charges, data usage, unlimited data plans and international plans.

## Key Insights
1. **Competitors:** the top churn category, at 45.51% of churned customers.
2. **Contracts:** month-to-month customers churn at 46.29%, against 11.29% on one-year and 2.78% on two-year contracts.
3. **Support calls:** churned customers averaged 2.40 service calls, against 0.37 for those who stayed.
4. **Age:** senior customers churn at 38.46%, above the 26.86% average.
5. **International plans:** churn is 71.19% among inactive users who have the plan, and 40.34% among active users without it.
6. **Data plans:** users under 5 GB churn at 34.71% on unlimited plans, against 12.31% without.
7. **Groups:** customers outside a group churn at 32.85%, while groups of 2 to 6 range from about 6% to 8%.
8. **Location:** California churns at 63.24%; the next highest state is at 34.81%.

## Recommendations
- Compare competitor offers with Databel's plans.
- Test incentives that move monthly customers to yearly contracts.
- Follow up early with customers who contact support repeatedly.
- Review support and offers designed for senior customers.
- Match international and data plans to actual usage.
- Investigate what is different in California.

These findings are correlations, so each action should be tested before a full rollout.

## How to Run
1. Download `Churn_Analysis.pbix`.
2. Open it in Power BI Desktop.
3. Use the buttons at the top to move between pages.

## Repository Structure
```text
├── images/
│   ├── 1-key-insights.png
│   ├── 2-overview.png
│   ├── 3-who-churns.png
│   ├── 4-contract-service.png
│   └── 5-usage-plans.png
├── Churn_Analysis.pbix
├── Churn_Project_Report.pdf
└── README.md
```

## Data Source
DataCamp case study on Databel. The data is included only as part of the Power BI file.

## Tools
Power BI, DAX
