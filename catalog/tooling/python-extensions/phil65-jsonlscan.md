# jsonlscan (parallel filter, projection and aggregation over JSON Lines in Rust, with Python and Node bindings and a CLI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (memchr, sonic-rs) with PyO3 and Node bindings` · `MIT` · 🟢 active

> A Rust JSONL scanner that aggregated 2.7 GB of logs 2.7x faster than orjson-based Python on one thread and about 8x faster than DuckDB with 8 threads.

| | |
|---|---|
| **Beats** | Python with orjson and a byte prefilter (one thread), and DuckDB read_json with explicit columns |
| **Claimed result** | README (2.7 GB, 1,051 files, 770k lines; 16 CPUs): Python orjson + byte prefilter, 1 thread 5.7 s; DuckDB read_json, 16 threads 4.7 s (1.3 GB RAM); Polars scan_ndjson fails; jsonlscan 1 thread 2.1 s; 8 threads 0.5–0.6 s. |
| **Workload** | Per file: count user and assistant entries, first and last timestamp and four token sums over Claude Code JSONL transcripts, called from Python. |
| **Metric** | wall time, s |
| **Hardware** | 16 CPUs (model not stated) |
| **Toolchain** | CPython 3.14+ |
| **Measured** | 2026 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Python 3.14+ (abi3 and free-threaded wheels), Node.js, CLI |
| **Install** | pip install jsonlscan; npm install @phil65/jsonlscan |
| **Links** | [repository](https://github.com/phil65/jsonlscan) · [benchmark](https://github.com/phil65/jsonlscan/blob/0f7c874a6308915999f0cecb6b4c506381fbf9a9/README.md) |

## Verdict

On 2.7 GB of JSONL transcripts (1,051 files, 770k lines) on a 16-CPU machine, a per-file aggregation took 2.1 s with jsonlscan on one thread against 5.7 s for orjson-based Python (about 2.7x), and 0.5-0.6 s on 8 threads against 4.7 s for DuckDB on 16 threads (about 8-9x), with results identical to the Python reference (derived from page data). The machine was busy with other work and files were in the page cache.

**Why tier C:** First-party single run on an unspecified 16-CPU machine that was busy; the benchmark script is in the repository.

## Use it when

- You filter or aggregate gigabytes of JSON Lines logs or transcripts from Python or Node
- Lines may be invalid and must be validated rather than crash the scan

## Skip it when

- You need joins or SQL over the data: DuckDB is more general
- Files are small enough that parsing every line in Python is already instant

## How it is fast

Skips lines that cannot match with a SIMD memchr substring prefilter, parses the rest with sonic-rs keeping only the queried fields (no documents built), and splits files into line-aligned byte ranges processed on every core.

## What it costs

- A query DSL rather than arbitrary Python per line

## Problems with the evidence

- Single first-party run on a busy machine, page cache warm
- CPython 3.14+ only for the Python wheel

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> On 2.7 GB of Claude Code transcripts (1,051 files, 770k lines; 16 CPUs), per file: the number of user and assistant entries, first and last timestamp and four token sums, called from Python (`scripts/bench.py`; files in the page cache, the machine busy with other work):
>
> — [github.com/phil65/jsonlscan/blob/0f7c874a6308915999f0cecb6b4c506381…](https://github.com/phil65/jsonlscan/blob/0f7c874a6308915999f0cecb6b4c506381fbf9a9/README.md)

> | Python, `orjson` + byte prefilter, 1 thread | 5.7 s | | DuckDB `read_json` with explicit columns, 16 threads | 4.7 s (1.3 GB RAM) | | Polars `scan_ndjson` | fails on the first invalid line | | jsonlscan, 1 thread | 2.1 s | | jsonlscan, 8 threads | 0.5–0.6 s |
>
> — [github.com/phil65/jsonlscan/blob/0f7c874a6308915999f0cecb6b4c506381…](https://github.com/phil65/jsonlscan/blob/0f7c874a6308915999f0cecb6b4c506381fbf9a9/README.md)

> the results are identical to the Python reference.
>
> — [github.com/phil65/jsonlscan/blob/0f7c874a6308915999f0cecb6b4c506381…](https://github.com/phil65/jsonlscan/blob/0f7c874a6308915999f0cecb6b4c506381fbf9a9/README.md)

</details>
