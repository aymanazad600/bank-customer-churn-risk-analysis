# Bank customer churn

**31% of customers accounted for 52% of departures. What did they have in common?**

I analysed 115,640 simulated bank records. Of the 14,094 customers who left, **7,394 shared exactly two of three signs**.

- Seven or more complaints
- One or two bank products
- A credit score below 580

## Why the ranking changes

With **all three signs**, roughly one in three customers left. With **two signs**, one in five left. Yet the second group was more than four times larger.

![Three signs had the highest departure rate at 34.59%. Two signs accounted for the most departures at 7,394.](screenshots/customer-departures.svg)

## What a complaints review could miss

I looked closer at customers with one or two products and a credit score below 580.

- **2,990 left** with fewer than seven complaints.
- **2,941 left** with seven or more complaints.

Among those who left, about **one in four** in each group cited service issues. I’d review unresolved cases in both groups before deciding who gets a follow-up call.

[See what customers reported](report/sql_insights_summary.md)

## Inside the Power BI report

![Power BI compares departures by complaint history, product count, customer group and credit score.](screenshots/page_1_executive_summary.png)

[Explore all four dashboard pages](screenshots/README.md)

<details>
<summary><strong>Methods and project files</strong></summary>

I checked the data in MySQL, grouped customers in Python and built the dashboard in Power BI. Each sign counts once. The score describes past departures. Its ability to predict future departures remains untested.

[Power BI file](dashboard/bank_customer_retention_dashboard.pbix) · [Python script](python/01_python_churn_risk_analysis.py) · [Group counts](data/analysis_outputs/risk_profile_summary.csv) · [Data quality](report/data_quality_summary.md)

**Reproduce the analysis**

Run these commands from the repository root to rebuild the five [summary tables](data/analysis_outputs/).

```bash
python -m pip install pandas
python python/01_python_churn_risk_analysis.py
```

Alternatively, run the [notebook](python/01_python_churn_risk_analysis.ipynb) from the repository root or the Python folder.

For MySQL, import the [cleaned CSV](data/cleaned_dashboard_data.csv) into `bank_churn_db.cleaned_dashboard_data`. Keep the column headers. Select the database and run the [quality checks](sql/01_data_quality_checks.sql), followed by the [group comparisons](sql/02_churn_kpi_analysis.sql).

The [data notes](data/README.md) describe both files. The score excludes departure dates and reasons.

</details>

[Ayman Azad · All projects](https://github.com/aymanazad600)
