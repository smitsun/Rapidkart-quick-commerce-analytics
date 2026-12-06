# RapidKart Quick-Commerce Analytics

An analysis of profitability, delivery performance, and retention for a fictional quick-commerce business. The Python pipeline generates and validates synthetic data, runs the analysis, and produces PostgreSQL and Power BI inputs.

## Full-run results

The saved run covers **250,000 synthetic orders**. All **38 quality checks** passed, and all **25 SQL queries** ran in PostgreSQL. The 30-day repeat purchase rate was **13.2 percentage points lower** for late deliveries in the simulation.

- [Results and assumptions](docs/sample_findings.md)
- [SQL queries](sql/03_business_queries.sql)
- [Executive summary](outputs/executive_summary.md)
- [Power BI build guide](powerbi/model_and_build_guide.md)

## Run a small sample

~~~sh
python -m pip install -r requirements.txt
python -m src.pipeline --orders 5000 --inventory-days 14
~~~

This produces CSVs, the validation report, and charts locally. For the full PostgreSQL run, copy `.env.example` to `.env`, then run:

~~~sh
docker compose up -d
python -m src.pipeline --orders 250000 --inventory-days 365 --load-postgres
~~~

Use a dedicated local database. The loader recreates the `qcommerce` schema. Run `pytest` for the pipeline tests.
