# Database load and stress testing

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** The database's own stress tool (cassandra-stress, pgbench) or YCSB / NoSQLBench.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Latte (CQL load generator for Apache Cassandra)**](pkolaczk-latte.md) | Cassandra/ScyllaDB load generator in Rust; on the author's 10M-row insert it used about 12x less CPU and 71x less memory than NoSQLBench. | A | ✅ Holds up |
