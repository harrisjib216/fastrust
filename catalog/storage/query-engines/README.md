# Dataframes and query engines

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** DuckDB through the duckdb crate (pandas for dataframe code, Apache Spark for distributed jobs).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ArrowMetal (datafusion-arrowmetal GPU optimizer rule)**](singhpratech-arrowmetal.md) | DataFusion optimizer rule that runs large sorts and some group-bys on the Apple silicon GPU: full sorts 6.9-28.8x faster than DataFusion on an M4 Max. | A | ✅ Holds up |
| [**CtrlB (observability data lake, query engine over Parquet)**](ctrlb-ai.md) | Closed-source observability lake that queries Parquet in place; its October ClickBench run is 2.4-3.9x faster than DuckDB hot, though native ClickHouse still leads. | B | ✅ Holds up |
| [**Krishiv (Spark-compatible engine)**](krishivai-krishiv-engine.md) | Spark-compatible SQL and DataFrame engine in Rust, run in-process with no JVM; 10.4x faster than Spark 4.2.0 on TPC-H SF100 and 7x on ClickBench. | B | ✅ Holds up |
| [**Pivot (Pivotlake analytics database on Parquet, Iceberg and Delta Lake)**](pivotlake-pivot.md) | Rust analytics database that queries Parquet, Iceberg and Delta Lake in place; on ClickBench it beats DuckDB 2-3x and matches or beats native ClickHouse. | B | ✅ Holds up |
| [**Sail (Spark-compatible engine)**](lakehq-sail.md) | Rust engine built on DataFusion that serves Spark SQL and DataFrame code over Spark Connect; about 10x faster than Spark on TPC-H, and 2x-16x on ClickBench. | B | ✅ Holds up |
| [**DataFusion Comet (native Spark accelerator)**](apache-datafusion-comet.md) | Spark plugin that runs Spark SQL operators natively on DataFusion; 2x faster than Spark 4.2 on 1 TB TPC-DS, but no faster on ClickBench in an older release. | C | ✅ Holds up |
| [**datafusion-uwheel (µWheel index optimizer for DataFusion)**](uwheel-datafusion-uwheel.md) | DataFusion optimizer rule that answers time-range aggregates from pre-built µWheel indexes; about 1,000x faster than a scan for COUNT and SUM at the median, but only for indexed aggregates. | A | 🟡 Holds up in part |
| [**Apache DataFusion (embeddable SQL query engine)**](apache-datafusion.md) | Extensible Rust SQL engine over Arrow and Parquet; its 'fastest Parquet engine' ClickBench claim held on hot runs in 2024, but DuckDB 2.0 is now level or ahead. | B | 🟡 Holds up in part |
| [**Daft (distributed dataframe engine)**](eventual-inc-daft.md) | Python dataframe and SQL engine with a Rust core for tabular and multimodal data; 3.3x Spark on its own old TPC-H run, 2.4x on ClickBench, but well behind DuckDB on one machine. | B | 🟡 Holds up in part |
| [**Polars (DataFrame and SQL query engine)**](pola-rs-polars.md) | Rust DataFrame and SQL engine; about 100x faster than pandas, but its 'fastest on every benchmark' lead over DuckDB holds only on the machines and sizes its page shows. | B | 🟡 Holds up in part |
| [**roastedDuck (DuckDB 1.5.6-compatible engine ported to Rust)**](amirbaron-roastedduck.md) | Independent Rust reimplementation of DuckDB 1.5.6; within 2% of DuckDB on ClickBench at 16 vCPU, but up to 2.3x slower on 192-vCPU machines. | B | 🟡 Holds up in part |
| [**Spice.ai OSS (Cayenne accelerator)**](spiceai-spiceai.md) | SQL federation and acceleration runtime on DataFusion; its Cayenne accelerator beats plain DataFusion hot on ClickBench, but not standalone DuckDB as its blog implies. | B | 🟡 Holds up in part |
| [**Apache Auron, formerly Blaze (native Spark accelerator)**](apache-auron.md) | Kuaishou's Spark plugin, now an Apache top-level project, that runs Spark plans natively on DataFusion; ~2x on its own TPC-H/TPC-DS runs, 1.2x on ClickBench. | C | 🟡 Holds up in part |
| [**Ballista (distributed DataFusion)**](apache-datafusion-ballista.md) | Distributed SQL engine that runs DataFusion plans across a cluster; its 2.3x-3.6x over Spark is first-party, against Spark 4.1.3 run separately. | C | 🟡 Holds up in part |
| [**Databend (cloud data warehouse)**](databendlabs-databend.md) | Rust cloud data warehouse on object storage; its 1.25x-faster-than-Snowflake claim is a 2024 first-party TPC-H run, and independent runs have it well behind ClickHouse. | C | 🟡 Holds up in part |
| [**fastdedup (exact and MinHash dataset deduplication CLI)**](wapplewhite4-data-dedup.md) | Single-machine Rust deduplicator for LLM training data: 2.7x faster than a DuckDB query for exact dedup of FineWeb-10BT, against a baseline query that isn't the fast way to do it in DuckDB. | C | 🟡 Holds up in part |
| [**ConnectorX (database-to-dataframe loader)**](sfu-db-connector-x.md) | Rust loader from SQL databases straight into Arrow or pandas; 13x faster than pandas.read_sql with 4 parallel partitions, 2x-5x without them (2021 numbers). | D | 🟡 Holds up in part |
| [**DuckFlight (DuckDB server extension)**](sidequery-duckflight-extension.md) | DuckDB extension that serves the open database over PostgreSQL, Flight SQL and HTTP; its ClickBench lead over DuckDB is a long-lived process, not a faster engine. | B | ❌ Doesn't hold up |
| [**TensorBase**](tensorbase-tensorbase.md) | A ClickHouse-compatible OLAP server in Rust that beat ClickHouse 3.1x on one in-memory sum but was 6.7x slower on a group-by; abandoned in 2022. | C | ❌ Doesn't hold up |
