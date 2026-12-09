# MPEdb (multi-process SQLite-compatible database)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust (libsqlite3-compatible C-API shim and PyO3 wheel)` · `LicenseRef-mpedb-1.0` · 🟢 active

> Multi-process, shared-memory SQL database with a sqlite3-compatible C API; 2-3x SQLite's concurrent multi-process writes without fsync, a tie once writes are durable.

| | |
|---|---|
| **Beats** | SQLite 3 (sqlite3 in WAL or rollback-journal mode, through native Rust bindings and CPython's sqlite3) |
| **Claimed result** | Concurrent writes, N forked processes on one file, none-class, median of 3, mpedb vs sqlite3 (WAL, 60 s busy_timeout): 1 writer 302,284/s vs 89,702/s (3.4×); 2 writers 186,479/s vs 88,551/s (2.1×); 4 writers 250,992/s vs 83,300/s (3.0×); 8 writers 270,822/s vs 78,877/s (3.4×). Single-client none-class point ops on a 2-core AMD EPYC-Milan: point-select 485,215 vs 80,467 ops/s; point-insert 173,054 vs 42,170; point-update 212,492 vs 46,954. SQLite with WAL reads faster single-process (641k vs 561k); durable concurrent writing is a tie with sqlite3. |
| **Workload** | Embedded point selects, inserts and updates from one client, and N forked writer processes inserting into one database file; durable (commit/WAL) classes measured separately. |
| **Metric** | operations per second |
| **Hardware** | AMD EPYC-Milan VM with 2 cores for the point-op table; machine for the multi-process table not stated |
| **OS** | Linux |
| **Measured** | 2026-07-16 |
| **Last commit** | 2026-11-22 |
| **Platforms** | Linux x86-64, macOS arm64 and Windows x86-64 binaries |
| **Install** | cargo install --git https://github.com/punnerud/mpedb mpedb-cli (or brew install punnerud/mpedb/mpedb) |
| **Links** | [repository](https://github.com/punnerud/mpedb) · [benchmark](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md) |

## Verdict

The large wins are in the 'none' durability class, without fsync: concurrent multi-process writes at 2.1-3.4x SQLite in WAL mode and single-client point operations at 4-6x on a 2-core EPYC VM. With durability on, contended writing is a tie with SQLite, single-process SQLite in WAL mode reads faster (641k vs 561k), and the author recommends keeping sqlite3 as the default and running mpedb as a second opinion.

**Why tier C:** First-party with detailed methodology and public harnesses; the point-op machine is named, but the multi-process table doesn't name its machine and no rustc version is given with the timings.

## Use it when

- Several local processes must write one database file without busy-retry loops
- Running a Django or SQLAlchemy test suite against a stricter, differential-tested engine as a second opinion

## Skip it when

- Durable writes are the bottleneck: with fsync on, contended writing tied SQLite
- Single-process, read-heavy work, where SQLite in WAL mode was faster
- Your organisation exceeds the licence's USD 5 billion threshold and would owe per-device fees

## How it is fast

Processes share one memory-mapped copy-on-write B+tree with MVCC snapshots; writers append to an intent ring and a leader commits them as a group, so nobody waits on SQLITE_BUSY, and statements execute from pre-planned, hash-addressed plans without re-parsing SQL.

## What it costs

- Source-available licence, not open source: free except a per-device fee for very large organisations
- Rigid schema: some SQL that SQLite accepts is refused with a named error

## Problems with the evidence

- The headline multi-process and point-op wins are in the none durability class, which has no fsync guarantee
- SQLite needed a 60-second busy_timeout to complete the contended-write cell
- The author's own advice is not to switch, but to keep sqlite3 as the default

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> N processes `fork`ed   onto one file, both engines native Rust, none-class, median of 3:
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> | writer processes | mpedb | sqlite3 (WAL, 60 s busy_timeout) | |
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> | 1 | 302,284/s | 89,702/s | 3.4× |
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> | 2 | 186,479/s | 88,551/s | 2.1× |
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> | 4 | 250,992/s | 83,300/s | 3.0× |
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> | 8 | 270,822/s | 78,877/s | 3.4× |
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> a tie with sqlite3 and **8× behind PostgreSQL**
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> ### Linux — AMD EPYC-Milan, 2 cores (re-run 2026-07-16)
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> | point-select (PK), ops/s | **485,215** | 80,467 | 22,329 |
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> | point-insert, ops/s | **173,054** | 42,170 | 14,739 |
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> | point-update (PK), ops/s | **212,492** | 46,954 | 10,942 |
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> edges mpedb instead (641k vs 561k)
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> 1. **Keep sqlite3 as your default; run the test suite against mpedb too.**
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/README.md)

> exceeds USD 5,000,000,000
>
> — [github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e824508456…](https://github.com/punnerud/mpedb/blob/70543d176049505cae5c3daac6e8245084568cff/LICENSE)

</details>
