# PDQ (FST side index for needle lookups in Parquet)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (with Python bindings via PyO3)` · `MIT` · 🟢 active

> Rust FST sidecar index for Parquet that answers rare-value lookups in ~7 ms flat, 28x faster than tuned DuckDB with bloom filters at 1,000 files.

| | |
|---|---|
| **Beats** | DuckDB 1.5.4 (metadata cache on) over Parquet with bloom filters; DataFusion 53.0.0 and Polars 1.36.1 also measured |
| **Claimed result** | Single-needle end-to-end at 1000 files, warm: 7.12 ms vs DuckDB 200.84 ms (28×) and DataFusion 505.63 ms (71×); cold: 16.91 vs 272.57 ms (16×). Pruning decision with a watchlist: 0.040 vs 14.32 ms (358×) at 10 files, 254.5 vs 1673.9 ms (6.6×) at 1000 |
| **Workload** | Finding a rare indicator value (IP, hash, domain, email) across 10/100/1000 Parquet files of 800k rows each (up to ~54 GB, 8,000 row groups) |
| **Metric** | Median end-to-end query latency (ms), warm 30 runs and cold 5 runs |
| **Hardware** | AWS EC2 i4i.xlarge (4 vCPU, 32 GiB, local NVMe) |
| **OS** | Ubuntu 24.04 |
| **Toolchain** | DataFusion 54.0.0 inside PDQ; DuckDB 1.5.4, DataFusion (Python) 53.0.0, Polars 1.36.1, PyArrow 22.0.0 |
| **Last commit** | 2026-08-19 |
| **Platforms** | Builds from source with cargo or maturin |
| **Install** | Build from source (cargo build --release, or maturin develop for the Python bindings) |
| **Links** | [repository](https://github.com/erichutchins/pdq) · [benchmark](https://github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60fff8d3e/BENCHMARKS.md) |

## Verdict

On a careful, matched benchmark (every engine runs SELECT * and materialises the row, same thread count, standard tuning knobs on) a single rare value in 1 of 8,000 row groups is found in 7.12 ms warm against DuckDB's 200.84 ms at 1,000 files (28x), and 16.91 vs 272.57 ms cold (16x). PDQ stays flat as the corpus grows while the engines visit every file's metadata. The write-up flags its own limits: this is PDQ's best case (selective needle, random unsorted data that defeats min/max pruning), the DataFusion and Polars cold multiples are upper bounds, and the sidecar index is about 6x the size of the bloom filters and took ~85 min to build at 1,000 files.

**Why tier A:** First-party but fully specified: public harness, pinned commit, AWS i4i.xlarge, OS and every engine version, warm and cold runs.

## Use it when

- Threat hunting or IOC lookups across many Parquet log files where you need exact presence/absence
- High query rates over a stable corpus where a one-time index build pays off

## Skip it when

- Non-selective or aggregate queries: a scan engine is the right tool
- Data sorted or partitioned on the lookup column, where zonemaps already prune
- You cannot afford a sidecar ~6x larger than Parquet bloom filters

## How it is fast

A per-column finite-state transducer maps each value to the exact files and row groups containing it, so a query opens only the matched file and decodes only the matching row via DataFusion filter pushdown, instead of visiting and bloom-probing every file's metadata.

## What it costs

- Index build ~42 s at 10 files and ~85 min at 1000 files
- Index must be rebuilt as files change

## Problems with the evidence

- Best-case workload: random, unsorted data with a single rare needle
- DataFusion/Polars cold multiples are upper bounds per the author

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> |    1000 | **7.12** | 200.84 |     505.63 | 18997.64 |
>
> — [github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60f…](https://github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60fff8d3e/BENCHMARKS.md)

> At n=1000 PDQ is 28× faster than DuckDB and 71× faster than DataFusion.
>
> — [github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60f…](https://github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60fff8d3e/BENCHMARKS.md)

> |    1000 | **16.91** | 272.57 |    3952.82 | 50532.09 |
>
> — [github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60f…](https://github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60fff8d3e/BENCHMARKS.md)

> so **16× is the cold > headline**
>
> — [github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60f…](https://github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60fff8d3e/BENCHMARKS.md)

> |      10 | 0.040 ms |  14.32 ms |   **358×** |
>
> — [github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60f…](https://github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60fff8d3e/BENCHMARKS.md)

> |    1000 | 254.5 ms | 1673.9 ms |   **6.6×** |
>
> — [github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60f…](https://github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60fff8d3e/BENCHMARKS.md)

> Run on a dedicated AWS `i4i.xlarge` (4 vCPU, 32 GiB, local NVMe, Ubuntu 24.04)
>
> — [github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60f…](https://github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60fff8d3e/BENCHMARKS.md)

> DuckDB **1.5.4**, DataFusion (Python) **53.0.0**, Polars **1.36.1**, PyArrow **22.0.0**
>
> — [github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60f…](https://github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60fff8d3e/BENCHMARKS.md)

> The FST index is ~6× the bloom filters
>
> — [github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60f…](https://github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60fff8d3e/BENCHMARKS.md)

> ~42 s at n=10, ~85 min at n=1000
>
> — [github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60f…](https://github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60fff8d3e/BENCHMARKS.md)

> **Selective workload only** — a rare needle in 1 of 8,000 row groups, PDQ's best case.
>
> — [github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60f…](https://github.com/erichutchins/pdq/blob/f5e423f0b2822368081bc1f634a58ca60fff8d3e/BENCHMARKS.md)

</details>
