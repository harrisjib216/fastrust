# Zippy Data System (ZDS: JSONL document store for ML datasets with a Rust core; Python and Node.js bindings as @zippydata/core)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust core with Python and Node.js bindings` · `MIT` · 🟡 stale

> An append-only JSONL document store whose 20x-faster-than-SQLite write headline shrinks to 2-3x at the Rust core, where SQLite scans 5-10x faster.

| | |
|---|---|
| **Beats** | SQLite in WAL mode (Python sqlite3, better-sqlite3, or rusqlite), plus Sled, LevelDB, Hugging Face Datasets and pandas CSV |
| **Claimed result** | README (Python, 100k records, records/s): ZDS write 4.66M vs SQLite 237k ('20x'), random warm 308k vs 88k ('3.5x'), random cold 7k vs 89k; Node: write 4.26M vs 344k ('12x'), random warm 201k vs 263k. BENCHMARK.md Rust core: write 10,000 records 59 ms vs SQLite (WAL) 163 ms ('2-3x faster'); read-all 100,000 warm 95 ms vs 20 ms ('SQLite is 5-10x faster'); random 1000 lookups 2.0 ms vs 2.2 ms, Sled 0.27 ms. |
| **Workload** | Write, full read and random lookup of JSON documents (1,000-100,000 records) through Python, Node.js and the Rust core. |
| **Metric** | records per second; ms per batch |
| **Hardware** | Apple M3 Max |
| **OS** | macOS |
| **Measured** | 2025 |
| **Last commit** | 2025-12-16 |
| **Platforms** | Python, Node.js, Rust; CLI |
| **Install** | npm install @zippydata/core (or the Python package) |
| **Links** | [repository](https://github.com/zippydata/zippy) · [benchmark](https://github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b87055f/BENCHMARK.md) |

## Verdict

The '20x faster writes than SQLite' headline comes from the Python binding (4.66M vs 237k records/s); the project's own Rust-core comparison shows writes only 2-3x faster than SQLite in WAL mode (59 vs 163 ms for 10,000 records), full scans 5-10x slower than SQLite (95 vs 20 ms warm at 100,000 records), and random lookups level with SQLite (2.0 vs 2.2 ms) and about 7x slower than Sled. Through the bindings, cold random reads are 12x slower than SQLite in Python (7k vs 89k/s) and Node's warm random reads trail SQLite (201k vs 263k/s).

**Why tier C:** First-party; benchmark scripts are in the repository and hardware (Apple M3 Max) is stated, but no toolchain or library versions.

## Use it when

- Write-heavy dataset ingestion where human-readable JSONL on disk is a goal

## Skip it when

- Workloads scan or randomly read more than they write: SQLite or Sled is faster
- You need SQL queries, joins or aggregations

## How it is fast

Writes are buffered appends to JSONL files with an mmap'd binary index, so ingestion avoids B-tree maintenance; reads pay JSON parsing, which is why scans trail SQLite.

## What it costs

- JSON parsing on every read
- Cold-start index load (~146 ms for 100k entries)

## Problems with the evidence

- Headline ratios come from the Python binding rather than engine-to-engine runs
- SQLite configured in WAL mode with synchronous=NORMAL in the Python benchmark
- No commits since December 2025

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | **ZDS Native** | **4.66M** | 292k | **510k** | 7k | **308k** | | SQLite | 237k | 267k | 263k | 89k | 88k |
>
> — [github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b8…](https://github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b87055f/README.md)

> - **Write: ZDS is 20x faster** than SQLite, 7x faster than HF Datasets - **Random warm: ZDS is 3.5x faster** than SQLite (308k vs 88k)
>
> — [github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b8…](https://github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b87055f/README.md)

> | **ZDS Native** | **4.26M** | 385k | **828k** | 6k | 201k | | SQLite | 344k | **735k** | 650k | 147k | **263k** |
>
> — [github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b8…](https://github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b87055f/README.md)

> - **Write: ZDS is 12x faster** than SQLite, 10x faster than LevelDB
>
> — [github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b8…](https://github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b87055f/README.md)

> | 10,000 | **59 ms** (170k/s) | 163 ms (61k/s) | 114 ms (88k/s) |
>
> — [github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b8…](https://github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b87055f/BENCHMARK.md)

> - ZDS is **2-3x faster** than SQLite for writes
>
> — [github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b8…](https://github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b87055f/BENCHMARK.md)

> | 100,000 | 263 ms | 95 ms | **21 ms** | **20 ms** | 80 ms | 22 ms |
>
> — [github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b8…](https://github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b87055f/BENCHMARK.md)

> - SQLite is **5-10x faster** for full scans (optimized for reads)
>
> — [github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b8…](https://github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b87055f/BENCHMARK.md)

> | ZDS | 2.0 ms | 505 K/s | | SQLite | 2.2 ms | 453 K/s | | Sled | **0.27 ms** | **3.6 M/s** |
>
> — [github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b8…](https://github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b87055f/BENCHMARK.md)

> ### Write Performance (Apple M3 Max)
>
> — [github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b8…](https://github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b87055f/BENCHMARK.md)

> ### Random Access Performance (1000 lookups on 10k docs)
>
> — [github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b8…](https://github.com/zippydata/zippy/blob/beba41e3631a4b9b75ce8d3cf4f8a17a5b87055f/BENCHMARK.md)

</details>
