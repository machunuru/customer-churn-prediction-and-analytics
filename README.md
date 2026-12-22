# Retention Lab — Customer Churn Prediction and Analytics

An end-to-end portfolio project using Python, Pandas, scikit-learn, SQLite and an interactive HTML dashboard. All telecom customer records are synthetic.

## Download and run

[Complete project archive (18 files)](customer-churn-prediction-and-analytics.zip) — download and extract it. Open dashboard.html in a browser, or follow the included README for Python setup, data generation, training, SQL queries and tests.

## Features

- Data validation, cleaning and exploratory analytics
- Stratified train, validation and holdout sets; logistic regression and random forest comparison
- Separate current-customer risk scoring with adjustable dashboard filters, search and CSV export
- SQLite analytics queries and Power BI-ready CSVs, DAX measures and setup guide

## Verified results (synthetic data)

| Metric | Result |
| --- | ---: |
| Clean customers | 3,000 |
| Historical churn rate | 18.5% |
| Current customers scored | 600 |
| High-risk customers | 151 |
| Holdout ROC-AUC | 0.738 |
| Holdout F1 | 0.407 |
| Holdout recall | 49.4% |

Logistic regression selected on validation performance. All four Python tests and dashboard interaction/mobile checks passed. These results demonstrate the workflow, not real-world prediction effectiveness. A native Power BI .pbix is not included; the package contains import-ready assets and instructions.
