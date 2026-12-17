# Bank churn data

The [quality report](../report/data_quality_summary.md) identifies the source as Botswana Bank Customer Churn. The upstream release and licence have not been confirmed here. Verify both with the original provider before redistributing data.

- [Dashboard data](cleaned_dashboard_data.csv) contains 115,640 rows and 20 columns. The Python and SQL analyses start here.
- [Modelling data](cleaned_modeling_data.csv) excludes the churn date and reason to avoid using information learned after departure.
- [Summary tables](analysis_outputs/) contain group sizes, departure counts and rates. Regenerate them using the [Python script](../python/01_python_churn_risk_analysis.py).

[Back to the analysis](../README.md)
