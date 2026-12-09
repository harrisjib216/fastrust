# Database servers and SQL caches

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** PostgreSQL or MySQL, scaled up or with read replicas.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**ParticleDB (database for AI agents, pdb_segment columnar tables)**](particledb-ai.md) | Closed-source relational, key-value and vector database for AI agents; on ClickBench its columnar tables beat DuckDB 2.4x hot and match ClickHouse on big machines. | B | ✅ Holds up |
| [**pgrust (PostgreSQL rewritten in Rust, with the Gravity engine and pgrcolumnar)**](malisper-pgrust.md) | PostgreSQL rewritten in Rust with a JIT-compiled vectorized engine and columnar tables; on ClickBench it beats ClickHouse 2.2x hot and 6.5x cold on a c6a.4xlarge. | B | ✅ Holds up |
| [**ScramDB (PostgreSQL-compatible HTAP database)**](scramdb-com.md) | Closed-source, PostgreSQL-compatible HTAP database; on ClickBench it is 390x faster than stock PostgreSQL and ahead of distributed rivals, but level with DuckDB. | B | ✅ Holds up |
| [**Readyset (SQL query cache for Postgres and MySQL)**](readysettech-readyset.md) | Rust caching proxy for Postgres and MySQL that keeps query results fresh from replication; 2x Postgres on all-hit key lookups, 6x-26x on heavy GitLab queries. | C | 🟡 Holds up in part |
| [**SurrealDB (multi-model database server)**](surrealdb-surrealdb.md) | Multi-model database in Rust; on its own crud-bench it writes single records 1.6x-2.1x faster than PostgreSQL 18 but reads and scans 1.6x-2.3x slower. | C | 🟡 Holds up in part |
