<img src="./assets/banner.svg" alt="Abiral Pokhrel. I build data pipelines and contribute to the engines underneath." width="100%">

Junior data engineer in Butwal, Nepal. Open to remote data engineering work.

[Portfolio](https://abhiralpokharel.com.np) · [LinkedIn](https://www.linkedin.com/in/abiralpokhrel2005/) · [Dev.to](https://dev.to/abiralpokhrellearns) · [Email](mailto:abiralpokhrel31@gmail.com)

<img src="./assets/stats.svg" alt="2 DataFusion PRs merged, 208 query engine tests, 371 simharness tests" width="100%">

<img src="./assets/open-source.svg" alt="open source" height="44">

• **Apache DataFusion.** [#28188](https://github.com/apache/datafusion/pull/28188) hardened sqllogictest error assertions in unnest.slt, replacing fragile regex matching with exact error validation. Merged.
• **Apache DataFusion.** [#28187](https://github.com/apache/datafusion/pull/28187) modernised aggregate.slt error testing, 33 of 34 checks converted to exact matching for stricter regression coverage. Merged.
• **Apache DataFusion.** [#28290](https://github.com/apache/datafusion/pull/28290) converts 17 of 21 error checks in functions.slt, 4 left alone on purpose. In review.
• **Apache DataFusion.** [#28308](https://github.com/apache/datafusion/pull/28308) keeps a coalesce node that satisfies distribution requirements, with a regression test. In review.
• **MariaDB.** [PR #6474](https://github.com/MariaDB/server/pull/6474) makes the memlock startup option visible through locked_in_memory in SQL. Open, changes requested.
• **pgRouting.** [PR #3229](https://github.com/pgRouting/pgrouting/pull/3229) enables one clang tidy allocation check and fixes the only hit with a unique_ptr. Open.

• **datafusion variant.** [#237](https://github.com/datafusion-contrib/datafusion-variant/pull/237) lets a shredding layout span several lines of SQL by escaping literal control characters inside JSON strings. Open.
• **datafusion variant.** [#236](https://github.com/datafusion-contrib/datafusion-variant/pull/236) makes to_json work on shredded Variant columns. Fix pushed after review, waiting recheck.
• **GlueSQL.** [#2126](https://github.com/gluesql/gluesql/pull/2126) adds foreign keys to existing tables and revalidates live schemas inside the storage call after review. Open.
• **Apache Ballista.** [#3150](https://github.com/apache/datafusion-ballista/pull/3150) keeps Float16 literals from widening to Float32. Rebased and open.
• **Apache sqlparser.** [#3181](https://github.com/apache/datafusion-sqlparser-rs/pull/3181) supports MATERIALIZED and NOT MATERIALIZED CTEs in the generic dialect. Open.

19 pull requests open in other projects. 2 merged, both in Apache DataFusion. The open ones are not wins yet.

<img src="./assets/skills.svg" alt="Skills grouped by area" width="100%">

<img src="./assets/selected-work.svg" alt="selected work" height="44">

• [query-engine](https://github.com/abiralpokhrel-learns/query-engine) · Columnar SQL engine in C++20 with a CUDA path. 208 tests checked against DuckDB. Wins 3 of 8 single-threaded and 5 of 8 at 4 scan threads in the 1M-row benchmark, loses honestly elsewhere.
• [simharness](https://github.com/abiralpokhrel-learns/simharness) · Replay a bad pipeline day exactly. Virtual clock, fault injection, trace hashes. 371 tests, zero runtime dependencies, zero users so far.
• [ecommerce-data-platform](https://github.com/abiralpokhrel-learns/ecommerce-data-platform) · About 100k orders through Kafka, Spark, Airflow and dbt into a star schema. One command to run it.
• [ghtrends](https://github.com/abiralpokhrel-learns/ghtrends) · Every public GitHub event, ingested hourly to a lakehouse, modelled with dbt. Runs for under $2 a month.
• [ledger-sentinel](https://github.com/abiralpokhrel-learns/ledger-sentinel) · Payment reconciliation for Razorpay orders and settlements, with an audit trail. Reconciles 80.3 percent on its own in the demo and flags the rest.
• [bucker-agent](https://github.com/abiralpokhrel-learns/bucker-agent) · AI coding workspace with a separate task execution platform you can verify. Now building.

Hiring for remote data work? My inbox is open.
