# Did frequent complaints explain why customers left?

I compared customers who held one or two products and had a credit score below 580. I split them by complaint count.

In both groups, **about one in four departing customers cited service issues**.

| Complaints | Customers | Left | Cited service issues among those who left |
| :--- | ---: | ---: | ---: |
| Fewer than seven | 15,102 | 2,990 | 778 (26.0%) |
| Seven or more | 8,502 | 2,941 | 733 (24.9%) |

Customers with more complaints left at a higher rate **(34.59% vs. 19.80%)**. Among those who left, the share citing service issues was similar.

## What I’d check next

Were customers contacting the bank repeatedly about the same unresolved issue? Answering that requires complaint histories and resolution dates.

<details>
<summary><strong>Check the figures</strong></summary>

In the [customer file](../data/cleaned_dashboard_data.csv), select customers with one or two products and a credit score below 580. Split them at seven complaints.

- **Departure rate** — divide departures by all customers in each group.
- **Service issues** — divide departures labelled `Service Issues` by all departures in each group.

For comparison, across the full sample, 1,429 of 5,735 departures below the threshold cited service issues (24.92%). At or above it, 2,144 of 8,359 did (25.65%).

[Python group summaries](../data/analysis_outputs/risk_profile_summary.csv) · [SQL complaint counts](../sql/02_churn_kpi_analysis.sql)

</details>

[Return to the service review](../README.md#what-a-complaints-review-could-miss) · [Dashboard](../screenshots/README.md) · [Case study](../README.md)
