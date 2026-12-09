# Storage

<sub>[fastrust](../../README.md) › [Catalog](../README.md)</sub>

## [Embedded databases](embedded-databases/README.md)

**The default:** SQLite through rusqlite, and RocksDB bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**bbolt-rs (Rust port of Go's bbolt)**](embedded-databases/ambaxter-bbolt-rs.md) | A Rust port of etcd's bbolt that beat the Go original on every benchmark pattern in 2024, by up to 2.4x on random-access reads. | A | ✅ Holds up |
| [**TurboKV (async embedded LSM key-value store)**](embedded-databases/kingroryg-turbokv.md) | An async embedded LSM key-value store whose crash-recoverable mode ingests about 2-4.5x more keys per second than fjall in the authors' write benchmark on an Apple M4. | A | ✅ Holds up |
| [**anchored-leveldb (LevelDB reader)**](embedded-databases/robofinch-anchored-leveldb.md) | A Rust LevelDB reimplementation that scanned a 1 GB Minecraft world about 18% faster than Mojang's C++ fork, and 1.5x faster under memory pressure. | C | ✅ Holds up |
| [**Pigeonhole (embedded wide-column LSM store, Bigtable-style data model)**](embedded-databases/codinganarchy-pigeonhole.md) | Embedded wide-column LSM store: 1.5x-2.2x RocksDB throughput on YCSB at 16 clients, measured through the authors' RocksDB adapter on default settings. | C | ✅ Holds up |
| [**Raft Engine (log-structured store for TiKV's Multi-Raft logs)**](embedded-databases/tikv-raft-engine.md) | A bitcask-style append-only store for Raft logs that replaced RocksDB in TiKV, cutting write I/O by up to 40% and CPU by 10%. | C | ✅ Holds up |
| [**venndb (append-only in-memory table with bitmap-indexed flag columns, against SQLite and a linear scan)**](embedded-databases/plabayo-venndb.md) | Derive-macro in-memory table with a bitmap per flag and label value; a random row matching several filters took about 0.2-29 µs where SQLite took milliseconds, and roaring gets close on some. | C | ✅ Holds up |
| [**AgateDB (Rust port of Badger for TiKV)**](embedded-databases/tikv-agatedb.md) | Experimental Rust port of Badger for TiKV; its own CI shows it 5x to 6x slower than RocksDB at writing small values, faster only at large-value reads. | A | 🟡 Holds up in part |
| [**canopydb (B+tree KV store with a WAL)**](embedded-databases/arthurprs-canopydb.md) | Pure-Rust B+tree KV store with a write-ahead log; beat redb on every test and RocksDB on reads in its author's run, but LMDB still reads faster. | A | 🟡 Holds up in part |
| [**doublets (links storage)**](embedded-databases/linksplatform-doublets-rs.md) | Associative links store that beats SQLite by 10x to 100x on (from, to) link operations but is mostly slower than SQLite when used to store ordinary records. | A | 🟡 Holds up in part |
| [**fjall (pure-Rust LSM-tree)**](embedded-databases/fjall-rs-fjall.md) | Pure-Rust LSM-tree engine; beats RocksDB on batch writes and reads in one comparison, builds in seconds, compacts worse. | A | 🟡 Holds up in part |
| [**Grafeo (embeddable graph database)**](embedded-databases/grafeodb-grafeo.md) | Embeddable Rust graph database with GQL, Cypher, SPARQL and SQL/PGQ; in its own benchmark suite it leads on many pattern-matching and traversal queries but trails NeuG or LadybugDB on others. | A | 🟡 Holds up in part |
| [**heed (LMDB bindings)**](embedded-databases/meilisearch-heed.md) | Typed Rust wrapper over LMDB; fastest reads in redb's comparison, 4.6x RocksDB, but slower batch writes and 3x the disk. | A | 🟡 Holds up in part |
| [**redb (copy-on-write B+tree KV store)**](embedded-databases/cberner-redb.md) | Pure-Rust ACID key-value store; 2.6x faster reads and single commits than RocksDB, but slower batch writes and larger files. | A | 🟡 Holds up in part |
| [**Rollblock (rollbackable block key-value store)**](embedded-databases/ouziel-slama-rollblock.md) | In-memory block-scoped key-value store with instant rollback; 1.4M ops/s on an M4, 35x a naive per-block LMDB baseline that isn't like for like. | A | 🟡 Holds up in part |
| [**rusqlite bulk inserts (cached prepared statements, multi-row batches, one transaction)**](embedded-databases/rusqlite-rusqlite-prepared-batched-inserts.md) | Batching SQLite inserts through rusqlite's cached prepared statements cut 100M inserts from about 3 minutes to 34 seconds. | B | 🟡 Holds up in part |
| [**Bf-Tree (larger-than-memory range index with mini-page buffer pool)**](embedded-databases/microsoft-bf-tree.md) | Microsoft Research's Rust range index; paper claims 2.5x RocksDB on scans and 6x a B-Tree on writes, each against the baseline that flatters it. | C | 🟡 Holds up in part |
| [**KiteSQL (formerly FnckSQL, embedded SQL database)**](embedded-databases/kipdata-kitesql.md) | Embedded SQL database in Rust over a key-value store; its LMDB backend ran TPC-C about 1.2x faster than SQLite, while the default RocksDB backend was slower. | C | 🟡 Holds up in part |
| [**MPEdb (multi-process SQLite-compatible database)**](embedded-databases/punnerud-mpedb.md) | Multi-process, shared-memory SQL database with a sqlite3-compatible C API; 2-3x SQLite's concurrent multi-process writes without fsync, a tie once writes are durable. | C | 🟡 Holds up in part |
| [**Native DB (typed embedded database with secondary indexes on redb)**](embedded-databases/vincent-herlemont-native-db.md) | Typed Rust embedded database on redb; its 'Fast' claim links to benchmarks where SQLite wins most rows, by up to 148x. | C | 🟡 Holds up in part |
| [**sqlite-loadable-rs (framework for SQLite loadable extensions)**](embedded-databases/asg017-sqlite-loadable-rs.md) | Rust framework for SQLite loadable extensions that is far faster than Go extensions but 9% to 66% slower than equivalent C extensions in its own benchmarks. | C | 🟡 Holds up in part |
| [**sqlite-zstd (transparent row-level zstd compression for SQLite)**](embedded-databases/phiresky-sqlite-zstd.md) | SQLite extension that compresses chosen columns row by row with trained zstd dictionaries behind a view, cutting a JSON-heavy database by 75% while making most operations somewhat slower. | C | 🟡 Holds up in part |
| [**Stoolap (embedded SQL database)**](embedded-databases/stoolap-stoolap.md) | A pure-Rust embedded SQL database with MVCC and hybrid row/columnar storage; its own suite beats in-memory SQLite on 50 of 53 operations, the biggest wins coming from index shortcuts. | C | 🟡 Holds up in part |
| [**SurrealKV (LSM-tree KV store with async commit pipeline)**](embedded-databases/surrealdb-surrealkv.md) | Pure-Rust LSM store from SurrealDB; vendor numbers show 7x to 27x RocksDB with per-commit sync, but RocksDB writes 2x faster without it. | C | 🟡 Holds up in part |
| [**SurrealMX (in-memory MVCC key-value engine)**](embedded-databases/surrealdb-surrealmx.md) | Lock-free in-memory MVCC key-value store from SurrealDB; 2.6x to 28x the throughput of in-memory RocksDB on its makers' benchmark, with persistence off. | C | 🟡 Holds up in part |
| [**Turso (SQLite-compatible database engine rewritten in Rust), concurrent writes**](embedded-databases/tursodatabase-turso.md) | SQLite-compatible Rust database with MVCC concurrent writers; up to 4x SQLite's write throughput only when transactions hold the lock while doing CPU work. | C | 🟡 Holds up in part |
| [**uindex (in-memory PEG-structured index)**](embedded-databases/crates-io-crates-uindex.md) | Experimental in-memory index over PEG-parsed facts that beat in-memory SQLite driven from Python on simple inserts and lookups, but not on a join. | C | 🟡 Holds up in part |
| [**yakv (B-tree key-value store, against LMDB, LevelDB and RocksDB)**](embedded-databases/knizhnik-yakv.md) | Small B-tree KV store with WAL; its README shows faster writes than LevelDB/RocksDB but slower reads and medium transactions than LMDB. | C | 🟡 Holds up in part |
| [**rust-speedb (Rust bindings to Speedb, a RocksDB fork)**](embedded-databases/speedb-io-rust-speedb.md) | Rust bindings to Speedb, a RocksDB fork claiming up to 155% faster overwrites from a memtable the bindings' typed API can't select. | D | 🟡 Holds up in part |
| [**Sanakirja (copy-on-write B-tree KV store)**](embedded-databases/nest-pijul-com-pijul-sanakirja.md) | Pijul's copy-on-write B-tree store; its 20-50% lead over LMDB did not reproduce: 1.4x slower reads in an independent run, writes at parity. | A | ❌ Doesn't hold up |
| [**sled (Bw-tree-style embedded KV store)**](embedded-databases/spacejam-sled.md) | Lock-free embedded KV store whose LSM-like write claim fails: batch writes 1.9x slower than RocksDB, slowest bulk load tested. | A | ❌ Doesn't hold up |

## [Database servers and SQL caches](database-servers/README.md)

**The default:** PostgreSQL or MySQL, scaled up or with read replicas.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**DeltaX / pg_deltax (columnar time-series extension for PostgreSQL)**](database-servers/xataio-deltax.md) | PostgreSQL extension in Rust that compresses old time partitions into columnar segments; 6x faster than TimescaleDB hot and 11x cold on ClickBench. | B | ✅ Holds up |
| [**KiviDB (Redis-compatible server)**](database-servers/kividbio-kividb.md) | Multi-threaded Redis-protocol server that independently measured about 8.6x the throughput of single-threaded Redis 8.10 on a 64-core machine. | B | ✅ Holds up |
| [**ParticleDB (database for AI agents, pdb_segment columnar tables)**](database-servers/particledb-ai.md) | Closed-source relational, key-value and vector database for AI agents; on ClickBench its columnar tables beat DuckDB 2.4x hot and match ClickHouse on big machines. | B | ✅ Holds up |
| [**pgrust (PostgreSQL rewritten in Rust, with the Gravity engine and pgrcolumnar)**](database-servers/malisper-pgrust.md) | PostgreSQL rewritten in Rust with a JIT-compiled vectorized engine and columnar tables; on ClickBench it beats ClickHouse 2.2x hot and 6.5x cold on a c6a.4xlarge. | B | ✅ Holds up |
| [**ScramDB (PostgreSQL-compatible HTAP database)**](database-servers/scramdb-com.md) | Closed-source, PostgreSQL-compatible HTAP database; on ClickBench it is 390x faster than stock PostgreSQL and ahead of distributed rivals, but level with DuckDB. | B | ✅ Holds up |
| [**kevy (pure-Rust, Redis-compatible key-value server, also embeddable)**](database-servers/goliajp-kevy.md) | Redis-protocol server in pure Rust: 1.35x-2.6x Redis 8.10 and about 2-3.5x valkey 9.1 throughput on 4 cores, pipelined, in a careful first-party run. | C | ✅ Holds up |
| [**RadixOx**](database-servers/joshuabouchat-radixox.md) | A Redis-protocol key-value server on an adaptive radix tree and a hand-written io_uring loop, about 1.4x-1.6x Valkey's throughput on one to three cores. | C | ✅ Holds up |
| [**d-engine**](database-servers/deventlab-d-engine.md) | Embeddable Raft coordination engine (KV, watches, leader election); ahead of etcd on writes with an experimental log store, behind on single-client writes by default. | A | 🟡 Holds up in part |
| [**PgDog (PostgreSQL pooler, load balancer and sharding proxy)**](database-servers/pgdogdev-pgdog.md) | Multi-threaded Rust Postgres pooler and sharding proxy; ahead of PgBouncer at high connection counts on an 8-core box, behind it on a 4 vCPU VM in an independent test. | B | 🟡 Holds up in part |
| [**Ember (Redis-compatible distributed cache)**](database-servers/kacy-ember.md) | Rust Redis-compatible cache with Raft and sharding; 1.8-1.9x Redis in redis-benchmark, but behind Redis on mixed memtier workloads and p99 latency. | C | 🟡 Holds up in part |
| [**FeOx Server (Redis-compatible server)**](database-servers/mehrantsi-feox-server.md) | Redis-protocol server on the FeOxDB engine; about 2x Redis's pipelined throughput on a 16-core Mac, against a Redis of unstated version and configuration. | C | 🟡 Holds up in part |
| [**Lux (Redis-compatible database)**](database-servers/lux-db-lux.md) | Sharded, multi-threaded Redis-protocol database whose withdrawn 2026 benchmark beat Redis only on deeply pipelined single-key commands. | C | 🟡 Holds up in part |
| [**Noria**](database-servers/mit-pdos-noria.md) | Research dataflow database that keeps SQL query results materialized and reported 5x the throughput of MySQL on a Lobsters-like workload. | C | 🟡 Holds up in part |
| [**pg_jsonschema (JSON Schema validation for PostgreSQL, built with pgrx)**](database-servers/supabase-pg-jsonschema.md) | A thin pgrx wrapper over the jsonschema crate for JSON Schema CHECK constraints; 3.3x faster than the PL/pgSQL postgres-json-schema on one small schema, down from the ~15x it first claimed. | C | 🟡 Holds up in part |
| [**PL/Rust (trusted Rust procedural language for PostgreSQL)**](database-servers/tcdi-plrust.md) | A trusted procedural language that compiles CREATE FUNCTION bodies to native code with pgrx; AWS measured it 4.4x faster than PL/pgSQL on one numeric array function in 2023. | C | 🟡 Holds up in part |
| [**Readyset (SQL query cache for Postgres and MySQL)**](database-servers/readysettech-readyset.md) | Rust caching proxy for Postgres and MySQL that keeps query results fresh from replication; 2x Postgres on all-hit key lookups, 6x-26x on heavy GitLab queries. | C | 🟡 Holds up in part |
| [**SpacetimeDB**](database-servers/clockworklabs-spacetimedb.md) | Database that runs app logic in-process as modules; vendor run: 279k TPS vs 10.7k for Bun + Drizzle + Postgres on transfers, against an ORM-round-trip baseline. | C | 🟡 Holds up in part |
| [**Straum (incrementally maintained GROUP BY aggregates fed by PostgreSQL logical replication)**](database-servers/janbjorge-straum.md) | Keeps PostgreSQL GROUP BY results in memory, updated from the replication stream: thousands of times faster than rescanning and 5.6x-269x faster than a materialized view on its dashboard queries. | C | 🟡 Holds up in part |
| [**SurrealDB (multi-model database server)**](database-servers/surrealdb-surrealdb.md) | Multi-model database in Rust; on its own crud-bench it writes single records 1.6x-2.1x faster than PostgreSQL 18 but reads and scans 1.6x-2.3x slower. | C | 🟡 Holds up in part |
| [**mkii (experimental Redis-compatible server)**](database-servers/nemosupremo-mkii.md) | Experimental thread-per-core Redis clone; 35% slower than Redis 3.2.12 on one core, and ahead (about 3x at 8 threads, from bar charts) only against single-threaded Redis. | D | 🟡 Holds up in part |
| [**PostgresML (pgml, a pgrx machine-learning extension for PostgreSQL)**](database-servers/postgresml-postgresml.md) | Machine learning inside Postgres as a pgrx extension; its 2022 posts claim 10x over SQL and PL/pgSQL for vector math and 8-40x over a Python+Redis inference service, all from chart-only benchmarks. | D | 🟡 Holds up in part |
| [**TrailBase (application server on SQLite)**](database-servers/trailbaseio-trailbase.md) | A single-file Firebase-style backend on SQLite and axum whose own benchmarks insert records 11x faster than PocketBase and 40x faster than Supabase. | D | 🟡 Holds up in part |
| [**BonsaiDb (Rust document database on the Nebari storage engine)**](database-servers/khonsulabs-bonsaidb.md) | A Rust-native document database whose 2022 benchmark showing it ahead of PostgreSQL was retracted by its author after finding its writes were never fsynced. | C | ❌ Doesn't hold up |
| [**EvolvSQL, formerly pgRx (PostgreSQL-compatible engine on BEAM + Rust)**](database-servers/jagritgumber-evolvsql.md) | Experimental PostgreSQL-wire engine on BEAM + Rust; its 2x throughput has no data and its 100x memory claim sums shared pages into Postgres RSS. | D | ❌ Doesn't hold up |

## [Dataframes and query engines](query-engines/README.md)

**The default:** DuckDB through the duckdb crate (pandas for dataframe code, Apache Spark for distributed jobs).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ArrowMetal (datafusion-arrowmetal GPU optimizer rule)**](query-engines/singhpratech-arrowmetal.md) | DataFusion optimizer rule that runs large sorts and some group-bys on the Apple silicon GPU: full sorts 6.9-28.8x faster than DataFusion on an M4 Max. | A | ✅ Holds up |
| [**CtrlB (observability data lake, query engine over Parquet)**](query-engines/ctrlb-ai.md) | Closed-source observability lake that queries Parquet in place; its October ClickBench run is 2.4-3.9x faster than DuckDB hot, though native ClickHouse still leads. | B | ✅ Holds up |
| [**Krishiv (Spark-compatible engine)**](query-engines/krishivai-krishiv-engine.md) | Spark-compatible SQL and DataFrame engine in Rust, run in-process with no JVM; 10.4x faster than Spark 4.2.0 on TPC-H SF100 and 7x on ClickBench. | B | ✅ Holds up |
| [**Pivot (Pivotlake analytics database on Parquet, Iceberg and Delta Lake)**](query-engines/pivotlake-pivot.md) | Rust analytics database that queries Parquet, Iceberg and Delta Lake in place; on ClickBench it beats DuckDB 2-3x and matches or beats native ClickHouse. | B | ✅ Holds up |
| [**Sail (Spark-compatible engine)**](query-engines/lakehq-sail.md) | Rust engine built on DataFusion that serves Spark SQL and DataFrame code over Spark Connect; about 10x faster than Spark on TPC-H, and 2x-16x on ClickBench. | B | ✅ Holds up |
| [**DataFusion Comet (native Spark accelerator)**](query-engines/apache-datafusion-comet.md) | Spark plugin that runs Spark SQL operators natively on DataFusion; 2x faster than Spark 4.2 on 1 TB TPC-DS, but no faster on ClickBench in an older release. | C | ✅ Holds up |
| [**streaming-sql-engine Rust join kernels (sse_native)**](query-engines/ierofantis-streaming-sql-engine.md) | Rust join kernels for a Python streaming SQL engine that join two multi-million-row CSV files about 2.4x faster than DuckDB with about a tenth of its memory, for that one narrow job. | C | ✅ Holds up |
| [**Apache SedonaDB (single-node spatial query engine)**](query-engines/apache-sedona-db.md) | A DataFusion-based single-node engine with geospatial types built in; on SpatialBench it finishes spatial and KNN joins DuckDB 1.4 can't, ties on simple filters, loses on spatial aggregation. | A | 🟡 Holds up in part |
| [**datafusion-uwheel (µWheel index optimizer for DataFusion)**](query-engines/uwheel-datafusion-uwheel.md) | DataFusion optimizer rule that answers time-range aggregates from pre-built µWheel indexes; about 1,000x faster than a scan for COUNT and SUM at the median, but only for indexed aggregates. | A | 🟡 Holds up in part |
| [**LocustDB (in-memory analytics database)**](query-engines/cswinter-locustdb.md) | Experimental in-memory columnar analytics database whose 2018 taxi-ride benchmark beat ClickHouse 1.1 by 1.1x to 10.9x on the comparable queries, with a self-reported median of 3.6x. | A | 🟡 Holds up in part |
| [**logq (SQL/PartiQL query engine for log files)**](query-engines/mno2-logq.md) | Columnar, multi-core SQL (PartiQL) CLI for log files; 2-8x faster than the DuckDB CLI on 100-220 MB files, largely because DuckDB pays about 47 ms of start-up and schema detection per run. | A | 🟡 Holds up in part |
| [**Nemo (Datalog rule engine)**](query-engines/knowsys-nemo.md) | Rust in-memory Datalog rule engine; in its 2023 paper it beat VLog on hard reasoning tasks (5.1 s vs timeout, 62 s vs OOM, 12x on GALEN) but was slower on the smallest benchmark. | A | 🟡 Holds up in part |
| [**Apache DataFusion (embeddable SQL query engine)**](query-engines/apache-datafusion.md) | Extensible Rust SQL engine over Arrow and Parquet; its 'fastest Parquet engine' ClickBench claim held on hot runs in 2024, but DuckDB 2.0 is now level or ahead. | B | 🟡 Holds up in part |
| [**Daft (distributed dataframe engine)**](query-engines/eventual-inc-daft.md) | Python dataframe and SQL engine with a Rust core for tabular and multimodal data; 3.3x Spark on its own old TPC-H run, 2.4x on ClickBench, but well behind DuckDB on one machine. | B | 🟡 Holds up in part |
| [**Polars (DataFrame and SQL query engine)**](query-engines/pola-rs-polars.md) | Rust DataFrame and SQL engine; about 100x faster than pandas, but its 'fastest on every benchmark' lead over DuckDB holds only on the machines and sizes its page shows. | B | 🟡 Holds up in part |
| [**roastedDuck (DuckDB 1.5.6-compatible engine ported to Rust)**](query-engines/amirbaron-roastedduck.md) | Independent Rust reimplementation of DuckDB 1.5.6; within 2% of DuckDB on ClickBench at 16 vCPU, but up to 2.3x slower on 192-vCPU machines. | B | 🟡 Holds up in part |
| [**Spice.ai OSS (Cayenne accelerator)**](query-engines/spiceai-spiceai.md) | SQL federation and acceleration runtime on DataFusion; its Cayenne accelerator beats plain DataFusion hot on ClickBench, but not standalone DuckDB as its blog implies. | B | 🟡 Holds up in part |
| [**Apache Auron, formerly Blaze (native Spark accelerator)**](query-engines/apache-auron.md) | Kuaishou's Spark plugin, now an Apache top-level project, that runs Spark plans natively on DataFusion; ~2x on its own TPC-H/TPC-DS runs, 1.2x on ClickBench. | C | 🟡 Holds up in part |
| [**Ballista (distributed DataFusion)**](query-engines/apache-datafusion-ballista.md) | Distributed SQL engine that runs DataFusion plans across a cluster; its 2.3x-3.6x over Spark is first-party, against Spark 4.1.3 run separately. | C | 🟡 Holds up in part |
| [**Craton Bolt (JIT-compiled GPU SQL engine, against DuckDB and PostgreSQL)**](query-engines/craton-co-craton-bolt.md) | Rust SQL engine that JIT-compiles each query to a PTX kernel: big wins on VRAM-resident scalar math, parity or worse than DuckDB on scans and multi-column OLAP. | C | 🟡 Holds up in part |
| [**Databend (cloud data warehouse)**](query-engines/databendlabs-databend.md) | Rust cloud data warehouse on object storage; its 1.25x-faster-than-Snowflake claim is a 2024 first-party TPC-H run, and independent runs have it well behind ClickHouse. | C | 🟡 Holds up in part |
| [**fastdedup (exact and MinHash dataset deduplication CLI)**](query-engines/wapplewhite4-data-dedup.md) | Single-machine Rust deduplicator for LLM training data: 2.7x faster than a DuckDB query for exact dedup of FineWeb-10BT, against a baseline query that isn't the fast way to do it in DuckDB. | C | 🟡 Holds up in part |
| [**FrankenPandas (Rust reimplementation of the pandas API, against pandas)**](query-engines/dicklesworthstone-frankenpandas.md) | Rust clone of the pandas API: about 4x faster than pandas on the benchmark lanes that passed its gate, timed from Rust, not through its Python binding. | C | 🟡 Holds up in part |
| [**kirby (RubyGems.org log parser)**](query-engines/rubytogether-kirby.md) | RubyGems.org's Rust log parser; 25.7x faster per CPU than the author's single-threaded Ruby script on the same laptop, while the 230x and 673x headlines compare against a PySpark job on AWS Glue. | C | 🟡 Holds up in part |
| [**timeseries-table-format (Parquet time-series table format on DataFusion, against ClickHouse, PostgreSQL and Delta)**](query-engines/mag1cfrog-timeseries-table-format.md) | Rust table format managing time-indexed Parquet segments with DataFusion SQL; its 7.7x ingest win compares Parquet appends with CSV loads, and aggregations tie ClickHouse. | C | 🟡 Holds up in part |
| [**ConnectorX (database-to-dataframe loader)**](query-engines/sfu-db-connector-x.md) | Rust loader from SQL databases straight into Arrow or pandas; 13x faster than pandas.read_sql with 4 parallel partitions, 2x-5x without them (2021 numbers). | D | 🟡 Holds up in part |
| [**DuckFlight (DuckDB server extension)**](query-engines/sidequery-duckflight-extension.md) | DuckDB extension that serves the open database over PostgreSQL, Flight SQL and HTTP; its ClickBench lead over DuckDB is a long-lived process, not a faster engine. | B | ❌ Doesn't hold up |
| [**TensorBase**](query-engines/tensorbase-tensorbase.md) | A ClickHouse-compatible OLAP server in Rust that beat ClickHouse 3.1x on one in-memory sum but was 6.7x slower on a group-by; abandoned in 2022. | C | ❌ Doesn't hold up |
| [**PardoX (closed-source Rust DataFrame engine with Python, Node.js and PHP SDKs)**](query-engines/betoalien-pardox.md) | DataFrame engine shipped as prebuilt Rust binaries for Python, Node and PHP, with 5-30x claims against pandas and Python database drivers that have no scripts, hardware or source behind them. | D | ❌ Doesn't hold up |

## [Vector similarity search](vector-search/README.md)

**The default:** faiss or hnswlib through bindings (pgvector inside Postgres).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**kANNolo (approximate nearest neighbor search library)**](vector-search/tuskanny-kannolo.md) | Modular Rust ANN library (HNSW, IVF, PQ, RaBitQ); in its authors' 2026 paper 2.2-2.8x hnswlib's throughput at 99% accuracy with half-size indexes, and IVF 1.2-4.1x faster than FAISS. | A | ✅ Holds up |
| [**SutraDB (embedded hybrid vector search engine)**](vector-search/sam-codesai-sutradb.md) | An embedded Rust vector database (HNSW, BM25, sparse and ColBERT) that built 1.9x faster than ChromaDB and answered queries about 5x faster, filtered ones over 200x, on the same host. | A | ✅ Holds up |
| [**FastPlaid (multi-vector late-interaction search)**](vector-search/lightonai-fast-plaid.md) | Rust/libtorch rewrite of the PLAID multi-vector (ColBERT) search engine, serving 1.7-6.5x the queries per second of the original on an H100. | C | ✅ Holds up |
| [**VecLite**](vector-search/thealpha93-veclite.md) | Client-side vector search with a Rust/WASM SIMD flat index: about 4x faster than a plain JavaScript cosine loop at 10k-100k vectors. | C | ✅ Holds up |
| [**wasm-similarity (Rust/WebAssembly vector distance functions for JavaScript)**](vector-search/geoffsee-wasm-similarity.md) | Rust/WebAssembly cosine, Euclidean and Jaccard functions for JavaScript that run 1.3-2.1x faster than plain TypeScript or ml-distance on 3072-dimension Float64Arrays, and slower at 256. | C | ✅ Holds up |
| [**Qdrant (vector database server)**](vector-search/qdrant-qdrant.md) | Rust vector database server; leads throughput in its own 2024 benchmark against Milvus, Weaviate, Elasticsearch and Redis, but competitors' later runs put Postgres and Milvus ahead. | B | 🟡 Holds up in part |
| [**arroy (Annoy-style ANN index on LMDB)**](vector-search/meilisearch-arroy.md) | Rust port of Spotify's Annoy onto LMDB; built its trees 1.3-1.5x faster than Annoy and fit more vectors in RAM, but only build time was compared and Meilisearch has moved to hannoy. | C | 🟡 Holds up in part |
| [**EdgeVec (HNSW vector search in WebAssembly)**](vector-search/matte1782-edgevec.md) | Browser-side HNSW vector database in Rust/WASM; by its own table native hnswlib searches about 4x faster, and the 24x win is over a k-d tree library. | C | 🟡 Holds up in part |
| [**fast-hnsw**](vector-search/nataliyakosmyna-fast-hnsw.md) | Pure-Rust HNSW index that inserts and searches 1.4x to 3.7x faster than hnsw_rs single-threaded, at the cost of much lower recall than rust-cv's hnsw on larger high-dimensional sets. | C | 🟡 Holds up in part |
| [**HaystackDB (binary-quantized, disk-backed vector database)**](vector-search/carsonpo-haystackdb.md) | Rust vector database that brute-forces binary embeddings from disk; claims ~10x over a FAISS flat index, but the FAISS setup is unpublished. | C | 🟡 Holds up in part |
| [**mih-rs (multi-index hashing for Hamming search)**](vector-search/kampersanda-mih-rs.md) | Multi-index hashing for exact Hamming-space neighbour search; its 19-94x lead over linear search is measured against a scan that allocates and fully sorts all 10 million distances per query. | C | 🟡 Holds up in part |
| [**TriviumDB (embedded vector, graph and document store)**](vector-search/astrmira-triviumdb.md) | Embedded Rust vector/graph/document store; 6.67x pgvector's QPS on plain vector search and far lower latency under tight RAM caps, but slower on selective filters and hybrid queries. | C | 🟡 Holds up in part |
| [**turbovec (TurboQuant vector index)**](vector-search/ryancodrai-turbovec.md) | In-process 2- and 4-bit quantized vector index (Google's TurboQuant); 3.8x-5.1x faster search than FAISS FastScan at 100K vectors, with no training step. | C | 🟡 Holds up in part |
| [**USearch (HNSW-style vector index, Rust bindings to a C++ core)**](vector-search/unum-cloud-usearch.md) | Embeddable HNSW-style vector index with Rust bindings; its crate README claims 10x faster than FAISS, but the authors' 2026 reruns show 1.9-4.4x faster builds and level to 3.7x faster search. | C | 🟡 Holds up in part |
| [**Chroma 1.0 (Rust core)**](vector-search/chroma-core-chroma.md) | Open-source embedding database whose 1.0 release moved the core from Python to Rust; the vendor reports 3-5x faster local writes and queries. | D | 🟡 Holds up in part |
| [**imesde (in-memory streaming vector search, against Qdrant)**](vector-search/imesde-imesde.md) | RAM-only, sharded brute-force vector search with ONNX embedding; its 8.8x over 'Qdrant' was measured against qdrant-client's Python local mode, not the Rust server. | C | ❌ Doesn't hold up |
| [**vectX, formerly DistX (Qdrant-compatible vector database)**](vector-search/antonellof-vectx.md) | Qdrant-API-compatible in-memory vector store; announced as 6.3x faster than Qdrant, but its own performance page shows identical numbers and Redis faster. | C | ❌ Doesn't hold up |

## [Streaming, logging and analytics servers](data-infrastructure/README.md)

**The default:** Kafka, Flink, Elasticsearch, Logstash/Fluentd/Fluent Bit, InfluxDB.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**apitap (database-to-database ingestion engine)**](data-infrastructure/apitap-apitap-lib.md) | Rust table-copy engine with a Python API; its checksum-validated runs beat ingestr 9-24x and dlt 35-130x, and still finish in a 256 MB container where those OOM. | A | ✅ Holds up |
| [**EsMetrics (VictoriaMetrics single-node rewritten in Rust)**](data-infrastructure/softalink-esmetrics.md) | A from-scratch Rust VictoriaMetrics single-node that answers TSBS queries byte-for-byte identically and beats the Go release on ingest, every query type, CPU time and memory. | A | ✅ Holds up |
| [**MorletDB (PostgreSQL extension for waveform recordings)**](data-infrastructure/merkhet-io-morletdb.md) | PostgreSQL extension for high-rate waveforms: 15x faster ingest and 5x faster long reads than TimescaleDB, in a fifth of its compressed size. | A | ✅ Holds up |
| [**mq-bridge (message and data routing engine, mq-bridge-app CLI)**](data-infrastructure/marcomq-mq-bridge.md) | Rust routing engine for Kafka, NATS, databases and files that ran equal-work pipelines 11.7x to 19.5x faster than Redpanda Connect and 1.8x faster than Vector Kafka-to-Kafka. | A | ✅ Holds up |
| [**WarpParse (log parsing and ETL engine, against Vector and Logstash)**](data-infrastructure/wp-labs-warp-parse.md) | Rust log-parsing ETL engine with its own WPL/OML rule languages: 1.6-7.7x Vector's parse throughput on 8 vCPUs, partly by using more cores. | A | ✅ Holds up |
| [**BOOM (Rust astronomical alert broker for ZTF and Rubin/LSST streams)**](data-infrastructure/boom-astro-boom.md) | Rust alert broker for ZTF and Rubin/LSST; about 7x the throughput of the team's Python broker Kowalski on the same night of alerts, with 1 GB vs 13 GB of worker memory. | C | ✅ Holds up |
| [**Renoir (distributed dataflow processing platform)**](data-infrastructure/deib-polimi-renoir.md) | Rust dataflow engine with a Flink-like API; in its paper 6x faster than Flink on word count, 3.4-57.8x on Nexmark and near hand-written MPI, though MPI won triangle counting. | C | ✅ Holds up |
| [**GreptimeDB (observability database for metrics, logs and traces)**](data-infrastructure/greptimeteam-greptimedb.md) | Rust database for metrics, logs and traces on object storage; about 2x faster than Elasticsearch on JSONBench, but no longer first and behind ClickHouse. | B | 🟡 Holds up in part |
| [**Parseable (observability data lake for logs, metrics and traces)**](data-infrastructure/parseablehq-parseable.md) | Rust observability store that writes logs to Parquet on object storage and queries them with DataFusion; 2-3x faster than Elasticsearch on ClickBench, but well behind ClickHouse. | B | 🟡 Holds up in part |
| [**Supabase ETL (Postgres change data capture)**](data-infrastructure/supabase-etl.md) | Postgres logical replication as a Rust library and replicator; an independent benchmark measured 26 ms tail latency and 13 MB against Debezium Server's 848 ms and 1.6 GB at 200 changes/s. | B | 🟡 Holds up in part |
| [**ape-dts (MySQL/Postgres/Mongo/Redis data migration and CDC)**](data-infrastructure/apecloud-ape-dts.md) | Rust data-migration and CDC tool; its 2024 benchmark had it 6-31x Debezium's rows/s for MySQL to MySQL, a comparison the current docs no longer carry. | C | 🟡 Holds up in part |
| [**BrewFS**](data-infrastructure/brewfs-brewfs.md) | FUSE filesystem on object storage, a JuiceFS alternative; higher fio throughput than JuiceFS in its own run, but a far worse write tail. | C | 🟡 Holds up in part |
| [**Curvine (distributed cache file system)**](data-infrastructure/curvineio-curvine.md) | A Rust distributed cache over object storage that reports up to 3.7x Alluxio's read throughput, though against Alluxio's own published numbers rather than a shared run. | C | 🟡 Holds up in part |
| [**Feldera (incremental SQL engine)**](data-infrastructure/feldera-feldera.md) | Rust engine that keeps SQL views up to date incrementally; its 2024 Nexmark run beat Flink 1.15 on 18 of 19 queries, 2.2x by geometric mean and up to 6.2x. | C | 🟡 Holds up in part |
| [**Materialize (incrementally maintained SQL views)**](data-infrastructure/materializeinc-materialize.md) | Postgres-compatible Rust engine that keeps SQL views incrementally up to date; its 2024 test answered one complex view hundreds of times faster than an Aurora replica recomputing it. | C | 🟡 Holds up in part |
| [**OpenObserve (logs, metrics and traces platform)**](data-infrastructure/openobserve-openobserve.md) | Rust observability backend on Parquet and object storage; its own 1.1 TB test shows 8x better compression and 4-32x faster aggregations than Elasticsearch, not the README's 140x. | C | 🟡 Holds up in part |
| [**promql-rs (PromQL engine on DataFusion)**](data-infrastructure/prometheus-community-promql-rs.md) | Experimental PromQL engine compiling queries to DataFusion plans; the Prometheus blog reports 4.8-24x faster 100k-series range queries than Go Prometheus. | C | 🟡 Holds up in part |
| [**ReductStore (time-series blob store)**](data-infrastructure/reductstore-reductstore.md) | Rust time-series store for blobs (images, sensor packets); the vendor measured 9x to 83x MinIO's blob throughput, but against a MinIO client that writes and lists one object at a time. | C | 🟡 Holds up in part |
| [**rekuiper (streaming SQL rule engine for edge IoT)**](data-infrastructure/ankur-paan-rekuiper.md) | Rust reimplementation of LF Edge eKuiper; on one core it held 100,000 msg/s with no loss where eKuiper dropped 95%, per its own harness. | C | 🟡 Holds up in part |
| [**RisingWave (streaming database)**](data-infrastructure/risingwavelabs-risingwave.md) | Postgres-compatible streaming database in Rust; its 2023 Nexmark run beat Flink 1.16 on 22 of 27 queries, with the 520x and 660x wins on two corner cases. | C | 🟡 Holds up in part |
| [**Rotel (OpenTelemetry collector)**](data-infrastructure/streamfold-rotel.md) | Rust OpenTelemetry collector; 1.3x the Go Collector's Kafka-to-ClickHouse trace throughput like for like, about 4x after Rotel-specific tuning. | C | 🟡 Holds up in part |
| [**rrinlog (nginx access logs into SQLite)**](data-infrastructure/nickbabcock-rrinlog.md) | A one-purpose nginx-log-to-SQLite ingester that used about 100x less memory and 1000x less CPU than an idle Elasticsearch on a home server in 2017; not a general Elasticsearch replacement. | C | 🟡 Holds up in part |
| [**scrape.rs (prometheus-expfmt and prometheus-relabel)**](data-infrastructure/prometheus-scrape-rs.md) | Official Prometheus Rust crates for exposition decoding and relabeling; the project blog reports 35.8x faster vectorized relabeling and 8.1x faster decoding than Go. | C | 🟡 Holds up in part |
| [**Arroyo (streaming SQL engine)**](data-infrastructure/arroyosystems-arroyo.md) | Rust streaming SQL engine on Arrow and DataFusion; its '10x faster sliding windows than Flink' rests on two 2023 charts with no Flink version or setup. | D | 🟡 Holds up in part |
| [**Pathway (Python stream processing on a Rust engine)**](data-infrastructure/pathwaycom-pathway.md) | A Python stream processor on a Rust differential-dataflow engine; on par with Flink for WordCount, about 20x to 50x faster on iterative PageRank in its own 2023 runs. | D | 🟡 Holds up in part |
| [**Vector (observability data pipeline)**](data-infrastructure/vectordotdev-vector.md) | Rust log and metrics pipeline from Datadog; its README's 2019 throughput wins over Fluent Bit and Logstash were withdrawn by its own harness in 2026. | C | ❌ Doesn't hold up |

## [SQL drivers and ORMs](sql-drivers/README.md)

**The default:** sqlx and Diesel.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Clorinde (SQL-first code generator for tokio-postgres)**](sql-drivers/halcyonnouveau-clorinde.md) | Generates typed Rust from SQL files on top of tokio-postgres; matches hand-written tokio-postgres and loads rows 2x to 2.7x faster than sqlx. | A | ✅ Holds up |
| [**mysql (synchronous MySQL driver)**](sql-drivers/blackbeam-rust-mysql-simple.md) | Blocking MySQL driver; 1.6x faster than sqlx on 10,000-row selects and 1.3x on one-row selects in Diesel's suite, level on inserts. | A | ✅ Holds up |
| [**rusqlite (synchronous SQLite driver)**](sql-drivers/rusqlite-rusqlite.md) | Synchronous SQLite bindings; queries ran 11x to 49x faster than sqlx's async SQLite driver in Diesel's nightly suite. | A | ✅ Holds up |
| [**zero-postgres (sync and async PostgreSQL client)**](sql-drivers/elbaro-zero-postgres.md) | New PostgreSQL client that tops Diesel's select benchmarks: 1.3x faster than tokio-postgres, about 2x sqlx on 10,000 rows. | A | ✅ Holds up |
| [**pgpq (Arrow/Parquet to Postgres binary COPY encoder)**](sql-drivers/adriangb-pgpq.md) | Rust encoder that streams Arrow/Parquet data into Postgres's binary COPY format, loading 2.46M taxi rows in 2.47-3.39 s against 6.10 s for psql's CSV COPY. | C | ✅ Holds up |
| [**rustmy (Rust MySQL/MariaDB driver for Python, DB-API 2.0 and asyncio)**](sql-drivers/m4rc0sx-rustmy.md) | A Rust-core MySQL/MariaDB driver for Python that reads and bulk-inserts about 3x faster than mysqlclient and 8x faster than PyMySQL, with smaller gains through ORMs. | C | ✅ Holds up |
| [**turbosqlite (SQLite for Python with a Rust core, sync and asyncio APIs)**](sql-drivers/4thel00z-turbosqlite.md) | A Rust-core SQLite binding for Python, about 3-4x faster than the sqlite3 module per row and far faster than aiosqlite, with an optional RAM-first commit mode. | C | ✅ Holds up |
| [**Diesel (sync ORM and query builder)**](sql-drivers/diesel-rs-diesel.md) | Rust ORM with compile-time checked queries; loads 10,000-row results 1.2x to 1.4x faster than sqlx, ties it on single rows. | A | 🟡 Holds up in part |
| [**tokio-postgres (async PostgreSQL driver)**](sql-drivers/rust-postgres-rust-postgres.md) | Async PostgreSQL driver; 1.5x to 1.9x faster than sqlx on 10,000-row results, slower on one-row queries in the same suite. | A | 🟡 Holds up in part |
| [**zero-mysql (sync and async MySQL client)**](sql-drivers/elbaro-zero-mysql.md) | Young MySQL client with sync and async APIs; 1.5x to 1.6x faster than sqlx on 10,000-row selects in Diesel's suite, but level with the mysql crate. | A | 🟡 Holds up in part |
| [**arrowsql (mssql-python with its ODBC/C++ core replaced by Rust)**](sql-drivers/bmsuisse-arrowsql.md) | Microsoft's mssql-python API on a pure-Rust TDS client, well ahead of pyodbc on large reads and faster than mssql-python on Arrow, bulk and concurrent workloads, but not uniformly. | C | 🟡 Holds up in part |
| [**Prisma query engine (the native Rust engine behind Prisma Client 2-6)**](sql-drivers/prisma-prisma-engines-query-engine.md) | Prisma's native Rust query engine lost to a TypeScript executor with a Wasm-compiled planner: up to 3.4x slower on large results because of cross-language serialization, so Prisma removed it. | C | 🟡 Holds up in part |

## [Connection pools](connection-pools/README.md)

**The default:** bb8 (async) or r2d2 (sync).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**qp (Quick Pool, lock-free async resource pool)**](connection-pools/astro36-qp.md) | Lock-free async resource pool; 8-11% faster than bb8 at 64 tasks in its author's charts, slower than bb8 at 16 and 256 tasks; unmaintained since 2022. | D | 🟡 Holds up in part |
| [**deadpool (async object and connection pool)**](connection-pools/deadpool-rs-deadpool.md) | Executor-agnostic async object pool; its 'is fast' claim has no numbers, and the one published comparison has it 2.2-3.9x slower than bb8 at checkout. | D | ❌ Doesn't hold up |

## [Redis, Cassandra and message-queue clients](datastore-clients/README.md)

**The default:** redis-rs, cassandra-cpp (DataStax C++ driver), lapin or rdkafka, depending on the backend.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**kafka-crab-js (Kafka client for Node.js on Rust and librdkafka, against KafkaJS)**](datastore-clients/flash-tecnologia-crab-js.md) | Kafka client for Node.js built on Rust, napi-rs and librdkafka that consumed small messages 1.98x faster than KafkaJS in batch mode and 1.40x faster one message at a time, with less JS heap. | A | ✅ Holds up |
| [**rumongo (napi-rs MongoDB read driver for Node.js)**](datastore-clients/piyushbhangale-rumongo.md) | MongoDB read driver for Node in Rust: 1.6-3.7x faster find than the official driver and about 2x faster than Mongoose .lean(), on localhost. | A | ✅ Holds up |
| [**clickhouse-arrow (native-protocol ClickHouse client with Arrow)**](datastore-clients/georgeleepatterson-clickhouse-arrow.md) | ClickHouse client over the native protocol with Arrow RecordBatch I/O; 1.1x to 1.45x faster than the official HTTP client in its own benchmark. | A | 🟡 Holds up in part |
| [**redust (async Redis client and RESP parser)**](datastore-clients/appellation-redust.md) | A small async Redis client whose README shows parity with redis-rs on single commands and about 1.3x on 1000-command pipelines; its RESP parser is several times faster in isolation. | A | 🟡 Holds up in part |
| [**amqprs (async RabbitMQ / AMQP 0-9-1 client)**](datastore-clients/gftea-amqprs.md) | Lock-free async RabbitMQ client; published twice as fast as lapin 2.1 with a third of the CPU in its author's 2023 test, but level with it on consuming. | C | 🟡 Holds up in part |
| [**dgraph-js-native (Neon wrapper of the dgraph-tonic Rust gRPC client, against dgraph-js)**](datastore-clients/xanthous-tech-dgraph-js-native.md) | A 2020 Neon wrapper of a Rust gRPC Dgraph client that ran mutation transactions 1.2x to 2.1x faster than dgraph-js in single runs. | C | 🟡 Holds up in part |
| [**glide-mq (Node.js job queue on Valkey/Redis using the Rust valkey-glide client, against BullMQ)**](datastore-clients/avifenesh-glide-mq.md) | BullMQ-style Node.js job queue that runs 9-38% more jobs per second than BullMQ on ElastiCache by completing and fetching jobs in one server-side call; the Rust part is the valkey-glide client. | C | 🟡 Holds up in part |
| [**kafkit-client (pure-Rust Kafka 4.x client)**](datastore-clients/crates-io-crates-kafkit-client.md) | Young pure-Rust client for Kafka 4.x; its README reports 10x rdkafka's produce rate and 3.7x its consume rate in one local run that cannot be reproduced. | C | 🟡 Holds up in part |
| [**scylla (ScyllaDB Rust Driver, async CQL driver)**](datastore-clients/scylladb-scylla-rust-driver.md) | Pure-Rust shard-aware CQL driver for ScyllaDB and Cassandra; about 3x faster than gocql in a 2021 run, level with the DataStax C++ driver in charts. | C | 🟡 Holds up in part |
| [**fred (async Redis and Valkey client)**](datastore-clients/aembke-fred-rs.md) | Async Redis/Valkey client with automatic pipelining; its own benchmark had it level with redis-rs unpipelined, and its 10x lead came against a pooled, non-sharing redis-rs. | C | ❌ Doesn't hold up |
| [**rumqttc (MQTT client)**](datastore-clients/bytebeamio-rumqtt-rumqttc.md) | Async and blocking MQTT client for Rust; its published 18x lead over Paho Go compares 100 in-flight publishes with one at a time. | C | ❌ Doesn't hold up |
| [**cdrs-tokio (pure-Rust Cassandra/ScyllaDB driver)**](datastore-clients/krojew-cdrs-tokio.md) | A configurable pure-Rust Cassandra driver whose only published benchmark, chart-only from 2021, shows it level with or behind cassandra-cpp rather than faster. | D | ❌ Doesn't hold up |

## [In-memory caches](caches/README.md)

**The default:** A HashMap with hand-written eviction, or the lru crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**fliplru (two-generation LRU cache with a sizing signal)**](caches/ddalton-fliplru.md) | Two-generation LRU: 2.2x faster puts and 1.2x faster gets than the lru crate, but a lower hit ratio at equal memory. | A | ✅ Holds up |
| [**MemoCache (fixed-size memoization cache, against HashMap and BTreeMap)**](caches/codeberg-org-krisvanrens-memo-cache-rs.md) | Fixed-size no_std memoization cache: lookups beat SipHash HashMap up to about 16-32 entries, then its linear scan loses. | C | ✅ Holds up |
| [**quick_cache (S3-FIFO concurrent cache)**](caches/arthurprs-quick-cache.md) | Sharded S3-FIFO cache: up to 5.5x the hit ratio of Mutex<LRU> at similar per-op cost, about 4x faster than Mini Moka. | C | ✅ Holds up |
| [**rust-node-cache (off-heap LRU/TTL cache for Node.js in Rust via napi-rs)**](caches/robertolima-dev-rust-node-cache.md) | An off-heap Rust cache for Node that is about 3-8x slower per operation than lru-cache but takes 102 MB off the V8 heap and cuts a full GC from 26 ms to 1 ms. | C | ✅ Holds up |
| [**cachebox (in-memory caches, Python package)**](caches/awolverp-cachebox.md) | Rust-backed LRU/LFU/TTL caches and memoizing decorators for Python; 1.4-10.5x faster per operation than cachetools in its benchmark, short of the claimed 10-50x. | A | 🟡 Holds up in part |
| [**schnellru (LRU map on one hash table)**](caches/koute-schnellru.md) | LRU map built into one hashbrown table; 1.06x-1.43x faster than the lru crate in a third-party run, short of the README's 'up to 2x'. | A | 🟡 Holds up in part |
| [**moka (TinyLFU concurrent cache, with Mini Moka)**](caches/moka-rs-moka.md) | Caffeine-style cache with TTL and listeners; 4.5x the hit ratio of Mutex<LRU> on a search trace, but 7.3x the per-op cost. | B | 🟡 Holds up in part |
| [**TinyUFO (Pingora's S3-FIFO + TinyLFU concurrent cache)**](caches/cloudflare-pingora-tinyufo.md) | Lock-free S3-FIFO + TinyLFU cache: 21x a Mutex<lru> on contended reads of 100 keys, but slower than Mutex<LRU> on every eviction-heavy trace. | B | 🟡 Holds up in part |
| [**lazy-lru (LRU cache with lazy eviction)**](caches/behzadnouri-lazy-lru.md) | LRU cache that lets itself grow to 2x capacity and evicts in batches: about 1.3x faster gets and 1.6x faster puts than the lru crate in its own benchmark. | C | 🟡 Holds up in part |
| [**OffHeap (off-heap Node.js cache in Rust through napi-rs)**](caches/ryangustav-offheap.md) | Off-heap Rust cache for Node: shorter worst-case GC pauses for very large caches, but 8x slower per operation than lru-cache; its 1.38x win needs forced GCs. | C | 🟡 Holds up in part |
| [**rocket-file-cache (in-memory file cache for Rocket)**](caches/hgzimmerman-rocket-file-cache.md) | Size-bounded in-memory file cache for Rocket 0.4 that served a 1 MB file 11.3x faster than NamedFile, but only 2.2-3.4x faster for 5-10 MB files. | C | 🟡 Holds up in part |
| [**stretto (Rust port of Ristretto)**](caches/al8n-stretto.md) | TinyLFU cache ported from Go's Ristretto; wins hit ratio only on small caches over skewed keys, and 0.8 measured broken. | C | 🟡 Holds up in part |
| [**local_lru (thread-local LRU cache, against moka)**](caches/a-agmon-locallru.md) | Per-thread LRU cache claimed 'nearly twice as fast as moka', but each thread has a private cache while moka shares one; chart only. | D | 🟡 Holds up in part |

## [Files and directories](files-and-directories/README.md)

**The default:** std::fs and walkdir.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**UltraFastFileSearch (UFFS, NTFS file search engine)**](files-and-directories/skyllc-ai-ultrafastfilesearch.md) | A Rust NTFS search engine that reads the Master File Table into a compact index served by a daemon, answering filename queries about 2.8x faster than Everything at the median. | A | ✅ Holds up |
| [**linereader (borrowed-slice line reader)**](files-and-directories/freaky-rust-linereader.md) | Buffered reader that hands out lines as borrowed byte slices; 1.3x BufRead::read_until and 2.1x lines() in a 2019 benchmark. | C | ✅ Holds up |
| [**std fs::DirEntry::metadata relative to the open directory, fstatat instead of lstat (Rust 1.28)**](files-and-directories/std-fs-direntry-metadata-fstatat.md) | Since Rust 1.28, DirEntry::metadata stats the entry relative to the open directory instead of by full path: about 1.3-1.6x faster on a warm cache in its PR. | C | ✅ Holds up |
| [**std::io::copy offloaded to copy_file_range, sendfile and splice on Linux (Rust 1.50)**](files-and-directories/std-io-copy-kernel-copy.md) | Since Rust 1.50, io::copy between std file descriptors on Linux uses copy_file_range, sendfile or splice: 1.4-5.8x faster on 128 KiB copies in its PR. | C | ✅ Holds up |
| [**dircpy (run_par parallel directory copy)**](files-and-directories/woelper-dircpy.md) | Recursive directory copy for Rust with filters; its run_par mode beat cp -r 2.2x-3.9x on an NVMe SSD, while the default sequential run is no faster than cp -r. | A | 🟡 Holds up in part |
| [**io-uring (raw io_uring bindings, file reads)**](files-and-directories/tokio-rs-io-uring.md) | Low-level io_uring bindings from the Tokio project; 35x a sync pread loop on queue-depth-128 O_DIRECT NVMe reads, slower than plain read() on cached files. | B | 🟡 Holds up in part |
| [**memmap2 (memory-mapped file reading)**](files-and-directories/razrfalcon-memmap2-rs.md) | Memory-mapped files for Rust; in ripgrep's 2016 tests about 25-39% faster than buffered reads on one big file, 2.5-4.8x slower across thousands of small files. | B | 🟡 Holds up in part |
| [**dirinventory (multithreaded directory traversal, against GNU find)**](files-and-directories/cehteh-dirinventory.md) | Many-thread directory walker: 15.8x faster than single-threaded GNU find on a huge cached RAID tree, 1.8x on a USB HDD. | C | 🟡 Holds up in part |
| [**fts**](files-and-directories/dalance-fts-rs.md) | A directory walker over libc's fts(3); its 2016 README measured it 2.2x faster than walkdir 0.1.5 when walking /usr. | C | 🟡 Holds up in part |
| [**jwalk (parallel directory walk)**](files-and-directories/byron-jwalk.md) | Parallel, sorted, streaming directory walker on rayon; about 3.6x walkdir on deep trees with 8 threads, no faster on one thread. | C | 🟡 Holds up in part |
| [**ripline (line reader extracted from ripgrep)**](files-and-directories/sstadick-ripline.md) | ripgrep's line buffer as a standalone crate: 8% faster than BufRead::read_until and about 1.9x faster than lines(), with an mmap mode that is faster still. | C | 🟡 Holds up in part |
| [**rust_search (parallel file search library)**](files-and-directories/parthjadhav-rust-search.md) | A file-search library built on the ignore crate's parallel walker; 17x faster than glob in its README, but only 1.09x faster than fd. | C | 🟡 Holds up in part |
| [**scandir-rs (parallel directory walk for Rust and Python)**](files-and-directories/brmmm3-scandir-rs.md) | Parallel directory walker for Rust and Python; 1.5-1.7x faster than walkdir on Linux, 7-42x when every entry's metadata is read. | C | 🟡 Holds up in part |
| [**simple_lines (bounded, buffer-reusing line iterator)**](files-and-directories/mineichen-simple-lines.md) | Line iterator over any Read with a maximum line length that reuses its String buffer; 2.6x faster than BufReader::lines() on a 34 MB file, but slower than linereader and never compared with read_line. | C | 🟡 Holds up in part |
| [**soft-canonicalize (canonicalize paths that may not exist yet)**](files-and-directories/dk26-soft-canonicalize-rs.md) | Canonicalizes not-yet-existing paths; '3x faster' is against Python's pathlib under WSL, not against any Rust path routine. | C | 🟡 Holds up in part |
| [**tree_magic_mini (MIME type detection by type tree; fork of tree_magic)**](files-and-directories/mbrubeck-tree-magic.md) | MIME detection by walking a type tree; its "much faster than file" numbers are a 2017 run of an ancestor on a private folder. | C | ❌ Doesn't hold up |

## [Erasure coding (Reed-Solomon)](erasure-coding/README.md)

**The default:** reed-solomon-erasure.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rusty_erasure (Reed-Solomon erasure coding, against Intel ISA-L)**](erasure-coding/remade-with-rust-rusty-erasure.md) | Pure-Rust, byte-identical port of ISA-L's Reed-Solomon erasure coding that matched or beat Intel's GFNI assembly on one CPU: encode 0.99-1.64x, recovery 1.22-1.26x. | C | ✅ Holds up |
| [**reed-solomon-simd (O(n log n) Reed-Solomon erasure coding, Leopard-RS algorithm)**](erasure-coding/anderstrier-reed-solomon-simd.md) | O(n log n) Reed-Solomon erasure coding over GF(2^16); claims to beat reed-solomon-erasure and three others except small decodes, with no rival numbers shown. | D | 🟡 Holds up in part |

## [Network file sharing clients (SMB, NFS)](network-file-sharing/README.md)

**The default:** The OS built-in SMB client (kernel mount), or the smb crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**smb2 (pure-Rust SMB2/3 client)**](network-file-sharing/vdavid-smb2.md) | Pipelined pure-Rust SMB2/3 client; on one QNAP NAS it beat the native macOS SMB client by 1.3x to 5.1x in most operations and the smb crate by 3x to 8x. | C | ✅ Holds up |

## [S3-compatible object storage](object-storage/README.md)

**The default:** MinIO.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**croit ceph-rust (FlashStore OSD, librustyrados, librustyrbd)**](object-storage/croit-ceph-rust.md) | Clean-room Rust rewrite of the Ceph OSD and RADOS/RBD clients that drops into Ceph clusters; about 1.5x BlueStore throughput on NVMe in vendor tests. | C | 🟡 Holds up in part |
| [**Garage (geo-distributed S3-compatible object store)**](object-storage/git-deuxfleurs-fr-deuxfleurs-garage.md) | A lightweight geo-distributed S3 server; its 2022 self-study beat MinIO on tiny-object inserts and cross-site latency but trailed it on throughput. | C | 🟡 Holds up in part |
| [**RustFS (S3-compatible object storage in Rust)**](object-storage/rustfs-rustfs.md) | Apache-licensed S3-compatible object store in Rust; one migration report shows ~2x MinIO's PUT throughput but 2.7-3.2x slower small-object reads. | C | 🟡 Holds up in part |
