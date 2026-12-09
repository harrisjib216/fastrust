# turbosqlite (SQLite for Python with a Rust core, sync and asyncio APIs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [SQL drivers and ORMs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3), bundled SQLite` · `MIT OR Apache-2.0` · 🟢 active

> A Rust-core SQLite binding for Python, about 3-4x faster than the sqlite3 module per row and far faster than aiosqlite, with an optional RAM-first commit mode.

| | |
|---|---|
| **Beats** | The standard library's sqlite3 module (also apsw and aiosqlite) |
| **Claimed result** | µs per operation, WAL file database: point read 0.59 vs sqlite3 1.98 (apsw 1.06); scan 1000 rows 84.8 vs 381.7; insert per row 0.163 vs 0.661. asyncio point read 0.94 vs aiosqlite 83.04. Commit with each one synced to disk: 2807 vs sqlite3 2168; ram=True with 10,000 commits then one durable(): 2.06 |
| **Workload** | Point reads, 1,000-row scans and inserts on a file database in WAL mode with matched pragmas; asyncio reads and inserts; commit latency in memory and with F_FULLFSYNC to disk |
| **Metric** | µs per operation, best of several runs |
| **Hardware** | Apple M3 Pro |
| **OS** | macOS 27.2 |
| **Toolchain** | CPython 3.12 |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython wheels |
| **Install** | pip install turbosqlite |
| **Links** | [repository](https://github.com/4thel00z/turbosqlite) · [documentation](https://pypi.org/project/turbosqlite/) · [benchmark](https://github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9ae015889b6/docs/benchmarks.md) |

## Verdict

With the same pragmas on both sides, a point read takes 0.59 µs against 1.98 µs for sqlite3, a 1,000-row scan 84.8 against 381.7 µs and an insert 0.163 against 0.661 µs per row, and under asyncio it is 0.94 against 83.04 µs per read for aiosqlite. The page states the limit itself: when every commit must reach disk it is no faster (2807 vs 2168 µs), the RAM-first gain coming from many commits sharing one sync.

**Why tier C:** First-party; machine, OS, CPython and a make target are stated, but not the SQLite versions or compile options on each side, the number of runs ('best of several') or a date.

## Use it when

- Read-heavy or insert-heavy SQLite workloads from Python, especially from asyncio code using aiosqlite
- Many small commits that can share one durable sync (ram=True)

## Skip it when

- Every commit must be durable before the next starts; the page shows no gain there
- You need the exact sqlite3 DB-API module behaviour

## How it is fast

Statements are cached and rows converted to Python objects in Rust against a bundled, specially compiled SQLite, and the asyncio API runs short queries inline instead of hopping to a worker thread per call as aiosqlite does.

## What it costs

- A different API from sqlite3, not a drop-in DB-API module
- Bundles its own SQLite rather than using the system one

## Problems with the evidence

- SQLite versions and compile options differ between the bundled build and CPython's sqlite3, and the page does not list them
- No date or run count
- ram=True trades durability for speed until durable() is awaited

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Apple M3 Pro, macOS 27.2, CPython 3.12. Each number is the best of several runs, in µs per operation; lower is better. Every comparison uses the same pragmas on both sides unless a row says otherwise.
>
> — [github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9…](https://github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9ae015889b6/docs/benchmarks.md)

> | library | point read | scan 1000 rows | insert, per row |
>
> — [github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9…](https://github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9ae015889b6/docs/benchmarks.md)

> | sqlite3, matched | 1.98 | 381.7 | 0.661 | | apsw, matched | 1.06 | 185.1 | 0.341 | | **turbosqlite** | **0.59** | **84.8** | **0.163** |
>
> — [github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9…](https://github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9ae015889b6/docs/benchmarks.md)

> | aiosqlite | 83.04 | 49.00 | 437.2 | 63.95 | | **turbosqlite** | **0.94** | **1.21** | **117.3** | **27.99** |
>
> — [github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9…](https://github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9ae015889b6/docs/benchmarks.md)

> | sqlite3, `synchronous=full`, each commit synced | 2168 | | turbosqlite `ram=True`, `durable()` after each commit | 2807 | | **turbosqlite `ram=True`, 10,000 commits then one `durable()`** | **2.06** |
>
> — [github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9…](https://github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9ae015889b6/docs/benchmarks.md)

> A commit that must be on disk before the next one starts is bound by the drive's flush, and turbosqlite is no faster there.
>
> — [github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9…](https://github.com/4thel00z/turbosqlite/blob/20789c367f4741362c592899e05ba9ae015889b6/docs/benchmarks.md)

</details>
