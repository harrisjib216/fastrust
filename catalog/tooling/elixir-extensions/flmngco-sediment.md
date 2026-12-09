# sediment (Elixir driver for the Turso engine, against exqlite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Elixir/Erlang packages (Rustler NIFs)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (turso_core through a Rustler NIF) with an Elixir API` · `MIT` · 🟢 active

> Elixir driver for the Rust Turso engine: faster Ecto-path queries and 2.2x concurrent MVCC writes vs exqlite, but slower per-statement inserts.

| | |
|---|---|
| **Beats** | exqlite 0.41 (the SQLite C NIF used by ecto_sqlite3), WAL mode, synchronous = NORMAL |
| **Claimed result** | Per operation after the 2026-09-30 write-path work, exqlite vs sediment WAL (us): pool insert 39 vs 25, pool point select 45 vs 18, raw autocommit insert 11 vs 16, insert inside a transaction 3.5 vs 5.2. Benchee on 2026-09-29: 4 concurrent writers 2,968 vs 6,674 tx/s (MVCC); 1000-insert transaction 73.6 vs 28.4 per second |
| **Workload** | bench/run.exs and ab.exs: inserts, point selects, scans and concurrent writers on a 10,000-row users table, sediment in WAL and MVCC journal modes against exqlite |
| **Metric** | microseconds per operation; operations and transactions per second |
| **Hardware** | Shared 8-core Linux VM (load average 13-17) |
| **OS** | Linux |
| **Toolchain** | exqlite 0.41; sediment on turso_core 0.8.1; MIX_ENV=prod |
| **Measured** | 2026-09-30 |
| **Last commit** | 2026-10-26 |
| **Platforms** | Elixir/OTP with precompiled NIFs |
| **Install** | {:sediment, "~> 0.2.0-beta"} in mix.exs |
| **Links** | [repository](https://github.com/flmngco/sediment) · [documentation](https://hex.pm/packages/sediment) · [benchmark](https://github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f74155d/bench/RESULTS.md) |

## Verdict

Mixed, as the project reports: through a DBConnection pool (the Ecto path) sediment's single-row insert took 25 us against exqlite's 39 and a point select 18 us against 45, and with MVCC four concurrent writers committed 6,674 tx/s against 2,968. But per-statement writes are slower: raw autocommit inserts 16 us vs 11, inserts inside a transaction 5.2 us vs 3.5, and a 1000-insert transaction ran 28.4 per second against 73.6.

**Why tier C:** First-party; scripts are in the repository and versions are given, but runs were on a shared 8-core VM under heavy unrelated load, with no CPU model.

## Use it when

- Ecto apps doing many small queries through a pool
- Several concurrent writers that can use MVCC

## Skip it when

- Bulk inserts inside transactions, where exqlite was 1.5-2.6x faster
- You need SQLite's full feature set and maturity (the README lists gaps)

## How it is fast

One native call per statement through DBConnection, cached prepared statements, and Turso's MVCC mode with BEGIN CONCURRENT so writers do not serialize on SQLite's single lock.

## What it costs

- Beta, built on a young engine

## Problems with the evidence

- Noisy shared VM; absolute numbers unreliable
- Benchee table predates the write-path work; the before/after table is per-operation medians

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> `run.exs` runs the same operations on exqlite 0.41 (SQLite, WAL) and on sediment (turso_core 0.8.1) in WAL and in MVCC journal mode, all with `synchronous = NORMAL`, on a 10,000-row `users` table:
>
> — [github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f…](https://github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f74155d/bench/RESULTS.md)

> | Pool: insert one row (`query/3`) | 39 | 111 -> **25** | 101 -> **30** |
>
> — [github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f…](https://github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f74155d/bench/RESULTS.md)

> | Pool: point select (`query/3`) | 45 | 71 -> **18** | 73 -> **25** |
>
> — [github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f…](https://github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f74155d/bench/RESULTS.md)

> | Raw: autocommit insert (`bind` + `step`) | 11 | 17 -> 16 | 17 -> 13 |
>
> — [github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f…](https://github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f74155d/bench/RESULTS.md)

> | Raw: insert inside a transaction | 3.5 | 6.6 -> 5.2 | 9.3 -> 9-12 (noise) |
>
> — [github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f…](https://github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f74155d/bench/RESULTS.md)

> Measured on 2026-09-29 on a shared 8-core Linux VM under heavy unrelated load (load average 13-17), so absolute numbers are noisy; the ratios are more telling.
>
> — [github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f…](https://github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f74155d/bench/RESULTS.md)

> | Transaction of 1000 inserts | 73.6 /s | 28.4 /s | 17.0 /s |
>
> — [github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f…](https://github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f74155d/bench/RESULTS.md)

> | 4 concurrent writers, 1000 transactions | 2,968 tx/s | 3,179 tx/s | **6,674 tx/s** |
>
> — [github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f…](https://github.com/flmngco/sediment/blob/4acb2b21180b52a5c953c1493199805e1f74155d/bench/RESULTS.md)

</details>
