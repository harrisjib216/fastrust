# Database servers and SQL caches

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** PostgreSQL or MySQL, scaled up or with read replicas.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**DeltaX / pg_deltax (columnar time-series extension for PostgreSQL)**](xataio-deltax.md) | PostgreSQL extension in Rust that compresses old time partitions into columnar segments; 6x faster than TimescaleDB hot and 11x cold on ClickBench. | B | ✅ Holds up |
| [**KiviDB (Redis-compatible server)**](kividbio-kividb.md) | Multi-threaded Redis-protocol server that independently measured about 8.6x the throughput of single-threaded Redis 8.10 on a 64-core machine. | B | ✅ Holds up |
| [**ParticleDB (database for AI agents, pdb_segment columnar tables)**](particledb-ai.md) | Closed-source relational, key-value and vector database for AI agents; on ClickBench its columnar tables beat DuckDB 2.4x hot and match ClickHouse on big machines. | B | ✅ Holds up |
| [**pgrust (PostgreSQL rewritten in Rust, with the Gravity engine and pgrcolumnar)**](malisper-pgrust.md) | PostgreSQL rewritten in Rust with a JIT-compiled vectorized engine and columnar tables; on ClickBench it beats ClickHouse 2.2x hot and 6.5x cold on a c6a.4xlarge. | B | ✅ Holds up |
| [**ScramDB (PostgreSQL-compatible HTAP database)**](scramdb-com.md) | Closed-source, PostgreSQL-compatible HTAP database; on ClickBench it is 390x faster than stock PostgreSQL and ahead of distributed rivals, but level with DuckDB. | B | ✅ Holds up |
| [**RadixOx**](joshuabouchat-radixox.md) | A Redis-protocol key-value server on an adaptive radix tree and a hand-written io_uring loop, about 1.4x-1.6x Valkey's throughput on one to three cores. | C | ✅ Holds up |
| [**d-engine**](deventlab-d-engine.md) | Embeddable Raft coordination engine (KV, watches, leader election); ahead of etcd on writes with an experimental log store, behind on single-client writes by default. | A | 🟡 Holds up in part |
| [**PgDog (PostgreSQL pooler, load balancer and sharding proxy)**](pgdogdev-pgdog.md) | Multi-threaded Rust Postgres pooler and sharding proxy; ahead of PgBouncer at high connection counts on an 8-core box, behind it on a 4 vCPU VM in an independent test. | B | 🟡 Holds up in part |
| [**Ember (Redis-compatible distributed cache)**](kacy-ember.md) | Rust Redis-compatible cache with Raft and sharding; 1.8-1.9x Redis in redis-benchmark, but behind Redis on mixed memtier workloads and p99 latency. | C | 🟡 Holds up in part |
| [**FeOx Server (Redis-compatible server)**](mehrantsi-feox-server.md) | Redis-protocol server on the FeOxDB engine; about 2x Redis's pipelined throughput on a 16-core Mac, against a Redis of unstated version and configuration. | C | 🟡 Holds up in part |
| [**Lux (Redis-compatible database)**](lux-db-lux.md) | Sharded, multi-threaded Redis-protocol database whose withdrawn 2026 benchmark beat Redis only on deeply pipelined single-key commands. | C | 🟡 Holds up in part |
| [**pg_jsonschema (JSON Schema validation for PostgreSQL, built with pgrx)**](supabase-pg-jsonschema.md) | A thin pgrx wrapper over the jsonschema crate for JSON Schema CHECK constraints; 3.3x faster than the PL/pgSQL postgres-json-schema on one small schema, down from the ~15x it first claimed. | C | 🟡 Holds up in part |
| [**PL/Rust (trusted Rust procedural language for PostgreSQL)**](tcdi-plrust.md) | A trusted procedural language that compiles CREATE FUNCTION bodies to native code with pgrx; AWS measured it 4.4x faster than PL/pgSQL on one numeric array function in 2023. | C | 🟡 Holds up in part |
| [**Readyset (SQL query cache for Postgres and MySQL)**](readysettech-readyset.md) | Rust caching proxy for Postgres and MySQL that keeps query results fresh from replication; 2x Postgres on all-hit key lookups, 6x-26x on heavy GitLab queries. | C | 🟡 Holds up in part |
| [**Straum (incrementally maintained GROUP BY aggregates fed by PostgreSQL logical replication)**](janbjorge-straum.md) | Keeps PostgreSQL GROUP BY results in memory, updated from the replication stream: thousands of times faster than rescanning and 5.6x-269x faster than a materialized view on its dashboard queries. | C | 🟡 Holds up in part |
| [**SurrealDB (multi-model database server)**](surrealdb-surrealdb.md) | Multi-model database in Rust; on its own crud-bench it writes single records 1.6x-2.1x faster than PostgreSQL 18 but reads and scans 1.6x-2.3x slower. | C | 🟡 Holds up in part |
| [**PostgresML (pgml, a pgrx machine-learning extension for PostgreSQL)**](postgresml-postgresml.md) | Machine learning inside Postgres as a pgrx extension; its 2022 posts claim 10x over SQL and PL/pgSQL for vector math and 8-40x over a Python+Redis inference service, all from chart-only benchmarks. | D | 🟡 Holds up in part |
| [**TrailBase (application server on SQLite)**](trailbaseio-trailbase.md) | A single-file Firebase-style backend on SQLite and axum whose own benchmarks insert records 11x faster than PocketBase and 40x faster than Supabase. | D | 🟡 Holds up in part |
| [**BonsaiDb (Rust document database on the Nebari storage engine)**](khonsulabs-bonsaidb.md) | A Rust-native document database whose 2022 benchmark showing it ahead of PostgreSQL was retracted by its author after finding its writes were never fsynced. | C | ❌ Doesn't hold up |
