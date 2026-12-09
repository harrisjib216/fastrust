# Database servers and SQL caches

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** PostgreSQL or MySQL, scaled up or with read replicas.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Readyset (SQL query cache for Postgres and MySQL)**](readysettech-readyset.md) | Rust caching proxy for Postgres and MySQL that keeps query results fresh from replication; 2x Postgres on all-hit key lookups, 6x-26x on heavy GitLab queries. | C | 🟡 Holds up in part |
| [**SurrealDB (multi-model database server)**](surrealdb-surrealdb.md) | Multi-model database in Rust; on its own crud-bench it writes single records 1.6x-2.1x faster than PostgreSQL 18 but reads and scans 1.6x-2.3x slower. | C | 🟡 Holds up in part |
