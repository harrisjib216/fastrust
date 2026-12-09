# st-clickhouse (native-protocol ClickHouse client in Rust, with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Redis, Cassandra and message-queue clients](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3 bindings)` · `Apache-2.0` · 🟢 active

> A native-TCP ClickHouse client in Rust that matches clickhouse-cpp and beats the HTTP clients; its big Python win comes from not materializing rows.

| | |
|---|---|
| **Beats** | The official clients: clickhouse-connect (Python, HTTP), clickhouse-rs (Rust, HTTP RowBinary) and clickhouse-cpp -O3 (C++, native TCP) |
| **Claimed result** | Python, 1M rows: 2.391ms (blocks, not materialized) vs clickhouse-connect 61.350ms (columns as Python lists); 100K rows as tuples: 9.485ms vs 10.001ms; connect 0.178ms vs 3.973ms. Rust: UInt64 1M rows 3.183ms vs clickhouse-rs 17.467ms (5.5×); vs clickhouse-cpp 0.95x-1.13x except 1 UInt64 × 1M owned 5.452ms vs 10.071ms (1.85x) |
| **Workload** | numbers(N) queries against a local ClickHouse server: SELECT 1, counts, GROUP BY, 100K-1M UInt64 rows, 50-column reads, small inserts |
| **Metric** | minimum latency over ~15-30 runs |
| **Toolchain** | Rust stable, --release / benchmark profile; clickhouse-cpp built -O3; ClickHouse server 26.4 (re-measured on 26.7) |
| **Last commit** | 2026-09-02 |
| **Platforms** | Rust crate; CPython wheels incl. free-threaded 3.14t |
| **Install** | pip install st-clickhouse-py |
| **Links** | [repository](https://github.com/stellarrion/st-clickhouse-lib) · [documentation](https://pypi.org/project/st-clickhouse-py/) · [benchmark](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/st-clickhouse-py/bench/python_bench.py) |

## Verdict

The largest Python gap (1M rows: 2.391ms vs 61.350ms sync, 173.246ms async) compares st-clickhouse's query_blocks, which the harness only counts with row_count(), against clickhouse-connect's result_columns, which builds a million Python ints; clickhouse-connect's NumPy/Arrow paths were not measured. Where both build Python tuples (100K rows) the gap is 9.485ms vs 10.001ms sync. Against the C++ native client the README itself shows parity within ~5% on most rows; the 1.85x row is owned materialization of one UInt64 column. The 4.3-5.5x over clickhouse-rs is native TCP vs HTTP RowBinary. No hardware is stated.

**Why tier C:** First-party, with public Rust, C++ and Python harnesses and min-of-15-30-runs methodology, against a local ClickHouse (26.4/26.7); no CPU, OS or toolchain versions.

## Use it when

- You want columnar or block results from ClickHouse in Python without going through HTTP
- You need a native-protocol Rust client with pooling, failover and TLS

## Skip it when

- You materialize rows as Python tuples or dicts: it is about 5% faster than clickhouse-connect there
- You already use clickhouse-connect's query_np/query_arrow (not benchmarked)

## How it is fast

Native protocol over TCP with zero-copy column slices into the decompression buffer, bulk slice copies for plain columns, and block/column output shapes that avoid per-row Python objects.

## What it costs

- Native TCP port (9000/9440) instead of HTTP; fewer deployment proxies understand it

## Problems with the evidence

- The 1M-row Python comparison counts blocks on one side and builds Python lists on the other
- No hardware or OS stated; local server only

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> | 1M rows (blocks/columns) | **2.391ms** | 61.350ms | **2.141ms** | 173.246ms |
>
> — [github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a1…](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/README.md)

> | 100K rows (tuples) | **9.485ms** | 10.001ms | **7.085ms** | 10.058ms |
>
> — [github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a1…](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/README.md)

> | Connect | **0.178ms** | 3.973ms | **0.276ms** | 4.748ms |
>
> — [github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a1…](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/README.md)

> lambda: count_block_rows(client.query_blocks("SELECT number FROM numbers(1000000)")),
>
> — [github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a1…](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/st-clickhouse-py/bench/python_bench.py)

> lambda: client.query("SELECT number FROM numbers(1000000)").result_columns,
>
> — [github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a1…](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/st-clickhouse-py/bench/python_bench.py)

> | UInt64 1M rows | **3.183ms** | 17.467ms | **5.5×** |
>
> — [github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a1…](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/README.md)

> | 1 UInt64 × 1M rows (owned) | 5.452ms | 10.071ms | **1.85x** |
>
> — [github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a1…](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/README.md)

> | JSON materialization (1K) | 0.551ms | 0.526ms | 0.95x |
>
> — [github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a1…](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/README.md)

> | `GROUP BY` 1K groups | 2.664ms | 3.011ms | **1.13x** |
>
> — [github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a1…](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/README.md)

> Most other rows are network/server-bound and within ~5% of C++.
>
> — [github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a1…](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/README.md)

> Latencies are the minimum of ~15–30 runs —
>
> — [github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a1…](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/README.md)

> these numbers were measured on ClickHouse **26.4**.
>
> — [github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a1…](https://github.com/stellarrion/st-clickhouse-lib/blob/32953526d8f32e51f03a179fbb3826465390750e/README.md)

</details>
