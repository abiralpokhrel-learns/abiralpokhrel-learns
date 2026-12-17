<p align="center">
  <img src="banner.svg" alt="Abiral Pokhrel. I take raw data at one end and hand back answers at the other." width="900">
</p>

I build data systems and I contribute to the engines underneath them.
BSc Computer Systems Engineering at ISMT College Butwal, graduating June 2028. Based in Butwal, Nepal. Open to remote data engineering work.

### Open source

**Apache DataFusion contributor.** Two merged, two in review.

| PR | What it did | Status |
|---|---|---|
| [#28188](https://github.com/apache/datafusion/pull/28188) | Hardened DataFusion sqllogictest error assertions in unnest.slt, replacing fragile regex matching with exact error validation | Merged |
| [#28187](https://github.com/apache/datafusion/pull/28187) | Modernised aggregate.slt error testing, 33 of 34 checks converted to exact matching for stricter regression coverage | Merged |
| [#28290](https://github.com/apache/datafusion/pull/28290) | 17 of 21 error checks converted in functions.slt, 4 left alone on purpose | In review |
| [#28308](https://github.com/apache/datafusion/pull/28308) | Code fix so the optimizer keeps a coalesce node that satisfies distribution requirements, with a regression test | In review |

Also working on MariaDB [MDEV-28672](https://jira.mariadb.org/browse/MDEV-28672). My memlock slice is open as [PR #6474](https://github.com/MariaDB/server/pull/6474), making the memlock startup option visible through locked_in_memory in SQL. Two more slices are built and tested locally while I wait for maintainer review.

### Things I built

| Project | One line |
|---|---|
| [simharness](https://github.com/abiralpokhrel-learns/simharness) | Replay a bad pipeline day exactly. Virtual clock, fault injection, trace hashes. 371 tests. Zero users so far. |
| [query-engine](https://github.com/abiralpokhrel-learns/query-engine) | Columnar SQL engine in C++20 with a CUDA path. 208 tests checked against DuckDB. Wins 5 of 8 at 4 scan threads, loses honestly elsewhere. |
| [ghtrends](https://github.com/abiralpokhrel-learns/ghtrends) | Every public GitHub event, ingested hourly to a lakehouse, modelled with dbt. Runs for under $2 a month. |
| [ecommerce-data-platform](https://github.com/abiralpokhrel-learns/ecommerce-data-platform) | About 100k orders through Kafka, Spark, Airflow and dbt into a star schema. One command to run it. |
| [ledger-sentinel](https://github.com/abiralpokhrel-learns/ledger-sentinel) | Invoice checks that reconcile 80.3 percent on their own and flag the rest. |
| [bucker-agent](https://github.com/abiralpokhrel-learns/bucker-agent) | AI coding workspace with a separate task execution platform you can verify. |

**Stack:** Python · SQL · dbt · Airflow · Spark · Kafka · Postgres · DuckDB · AWS · Terraform · Docker · C++ · Rust

**Find me:** [Portfolio](https://abhiralpokharel.com.np) · [LinkedIn](https://www.linkedin.com/in/abiralpokhrel2005/) · [Dev.to](https://dev.to/abiralpokhrellearns) · abhiral1119@gmail.com

Hiring for remote data work? My inbox is open.
