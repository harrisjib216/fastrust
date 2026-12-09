# Kronicler (Python function-timing capture with a Rust columnar store, against SQLite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust (PyO3 extension for Python)` · `MIT` · 🟢 active

> Python decorator that logs call timings to a Rust columnar file; its 7.71x and 837x wins are over SQLite opened and committed once per call, and a full AVG() scan.

| | |
|---|---|
| **Beats** | Python's sqlite3 module, used by the project's own test harness to log each call and compute AVG(delta) |
| **Claimed result** | Insert 7.71x faster than SQLite; mean calculation 837.24x faster than SQLite's AVG(). Committed sync_insert_data.json, 1,000 captures per run over 50 runs: SQLite mean 5,212 ms (median 2,500 ms), Kronicler mean 676 ms (median 271 ms), no logging 0.47 ms (derived from page data) |
| **Workload** | A decorated Python function called 1,000 times per run, 50 runs, each call's start/end time logged; then the mean duration for that function queried |
| **Metric** | wall time per 1,000 captures and per mean query (time.time_ns) |
| **Last commit** | 2026-01-13 |
| **Platforms** | CPython via PyPI wheels |
| **Install** | pip install kronicler |
| **Links** | [repository](https://github.com/JakeRoggenbuck/kronicler) · [benchmark](https://github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df7a0382fe01bbca/README.md) |

## Verdict

The SQLite stand-in opens a new connection and commits a transaction for every captured call, which is the slowest way to use SQLite; batching inserts or reusing one connection is the normal practice and was not measured. The 837.24x 'mean' figure compares reading a running mean Kronicler updates on every insert with a full SELECT AVG() scan, which the README itself says SQLite could match with a summary table. Kronicler's own capture cost in the committed data is still about 0.27-0.68 ms per call (derived from page data), versus 0.0005 ms with no logging.

**Why tier C:** First-party; the harness, the SQLite stand-in and the raw timings are in the repository, but no hardware, OS or Python version is given and each figure is 50 repetitions of one tiny decorated function.

## Skip it when

- You need per-call overhead in microseconds: the committed data show roughly a third to two thirds of a millisecond per captured call
- You already use SQLite, OpenTelemetry or a profiler: batch the inserts or keep a summary table instead

## How it is fast

Captures are appended to Kronicler's own column files without SQL parsing or a per-call transaction, and the per-function mean is kept up to date on insert, so reading it is a lookup rather than a scan.

## What it costs

- A custom on-disk format instead of a queryable SQL database

## Problems with the evidence

- Baseline reconnects and commits on every insert
- The mean comparison is a cached value against a full aggregate query
- README says concurrent capture is not implemented as of 0.1.3
- No hardware or Python version; one toy function

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Inserting is **7.71x** faster than SQLite.
>
> — [github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df…](https://github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df7a0382fe01bbca/README.md)

> This causes the mean calculation to be **837.24x** faster than the average function in SQLite.
>
> — [github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df…](https://github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df7a0382fe01bbca/README.md)

> SELECT AVG(delta) FROM function_calls WHERE function_name = ?
>
> — [github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df…](https://github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df7a0382fe01bbca/README.md)

> Kronicler keeps an updated mean on insert. This same approach can be done with SQLite by having your own index on function names and a table to keep track of the mean function time the same way Kronicler does it, however that's not the default
>
> — [github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df…](https://github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df7a0382fe01bbca/README.md)

> concurrency is in development but not fully implemented as of version 0.1.3
>
> — [github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df…](https://github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df7a0382fe01bbca/README.md)

> def capture(self, func_name: str, args: tuple, start_ns: int, end_ns: int):         delta = end_ns - start_ns          with sqlite3.connect(self.db_path) as conn:
>
> — [github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df…](https://github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df7a0382fe01bbca/tests/kronicler-sqlite-comparison/kronicler_sqlite/__init__.py)

> CAPTURE_COUNT = 1000
>
> — [github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df…](https://github.com/JakeRoggenbuck/kronicler/blob/d14fbbd575e96a6b056a71f1df7a0382fe01bbca/tests/kronicler-sqlite-comparison/tests/simple_sync.py)

</details>
