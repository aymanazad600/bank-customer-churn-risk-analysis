# Bank customer churn

**14,094 customers left. Where should the bank look first?**

I compared 115,640 customer records in a simulated banking case study. One group had the highest percentage of customers leaving. A different group accounted for **more than half of all departures**.

## Why the ranking changes

I counted how many of these three signs each customer had.

- **Complaints** — seven or more
- **Products** — only one or two
- **Credit score** — below 580

![Of 8,502 customers with all three signs, 2,941 left. Of 36,119 with two signs, 7,394 left.](screenshots/customer-departures.svg)

**Three signs** · About 35 in every 100 customers left. That was the highest rate.

**Two signs** · About 20 in every 100 left. This group was over four times larger, so it accounted for **7,394 departures**.

## Where I’d start

I’d start with the two-sign group. Within it, the largest number of departures came from customers who held one or two products and had a credit score below 580. **2,990 of them left.**

My next step would be to compare their reasons for leaving with those of other customers. The figures alone can’t tell us what would have kept them at the bank.

## Power BI overview

![Power BI shows how often customers left by complaint count, number of products, credit score and number of signs.](screenshots/page_1_executive_summary.png)

[View all four dashboard pages](screenshots/README.md) · [What customers said about service](report/sql_insights_summary.md)

<details>
<summary><strong>Methods, project files and instructions</strong></summary>

I used MySQL for data checks and customer comparisons, Python to group customers, and Power BI to display the results. Each sign counts once. The score describes past departures and has not been tested as a forecast.

[Power BI file](dashboard/bank_customer_retention_dashboard.pbix) · [Python script](python/01_python_churn_risk_analysis.py) · [Group counts](data/analysis_outputs/risk_profile_summary.csv) · [Data quality](report/data_quality_summary.md)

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
