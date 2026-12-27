![Telecom Customer Churn Analysis](assets/banner.svg)

![SQL Server](https://img.shields.io/badge/SQL_Server-b23a48?style=flat-square) ![Power BI](https://img.shields.io/badge/Power_BI-b23a48?style=flat-square) ![Python](https://img.shields.io/badge/Python-b23a48?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-b23a48?style=flat-square)

I studied why a telecom company's customers leave and built a model to flag which new joiners are likely to leave next. The full walkthrough is in the [case study (PDF)](case_study.pdf).

## Problem statement

The company was losing revenue to churn. It had customer data but no process for analysing it, which left three gaps:

- The main drivers of churn (price, service or contract terms) were unknown.
- There was no profile of the customers who were leaving.
- Retention work started only after a customer had already left.

## Objectives

1. Find the root causes of churn in historical data.
2. Track churn KPIs on a Power BI dashboard.
3. Predict which new customers are at high risk of churning.

## Tools

- SQL Server for storage and cleaning
- Power BI and Power Query for transformation and dashboards
- Python (pandas, scikit-learn) in Jupyter Notebook for the Random Forest model

## Workflow

```mermaid
flowchart LR
  A[Raw CSV] --> B[ETL in SQL Server] --> C[Churn summary dashboard] --> D[Export data]
  D --> E[Random Forest in Python] --> F[Import predictions] --> G[Prediction dashboard]
```

## What the data showed

Of 6,418 customers, 1,732 churned (27.0%).

- Contract type is the biggest driver. Month-to-month customers churn at **46.5%**, against **2.7%** for two-year contracts.
- Fiber optic users churn more (**41.1%**) than DSL users (**19.4%**).
- Customers without online security or premium tech support are far more likely to leave.

## Who is likely to leave next

The prediction dashboard lists the new joiners the model marks as high risk, so the marketing team can reach them with a retention offer, for example a 10% discount for moving to a one-year contract.

## The model

A Random Forest classifier predicts `Customer_Status` (churned or stayed) with **84% accuracy** on 1,202 test customers. Always predicting "stayed" would score about 70%. The model catches 65% of churners (precision 78%).

It flags 378 of the 411 new joiners (92%), so the list is a broad watch list and needs further ranking before any discount is offered.

The five strongest predictors by feature importance:

1. Contract
2. Total revenue
3. Total charges
4. Monthly charge
5. Total long distance charges

## Repository layout

```text
data/             customer data and predicted churners
sql/              database setup, checks, cleaning and views
python/           model notebook
powerbi/          Power BI QR code
case_study.pdf    step-by-step walkthrough with dashboard screenshots
```

## Author

Built by [Amit Kumar Behera](https://github.com/akbehera07-debug). Released under the [MIT License](LICENSE).
