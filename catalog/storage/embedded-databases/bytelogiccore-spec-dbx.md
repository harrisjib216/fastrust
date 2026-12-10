# DBX (dbx-core embedded HTAP database)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> A beta Rust HTAP embedded database whose "faster than SQLite" claims come from an unfair SQLite harness and are contradicted by the repository's own performance tracker.

| | |
|---|---|
| **Beats** | SQLite through rusqlite 0.32 (bundled), in memory; sled 0.34 and redb 2.1 also in the table |
| **Claimed result** | Benchmark page: INSERT 25.21ms vs SQLite 29.4ms ("18% faster", elsewhere "14% faster"); GET 2.84ms vs 33.8ms ("13x", elsewhere "11x faster"); SCAN 51µs vs 340µs. README: "1.16x faster than SQLite (25ms vs 29ms)". PERF_TRACKER (2026-04-02): dbx_insert ~260.60 ms vs rusqlite_insert ~47.03 ms; dbx_scan_count 51 µs vs rusqlite_scan_count 5.66 µs, so rusqlite about 5.5x faster on inserts and 9x on the count (derived from page data) |
| **Workload** | 10,000 keys like key_00000001 with ~20-byte values, in-memory DBX and in-memory SQLite (a BLOB PRIMARY KEY table), Criterion means: insert all rows into a fresh database, get every key, and scan the table. sled and redb run on disk in a temp directory. |
| **Metric** | time (Criterion mean) |
| **Hardware** | Windows 11 Pro x64 PC with 16 GB RAM; CPU model not stated |
| **OS** | Microsoft Windows 11 Pro (Build 26200) |
| **Toolchain** | rustc 1.92.0, release profile, Criterion 0.5 |
| **Measured** | 2026-04-03 |
| **Last commit** | 2026-04-13 |
| **Platforms** | Rust library; the repository also carries C#, Python and other language bindings |
| **Install** | cargo add dbx-core |
| **Links** | [repository](https://github.com/bytelogiccore-spec/DBX) · [documentation](https://docs.rs/dbx-core) · [benchmark](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/docs/english/benchmarks.md) |

## Verdict

The README's "1.16x faster than SQLite" insert and the benchmark page's 11-13x GET win come from a harness that runs SQLite with one autocommit statement per insert and re-parses the SQL text with query_row on every lookup, although the page says SQLite used a single transaction; the repository's own PERF_TRACKER, dated a day earlier, has rusqlite inserting 10K rows in about 47 ms against DBX's 260.6 ms and counting in 5.66 µs against 51 µs.

**Why tier C:** First-party Criterion suite in the repository with rustc 1.92.0 stated, but the hardware is only "Windows 11, x64, 16 GB", the methodology text does not match the code, and the page's own percentages contradict each other.

## Use it when

- You specifically want an experimental Arrow/Parquet-tiered store with a SQL layer and are prepared to benchmark it yourself

## Skip it when

- You are choosing it for speed over SQLite: with a transaction and prepared statements SQLite was faster in the project's own tracker
- You need a stable on-disk format or API; the project is a 0.2 beta

## How it is fast

Writes land in an in-memory BTreeMap delta tier and are later moved to Arrow-columnar caches and Parquet files; reads and scans in the benchmark hit that in-memory tier through a "fast path" that skips SQL planning. The SQLite arm, by contrast, pays SQL parsing on every call because the harness uses conn.execute and query_row with SQL strings instead of cached prepared statements.

## What it costs

- Five storage tiers and optional GPU and grid features add complexity a simple key-value or SQL workload does not need
- Beta-quality: the official benchmark file is marked do-not-modify rather than corrected

## Problems with the evidence

- The page says the SQLite arm used unchecked_transaction() and PRAGMA synchronous = OFF; the "official" benchmark code opens an in-memory connection and runs each INSERT as its own autocommit statement
- The SQLite GET arm calls query_row with the SQL text each iteration, so most of its 33.8 ms is statement preparation, not the lookup
- DBX and SQLite run in memory while sled and redb write to disk in a temp directory
- The same page gives 18% and 14% for the insert win and 13x and 11x for the GET win; the README says 1.16x
- PERF_TRACKER.md, dated a day before the benchmark page, shows rusqlite well ahead on 10K inserts and on a count
- No CPU model is given

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> - **Memory INSERT**: **1.16x faster** than SQLite (25ms vs 29ms) ✅
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/README.md)

> | **SCAN (Count)** | **51µs** 🥇 | 340µs | 4.64ms | 2.08ms | **#1** | | **INSERT** | **25.21ms** 🥇 | 29.4ms | 56.6ms | 54.05ms | **#1** | | **GET** | **2.84ms** 🥇 | 33.8ms | 5.88ms | 2.96ms | **#1** |
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/docs/english/benchmarks.md)

> **vs SQLite**: - INSERT: **18% faster** - GET: **1,217% faster (13x)**
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/docs/english/benchmarks.md)

> - ✅ 14% faster than SQLite
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/docs/english/benchmarks.md)

> - ✅ **11x faster than SQLite**
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/docs/english/benchmarks.md)

> - SQLite: `unchecked_transaction()` → `execute()` × N → `commit()`
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/docs/english/benchmarks.md)

> | **Operating System** | Microsoft Windows 11 Pro (Build 26200) | | **System Type** | x64-based PC |
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/docs/english/benchmarks.md)

> | **Rust Compiler** | rustc 1.92.0 (ded5c06cf 2025-12-08) |
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/docs/english/benchmarks.md)

> let conn = Connection::open_in_memory().unwrap();             conn.execute("CREATE TABLE bench (key BLOB PRIMARY KEY, value BLOB)", [])                 .unwrap();             for (key, value) in &data {                 conn.execute(                     "INSERT INTO bench (key, value) VALUES (?1, ?2)",
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/core/dbx-benchmarks/benches/official_db_comparison.rs)

> .query_row("SELECT value FROM bench WHERE key = ?1", [key], |row| {
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/core/dbx-benchmarks/benches/official_db_comparison.rs)

> | **DBX** | `phase7_write_10k/dbx_insert` | ~260.60 ms | Individual per-row insert across 10K rows (via WOS). | | **Rusqlite** | `phase7_write_10k/rusqlite_insert` | ~47.03 ms | Single transaction batched `.execute()` via Prepared Statement |
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/PERF_TRACKER.md)

> | **DBX** | `phase7_scan_aggregate_10k/dbx_scan_count` | 51 µs | Local Fast-Path Optimized | | **Rusqlite** | `phase7_scan_aggregate_10k/rusqlite_scan_count`| 5.66 µs | Internal SQLite B-Tree count (`SELECT count(*)`) batched |
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/PERF_TRACKER.md)

> **Date:** 2026-04-02
>
> — [github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a2…](https://github.com/bytelogiccore-spec/DBX/blob/6f0fd3f9225ea48f85aba9d0f5a288d29fbeb5a5/PERF_TRACKER.md)

</details>
