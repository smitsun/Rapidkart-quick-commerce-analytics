# Project Walkthrough

Use the full-run retention comparison as a starting point. The data is synthetic, and the generator deliberately models weaker repeat purchase behavior after late deliveries.

1. Open the [findings](sample_findings.md). Identify the definition of a late delivery and the 30-day measurement window.
2. Open [the SQL queries](../sql/03_business_queries.sql). Trace a KPI back to its source table and check the row grain before joining tables.
3. Pick a check from the [quality report](../outputs/data_quality_report.json) and explain what a failure would mean.
4. Compare contribution margin and conversion in the simulated checkout experiment. Explain which result would determine whether to continue the rollout.
5. If you rerun the analysis, record the seed, sample size, and SQL or checks you ran so someone else can follow your results.
