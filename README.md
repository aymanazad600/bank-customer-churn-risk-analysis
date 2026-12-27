# Bank customer churn

**31% of customers accounted for 52% of departures. What did they have in common?**

I analysed 115,640 simulated customer records. Of the 14,094 customers who left, **7,394 had exactly two of three signs**.

[Customer groups](#how-i-grouped-customers) · [Key finding](#why-the-ranking-changes) · [Service review](#what-a-complaints-review-could-miss) · [Dashboard](#power-bi-dashboard) · [Methods](#methods-and-files)

## How I grouped customers

Each “yes” adds one point. Consider a customer with **four complaints, two products and a credit score of 550**.

| Question | Answer | Points |
| :--- | :---: | ---: |
| Seven or more complaints? | No | 0 |
| One or two bank products? | Yes | 1 |
| Credit score below 580? | Yes | 1 |
| **Total** | | **2** |

Three yes-or-no questions give **2³ = 8 combinations**. Adding the points gives **four possible scores** (0, 1, 2 or 3).

<details>
<summary><strong>See all eight combinations</strong></summary>

Each customer appears in one row. The three rows with a score of 2 account for **1,726 + 2,678 + 2,990 = 7,394 departures**.

| Score | 7+ complaints | 1–2 products | Credit below 580 | Customers | Left | % who left |
| ---: | :---: | :---: | :---: | ---: | ---: | ---: |
| 3 | Yes | Yes | Yes | 8,502 | 2,941 | 34.59% |
| 2 | Yes | Yes | No | 8,232 | 1,726 | 20.97% |
| 2 | Yes | No | Yes | 12,785 | 2,678 | 20.95% |
| 2 | No | Yes | Yes | 15,102 | 2,990 | 19.80% |
| 1 | Yes | No | No | 12,331 | 1,014 | 8.22% |
| 1 | No | No | Yes | 22,548 | 1,566 | 6.95% |
| 1 | No | Yes | No | 14,513 | 972 | 6.70% |
| 0 | No | No | No | 21,627 | 207 | 0.96% |

</details>

## Why the ranking changes

**Which group had the highest departure rate?** Customers with all three signs. About one in three left.

**Which group lost the most customers?** Customers with two signs. Only one in five left, but the group was over four times larger.

![Three signs had the highest departure rate at 34.59%. Two signs accounted for the most departures at 7,394.](screenshots/customer-departures.svg)

**The denominator changes.** Divide the same 7,394 departures by two different totals.

| Question | Calculation | Result |
| :--- | :--- | ---: |
| What share of the two-point group left? | 7,394 ÷ 36,119 | **20.47%** |
| What share of all departures came from this group? | 7,394 ÷ 14,094 | **52.46%** |

## What a complaints review could miss

I compared customers with one or two products and a credit score below 580.

- **2,990 left** with fewer than seven complaints.
- **2,941 left** with seven or more complaints.

Among those who left, about **one in four** in each group cited service issues. I’d review unresolved cases in both groups before deciding who gets a follow-up call.

[See what customers reported](report/sql_insights_summary.md) · [Back to top ↑](#bank-customer-churn)

## Power BI dashboard

![Power BI compares departures by complaint history, product count, customer group and credit score.](screenshots/page_1_executive_summary.png)

[Browse the four pages](screenshots/README.md) · [Back to top ↑](#bank-customer-churn)

## Methods and files

I used MySQL to check the data, Python to group customers and Power BI to compare results. The score describes past departures. It has not been tested as a forecast.

<details>
<summary><strong>Open project files and reproduction steps</strong></summary>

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

---

[Back to top ↑](#bank-customer-churn) · [Key finding](#why-the-ranking-changes) · [Dashboard](#power-bi-dashboard) · [All projects](https://github.com/aymanazad600)
