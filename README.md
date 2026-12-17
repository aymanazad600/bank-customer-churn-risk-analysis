# Bank customer churn

**Which customer group should a retention team investigate first?** I compared complaints, product use and credit scores across 115,640 customer records using MySQL, Python and Power BI.

Of the 14,094 customers who left, **8,359 had at least seven complaints**. I would start by reviewing how those complaints were handled and testing a follow-up programme.

[Power BI overview](screenshots/page_1_executive_summary.png) · [SQL queries](sql/02_churn_kpi_analysis.sql) · [Python analysis](python/01_python_churn_risk_analysis.py) · [Data checks](report/data_quality_summary.md)

![Power BI overview of churn by complaint frequency, number of products, risk tier and credit score.](screenshots/page_1_executive_summary.png)

## Findings

The overall churn rate was **12.19%**. Customers with seven or more complaints had an observed churn rate 15.77 percentage points above those with two or fewer.

| Complaints | Customers | Customers who left | Churn rate |
| :--- | ---: | ---: | ---: |
| 0–2 | 31,656 | 1,329 | 4.20% |
| 3–6 | 42,134 | 4,406 | 10.46% |
| 7 or more | 41,850 | 8,359 | 19.97% |

[Complaint groups](data/analysis_outputs/complaint_group_summary.csv) · [Product counts](data/analysis_outputs/product_engagement_summary.csv) · [Credit bands](data/analysis_outputs/credit_score_summary.csv)

### Where a small pilot could start

I assigned one point each for seven or more complaints, a credit score below 580 and two or fewer products. Of the 8,502 customers meeting all three criteria, 2,941 left (34.59%). The **two-point group** had a lower rate (20.47%) but the highest number of departures (7,394). That distinction matters when deciding how much outreach the team can handle.

The [score](data/analysis_outputs/risk_tier_summary.csv) describes patterns in this dataset. It has no out-of-sample validation. Before using it operationally, I would verify that the indicators were recorded before departure, check for unfair effects and compare a service follow-up pilot with a control group. These data alone cannot establish why a customer left.

## Explore the report

[Executive summary](screenshots/page_1_executive_summary.png) · [Customer groups](screenshots/page_2_risk_driver_deep_dive.png) · [Risk tiers](screenshots/page_3_risk_tier_action_plan.png) · [Pilot design](screenshots/page_4_business_recommendations.png) · [Power BI file](dashboard/bank_customer_retention_dashboard.pbix)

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

[SQL findings](report/sql_insights_summary.md) · [More projects by Ayman Azad](https://github.com/aymanazad600)
