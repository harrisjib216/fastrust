# XQDB (kdb+/q IPC client with a Rust core, for Python and Node.js; xqdb on PyPI, @xbbg/xqdb on npm)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core with Python (PyArrow, Polars, pandas backends) and Node.js bindings` · `BSD-3-Clause` · 🟢 active

> A Rust-core kdb+/q client that reads 100,000-row tables about 11-49x faster than node-q and jkdb in Node and 1.5-2.9x faster than kola in Python, with scalar round trips level.

| | |
|---|---|
| **Beats** | Existing q IPC clients: node-q 2.7.0 and jkdb 1.4.0 for Node.js; qconnect 0.1.6 (pandas) and kola 2.5.1 (Polars) for Python |
| **Claimed result** | README, Node 26.3.0 (XQDB vs jkdb 1.4.0 vs node-q 2.7.0): read trade 14.2 ms vs 158.6 ms (11.2x) vs 163.3 ms (11.5x); read wide 54.2 vs 2645.4 (48.8x) vs 2694.5 (49.7x); send trade 18.8 vs 42.0 (2.2x); send depth 19.4 vs 48.8 (2.5x); scalar round trip 0.313 vs 0.306 ms. CPython 3.12.13 (XQDB pyarrow vs kola 2.5.1 vs qconnect 0.1.6): read trade 8.6 vs 14.9 (1.7x) vs 89.4 (10.4x); read wide 29.6 vs 86.9 (2.9x) vs 178.0 (6.0x); read depth 10.0 vs 15.0 (1.5x) vs 9549.0 (957x); send wide 52.3 vs 63.0 (1.2x) vs 139.2 (2.7x). |
| **Workload** | Read and send 100,000-row q tables (trade: 14 columns; wide: 64 columns; depth: two nested 5-float list columns) and a scalar round trip against one KDB-X 5.0 server, 50 measured rounds with subject order reshuffled each round. |
| **Metric** | median duration per operation, ms |
| **Toolchain** | Node 26.3.0; CPython 3.12.13; KDB-X 5.0 server |
| **Measured** | 2026 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Python and Node.js |
| **Install** | pip install xqdb; npm install @xbbg/xqdb |
| **Links** | [repository](https://github.com/xbbg-org/xqdb) · [documentation](https://xbbg.org/xqdb/) · [benchmark](https://github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327aa92/README.md) |

## Verdict

Against a fixed KDB-X 5.0 fixture with 100,000-row tables, XQDB was the fastest client on every table read and send: in Node.js about 11x faster than node-q and jkdb reading 14- and nested-column tables and about 49x on a 64-column table, and 1.8x-2.5x faster than jkdb sending; in Python 1.2x-2.9x faster than kola and 2.7x-957x faster than qconnect. Correctness is checked by round-tripping each decoded value to q before timing. Single scalar round trips are level (within 7-8 µs, latency floor).

**Why tier C:** First-party, with a public harness, 50 shuffled rounds per operation, versions of every client and interpreter, and an equality check before timing; the reports deliberately omit CPU and OS.

## Use it when

- You move large q tables into Python dataframes or Node.js
- You need lossless int64 and nanosecond timestamp round trips (node-q and kola truncate)

## Skip it when

- Your traffic is small scalar queries: all clients sit at the same latency floor

## How it is fast

Decodes q IPC frames in Rust directly into columnar Arrow/Polars/pandas or JavaScript arrays instead of building per-row JavaScript or Python objects, and encodes sends the same way.

## What it costs

- Native extension per platform; young project (0.1.x)

## Problems with the evidence

- First-party; reports intentionally omit hardware and OS
- Client-side measurements against one fixed server, loopback

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | `read trade`      | ★ **14.2 ms** 741 MiB/s | 158.6 ms (11.2x)  | 163.3 ms (11.5x)  | | `read wide`       | ★ **54.2 ms** 897 MiB/s | 2645.4 ms (48.8x) | 2694.5 ms (49.7x) |
>
> — [github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327a…](https://github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327aa92/README.md)

> | `send trade`      | ★ **18.8 ms** 558 MiB/s | 42.0 ms (2.2x)    | not comparable    |
>
> — [github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327a…](https://github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327aa92/README.md)

> | `send depth`      | ★ **19.4 ms** 556 MiB/s | 48.8 ms (2.5x)    | not comparable    | | scalar round trip | 0.313 ms                | ★ 0.306 ms        | 0.319 ms          |
>
> — [github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327a…](https://github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327aa92/README.md)

> | `read trade`      | ★ **8.6 ms** 1217 MiB/s  | 9.4 ms      | 11.1 ms     | 14.9 ms (1.7x)    | 89.4 ms (10.4x)  | | `read wide`       | ★ **29.6 ms** 1641 MiB/s | 30.4 ms     | 34.1 ms     | 86.9 ms (2.9x)    | 178.0 ms (6.0x)  | | `read depth`      | ★ **10.0 ms** 1080 MiB/s | 10.8 ms     | 26.5 ms     | 15.0 ms (1.5x)    | 9549.0 ms (957x) |
>
> — [github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327a…](https://github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327aa92/README.md)

> | `send wide`       | ★ **52.3 ms** 929 MiB/s  | 52.9 ms     | 59.2 ms     | 63.0 ms (1.2x)    | 139.2 ms (2.7x)  |
>
> — [github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327a…](https://github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327aa92/README.md)

> against one fixed KDB-X 5.0 fixture: 100,000 rows, seed 42, 50 measured rounds per subject per operation, subject order reshuffled every round.
>
> — [github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327a…](https://github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327aa92/README.md)

> | Operation         | XQDB                    | jkdb 1.4.0        | node-q 2.7.0      |
>
> — [github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327a…](https://github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327aa92/README.md)

> ### Node.js — Node 26.3.0
>
> — [github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327a…](https://github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327aa92/README.md)

> ### Python — CPython 3.12.13
>
> — [github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327a…](https://github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327aa92/README.md)

> | Operation         | XQDB pyarrow             | XQDB polars | XQDB pandas | kola 2.5.1        | qconnect 0.1.6   |
>
> — [github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327a…](https://github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327aa92/README.md)

> A report never contains the CPU model, operating-system name or build, machine architecture
>
> — [github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327a…](https://github.com/xbbg-org/xqdb/blob/c72e0b02f7415039bdda312944ffed436327aa92/benchmarks/README.md)

</details>
