# Bank customer churn

**The highest-risk group accounted for just one in five departures.** In a study of 115,640 bank customers, I found that a much larger group with a lower churn rate accounted for more than half of all departures.

[Power BI report](dashboard/bank_customer_retention_dashboard.pbix) · [SQL queries](sql/02_churn_kpi_analysis.sql) · [Python analysis](python/01_python_churn_risk_analysis.py)

## What changed across customer groups?

Of the 115,640 customers, 14,094 left. I used MySQL and Python to compare that overall churn rate of **12.19%** with the rates for customers who differed in complaint history, product use and credit score.

![Power BI overview showing total departures and churn rates by complaint history, product count, risk tier and credit score.](screenshots/page_1_executive_summary.png)

*Figure 1. Churn rose from 4.20% among customers with at most two complaints to 19.97% among those with seven or more.*

## Why the ranking changes

I gave each customer one point for each of three indicators — at least seven complaints, a credit score below 580 and no more than two products. Then I compared both the rate of churn within each group and its share of the bank’s total departures.

![The group with three indicators has the highest churn rate. The group with two indicators has more than four times as many customers.](screenshots/page_3_risk_tier_action_plan.png)

*Figure 2. Of those with all three indicators, 2,941 left. Among customers with two indicators, 7,394 left.*

The two-point group made up **31.23% of customers and 52.46% of departures**. The same pattern held [within that group](screenshots/page_4_business_recommendations.png). The largest of its three subgroups had the lowest churn rate and still accounted for the most departures.

## What the data can tell us

To investigate where customers left in the greatest numbers, I would start with the two-point group. To study unusually high departure rates, I would look at customers with all three indicators. These comparisons describe past behaviour. Establishing causes or predicting future departures would require dated observations and a separate validation sample.

[Customer groups](screenshots/page_2_risk_driver_deep_dive.png) · [Group counts](data/analysis_outputs/risk_profile_summary.csv) · [Risk tiers](data/analysis_outputs/risk_tier_summary.csv) · [Data quality](report/data_quality_summary.md)

<details>
<summary><strong>Reproduce the analysis</strong></summary>

1. From the repository root, run the commands below in a Python environment. They regenerate five [summary tables](data/analysis_outputs/) from the [cleaned dashboard data](data/cleaned_dashboard_data.csv).
2. Alternatively, open the [notebook](python/01_python_churn_risk_analysis.ipynb) from the repository root or the Python folder and run the cells in order.
3. For the SQL analysis, import the dashboard CSV into MySQL as `bank_churn_db.cleaned_dashboard_data`, preserving the headers. Select that database, run the [quality checks](sql/01_data_quality_checks.sql), then run the [group comparisons](sql/02_churn_kpi_analysis.sql).

```bash
python -m pip install pandas
python python/01_python_churn_risk_analysis.py
```

The [data notes](data/README.md) describe the Botswana Bank Customer Churn files. Churn dates and reasons describe events after departure and are excluded from the three-point score. The published workflow starts at the cleaned CSV stage.
</details>

[Ayman Azad · All projects](https://github.com/aymanazad600)
