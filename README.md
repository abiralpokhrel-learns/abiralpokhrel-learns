# Hi, I'm Abiral 👋

**I take raw data at one end and hand back answers at the other.**

Junior Data Engineer · BSc (Hons) Computer Systems Engineering (IT), ISMT College Butwal, University of Sunderland · Nepal

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abiralpokhrel2005/),
[![Portfolio](https://img.shields.io/badge/Portfolio-abhiralpokharel.com.np-111111)](https://abhiralpokharel.com.np),
[![Email](https://img.shields.io/badge/Email-abhiral1119@gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:abhiral1119@gmail.com),
[![GitHub](https://img.shields.io/badge/GitHub-abiralpokhrel--learns-121011?logo=github&logoColor=white)](https://github.com/abiralpokhrel-learns),
[![Dev.to](https://img.shields.io/badge/Dev.to-abiralpokhrellearns-0A0A0A?logo=dev.to&logoColor=white)](https://dev.to/abiralpokhrellearns),
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/abhiralpokhare1/)

I build end-to-end data engineering systems that look like the ones real data
teams run, not like tutorial code. Five projects on this profile, all
shipped solo.

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| **[E-commerce Data Platform](https://github.com/abiralpokhrel-learns/ecommerce-data-platform)** | End-to-end analytical platform for ~100K Brazilian e-commerce orders. Star schema in dbt with surrogate keys (fixed a 30% row-count inflation), daily ingestion in Airflow 2.8 with dynamic task mapping, Kafka + Spark streaming for live events, dbt and Great Expectations tests in CI, findings in a Metabase dashboard. Runs locally with one `docker-compose up`. | Python · PostgreSQL · dbt · Airflow · Spark · Kafka · MinIO · Docker · Metabase |
| **[Open Source Trends Intelligence Platform (ghtrends)](https://github.com/abiralpokhrel-learns/ghtrends)** · [Live demo](https://ghtrends.streamlit.app) | Serverless AWS platform that ingests every public GitHub event hourly, models trends with dbt on a Glue + Athena lakehouse, and runs semantic search over the top 500 trending repos. 100% Terraform-provisioned. Total operating cost: under $2/month. | AWS Lambda · S3 · Athena · Glue · dbt · Terraform · Streamlit |
| **[Ledger-Sentinel](https://github.com/abiralpokhrel-learns/ledger-sentinel)** | Invoice-checking pipeline that auto-reconciles 80.3% of invoices and flags duplicates and errors, backed by 43 tests. | Python · SQL |
| **[Query Engine (qe)](https://github.com/abiralpokhrel-learns/query-engine)** | Columnar SQL query engine built from scratch. Reads Parquet with column pruning and predicate pushdown, runs a vectorized operator pipeline, and proves every result against DuckDB across 208 tests. Optional CUDA path for global aggregates, measured honestly on an RTX 3050: roughly tied with CPU. Wins 5 of 8 benchmarks at 4 scan threads (3 of 8 single-threaded) on 1M rows, both shown. | C++20 · Parquet · CUDA · DuckDB |
| **[simharness](https://github.com/abiralpokhrel-learns/simharness)** | Deterministic simulation harness for data pipelines. Virtual clock, simulated network and disk, fault injection, replay with trace hashes. Records real Kafka and Postgres traffic and replays it offline. 371 tests, zero runtime dependencies, MIT. Zero users so far, and the README says so. | Python |

## Open source contributions

- **[Apache DataFusion — datafusion-python, PR #1876](https://github.com/apache/datafusion-python/pull/1876)** (open, under review): fixed a broken example nobody noticed because CI never ran the examples: `csv-read-options.py` crashed on a missing `data.csv`, and 9 scripts printed nothing. The example now builds its own fixtures, the silent scripts print their results, and a new CI step runs all 18 top-level examples (18 pass locally, 2 skipped by design). Closes #1728.
- **[Apache DataFusion, PR #28187](https://github.com/apache/datafusion/pull/28187)** (open, under review): converted 33 of 34 escaped regex error checks in aggregate.slt to plain text. Part of #27239.
- **[Apache DataFusion, PR #28188](https://github.com/apache/datafusion/pull/28188)** (open, under review): converted 14 of 15 escaped regex error checks in unnest.slt to plain text. The last one is a partial match, so it stays as regex. Part of #27239.
- Soda Core: 3 open PRs ([#2977](https://github.com/sodadata/soda-core/pull/2977), [#2978](https://github.com/sodadata/soda-core/pull/2978), [#2980](https://github.com/sodadata/soda-core/pull/2980)), awaiting review.

## Writing

- [I wrote a small query engine. It loses to DuckDB most of the time.](https://dev.to/abiralpokhrellearns/i-wrote-a-small-query-engine-it-loses-to-duckdb-most-of-the-time-237j) — the honest benchmarks, including the losses.

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white),
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white),
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white),
![Airflow](https://img.shields.io/badge/Airflow-017CEE?logo=apacheairflow&logoColor=white),
![dbt](https://img.shields.io/badge/dbt-FF694A?logo=dbt&logoColor=white), ![Spark](https://img.shields.io/badge/Spark-E25A1C?logo=apachespark&logoColor=white),
![Kafka](https://img.shields.io/badge/Kafka-231F20?logo=apachekafka&logoColor=white),
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white),
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white),
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white),
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white),
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white), ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

**Currently learning more about:** Snowflake, BigQuery, Iceberg, OpenLineage, dbt snapshots for SCD Type 2.

**Currently building:** `EXPLAIN ANALYZE` for the query engine. Contributing to Apache DataFusion (3 open PRs) and Soda Core (3 open PRs).

## What I'm looking for

- Remote junior data engineer or DE intern role (any time zone, willing to overlap up to 4 hours)
- Onsite DE internship in India (Bangalore, Hyderabad, Pune, Indo-Nepal treaty means no visa friction)
- Available immediately, 2.5 to 3 months minimum
- Hire-ready as a contractor via Deel or Wise. I handle Nepal-side compliance.

If your team is hiring or you know someone who is, I'd appreciate a pointer: **abhiral1119@gmail.com**

---

### GitHub activity

![Abiral's GitHub stats](https://github-readme-stats.vercel.app/api?username=abiralpokhrel-learns&show_icons=true)

![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=abiralpokhrel-learns&layout=compact)
