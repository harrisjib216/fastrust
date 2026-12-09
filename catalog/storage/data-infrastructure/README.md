# Streaming, logging and analytics servers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** Kafka, Flink, Elasticsearch, Logstash/Fluentd/Fluent Bit, InfluxDB.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**apitap (database-to-database ingestion engine)**](apitap-apitap-lib.md) | Rust table-copy engine with a Python API; its checksum-validated runs beat ingestr 9-24x and dlt 35-130x, and still finish in a 256 MB container where those OOM. | A | ✅ Holds up |
| [**EsMetrics (VictoriaMetrics single-node rewritten in Rust)**](softalink-esmetrics.md) | A from-scratch Rust VictoriaMetrics single-node that answers TSBS queries byte-for-byte identically and beats the Go release on ingest, every query type, CPU time and memory. | A | ✅ Holds up |
| [**GreptimeDB (observability database for metrics, logs and traces)**](greptimeteam-greptimedb.md) | Rust database for metrics, logs and traces on object storage; about 2x faster than Elasticsearch on JSONBench, but no longer first and behind ClickHouse. | B | 🟡 Holds up in part |
| [**Parseable (observability data lake for logs, metrics and traces)**](parseablehq-parseable.md) | Rust observability store that writes logs to Parquet on object storage and queries them with DataFusion; 2-3x faster than Elasticsearch on ClickBench, but well behind ClickHouse. | B | 🟡 Holds up in part |
| [**Supabase ETL (Postgres change data capture)**](supabase-etl.md) | Postgres logical replication as a Rust library and replicator; an independent benchmark measured 26 ms tail latency and 13 MB against Debezium Server's 848 ms and 1.6 GB at 200 changes/s. | B | 🟡 Holds up in part |
| [**Curvine (distributed cache file system)**](curvineio-curvine.md) | A Rust distributed cache over object storage that reports up to 3.7x Alluxio's read throughput, though against Alluxio's own published numbers rather than a shared run. | C | 🟡 Holds up in part |
| [**Feldera (incremental SQL engine)**](feldera-feldera.md) | Rust engine that keeps SQL views up to date incrementally; its 2024 Nexmark run beat Flink 1.15 on 18 of 19 queries, 2.2x by geometric mean and up to 6.2x. | C | 🟡 Holds up in part |
| [**Materialize (incrementally maintained SQL views)**](materializeinc-materialize.md) | Postgres-compatible Rust engine that keeps SQL views incrementally up to date; its 2024 test answered one complex view hundreds of times faster than an Aurora replica recomputing it. | C | 🟡 Holds up in part |
| [**OpenObserve (logs, metrics and traces platform)**](openobserve-openobserve.md) | Rust observability backend on Parquet and object storage; its own 1.1 TB test shows 8x better compression and 4-32x faster aggregations than Elasticsearch, not the README's 140x. | C | 🟡 Holds up in part |
| [**promql-rs (PromQL engine on DataFusion)**](prometheus-community-promql-rs.md) | Experimental PromQL engine compiling queries to DataFusion plans; the Prometheus blog reports 4.8-24x faster 100k-series range queries than Go Prometheus. | C | 🟡 Holds up in part |
| [**ReductStore (time-series blob store)**](reductstore-reductstore.md) | Rust time-series store for blobs (images, sensor packets); the vendor measured 9x to 83x MinIO's blob throughput, but against a MinIO client that writes and lists one object at a time. | C | 🟡 Holds up in part |
| [**rekuiper (streaming SQL rule engine for edge IoT)**](ankur-paan-rekuiper.md) | Rust reimplementation of LF Edge eKuiper; on one core it held 100,000 msg/s with no loss where eKuiper dropped 95%, per its own harness. | C | 🟡 Holds up in part |
| [**RisingWave (streaming database)**](risingwavelabs-risingwave.md) | Postgres-compatible streaming database in Rust; its 2023 Nexmark run beat Flink 1.16 on 22 of 27 queries, with the 520x and 660x wins on two corner cases. | C | 🟡 Holds up in part |
| [**Rotel (OpenTelemetry collector)**](streamfold-rotel.md) | Rust OpenTelemetry collector; 1.3x the Go Collector's Kafka-to-ClickHouse trace throughput like for like, about 4x after Rotel-specific tuning. | C | 🟡 Holds up in part |
| [**scrape.rs (prometheus-expfmt and prometheus-relabel)**](prometheus-scrape-rs.md) | Official Prometheus Rust crates for exposition decoding and relabeling; the project blog reports 35.8x faster vectorized relabeling and 8.1x faster decoding than Go. | C | 🟡 Holds up in part |
| [**Arroyo (streaming SQL engine)**](arroyosystems-arroyo.md) | Rust streaming SQL engine on Arrow and DataFusion; its '10x faster sliding windows than Flink' rests on two 2023 charts with no Flink version or setup. | D | 🟡 Holds up in part |
| [**Pathway (Python stream processing on a Rust engine)**](pathwaycom-pathway.md) | A Python stream processor on a Rust differential-dataflow engine; on par with Flink for WordCount, about 20x to 50x faster on iterative PageRank in its own 2023 runs. | D | 🟡 Holds up in part |
| [**Vector (observability data pipeline)**](vectordotdev-vector.md) | Rust log and metrics pipeline from Datadog; its README's 2019 throughput wins over Fluent Bit and Logstash were withdrawn by its own harness in 2026. | C | ❌ Doesn't hold up |
