# Complaints and customer departures

Of 115,640 customers, **14,094 left** (12.19%). These comparisons describe the sample. They cannot establish why someone left.

## What stood out?

| Customer history | Share who left |
| :--- | ---: |
| 0–2 complaints | 4.20% |
| 7 or more complaints | 19.97% |
| One product | 20.87% |
| Five products | 4.40% |

## Did customers blame poor service?

Among customers who left, **25.65%** of those with seven or more complaints cited service issues (2,144 of 8,359). Among those with fewer than seven complaints, **24.92%** cited service issues (1,429 of 5,735).

The groups differed in how often people left. They gave similar answers about service issues. A useful next step would be to check whether customers had to contact the bank repeatedly about the same unresolved problem.

## How to check the figures

The [SQL queries](../sql/02_churn_kpi_analysis.sql) cover complaints, customer segments, gender and departure counts. The [Python summaries](../data/analysis_outputs/) cover products, credit scores and combinations of the three signs.

To check the service comparison, filter the [customer file](../data/cleaned_dashboard_data.csv) to customers who left. Split them at seven complaints. Within each group, divide the number reporting `Service Issues` by all departures in that group.

[Back to the case study](../README.md)
