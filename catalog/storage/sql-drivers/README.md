# SQL drivers and ORMs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** sqlx and Diesel.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Clorinde (SQL-first code generator for tokio-postgres)**](halcyonnouveau-clorinde.md) | Generates typed Rust from SQL files on top of tokio-postgres; matches hand-written tokio-postgres and loads rows 2x to 2.7x faster than sqlx. | A | ✅ Holds up |
| [**mysql (synchronous MySQL driver)**](blackbeam-rust-mysql-simple.md) | Blocking MySQL driver; 1.6x faster than sqlx on 10,000-row selects and 1.3x on one-row selects in Diesel's suite, level on inserts. | A | ✅ Holds up |
| [**rusqlite (synchronous SQLite driver)**](rusqlite-rusqlite.md) | Synchronous SQLite bindings; queries ran 11x to 49x faster than sqlx's async SQLite driver in Diesel's nightly suite. | A | ✅ Holds up |
| [**zero-postgres (sync and async PostgreSQL client)**](elbaro-zero-postgres.md) | New PostgreSQL client that tops Diesel's select benchmarks: 1.3x faster than tokio-postgres, about 2x sqlx on 10,000 rows. | A | ✅ Holds up |
| [**pgpq (Arrow/Parquet to Postgres binary COPY encoder)**](adriangb-pgpq.md) | Rust encoder that streams Arrow/Parquet data into Postgres's binary COPY format, loading 2.46M taxi rows in 2.47-3.39 s against 6.10 s for psql's CSV COPY. | C | ✅ Holds up |
| [**rustmy (Rust MySQL/MariaDB driver for Python, DB-API 2.0 and asyncio)**](m4rc0sx-rustmy.md) | A Rust-core MySQL/MariaDB driver for Python that reads and bulk-inserts about 3x faster than mysqlclient and 8x faster than PyMySQL, with smaller gains through ORMs. | C | ✅ Holds up |
| [**turbosqlite (SQLite for Python with a Rust core, sync and asyncio APIs)**](4thel00z-turbosqlite.md) | A Rust-core SQLite binding for Python, about 3-4x faster than the sqlite3 module per row and far faster than aiosqlite, with an optional RAM-first commit mode. | C | ✅ Holds up |
| [**Diesel (sync ORM and query builder)**](diesel-rs-diesel.md) | Rust ORM with compile-time checked queries; loads 10,000-row results 1.2x to 1.4x faster than sqlx, ties it on single rows. | A | 🟡 Holds up in part |
| [**tokio-postgres (async PostgreSQL driver)**](rust-postgres-rust-postgres.md) | Async PostgreSQL driver; 1.5x to 1.9x faster than sqlx on 10,000-row results, slower on one-row queries in the same suite. | A | 🟡 Holds up in part |
| [**zero-mysql (sync and async MySQL client)**](elbaro-zero-mysql.md) | Young MySQL client with sync and async APIs; 1.5x to 1.6x faster than sqlx on 10,000-row selects in Diesel's suite, but level with the mysql crate. | A | 🟡 Holds up in part |
| [**arrowsql (mssql-python with its ODBC/C++ core replaced by Rust)**](bmsuisse-arrowsql.md) | Microsoft's mssql-python API on a pure-Rust TDS client, well ahead of pyodbc on large reads and faster than mssql-python on Arrow, bulk and concurrent workloads, but not uniformly. | C | 🟡 Holds up in part |
| [**Prisma query engine (the native Rust engine behind Prisma Client 2-6)**](prisma-prisma-engines-query-engine.md) | Prisma's native Rust query engine lost to a TypeScript executor with a Wasm-compiled planner: up to 3.4x slower on large results because of cross-language serialization, so Prisma removed it. | C | 🟡 Holds up in part |
