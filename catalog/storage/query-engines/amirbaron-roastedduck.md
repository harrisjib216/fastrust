# roastedDuck (DuckDB 1.5.6-compatible engine ported to Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Independent Rust reimplementation of DuckDB 1.5.6; within 2% of DuckDB on ClickBench at 16 vCPU, but up to 2.3x slower on 192-vCPU machines.

| | |
|---|---|
| **Beats** | DuckDB, the C++ engine it reimplements: the pinned DuckDB 1.5.6 source build in roastedDuck's own macOS runs, and the current DuckDB release from its installer on ClickBench |
| **Claimed result** | README, against the pinned C++ reference on macOS arm64, TPC-H SF10 and ClickBench at 1 and 14 threads: geometric-mean whole-process peak RSS "60–76% lower", geometric-mean best execution times "7–16% longer", and ClickBench summed best times "23–25% longer". Benchmarks page, Rust / C++: ClickBench at 14 threads 1.156 best-time geometric mean, 0.399 RSS geometric mean, 1.254 summed best time. ClickBench c6a.4xlarge, roastedDuck 1.5.6.post2 (2026-11-11) vs DuckDB (2026-11-12): load 174 s vs 111 s and about the same 20.5 GB on disk, 33.82 vs 25.35 s summed hot and 125.55 vs 115.08 s cold, 1.02x slower hot and 1.03x slower cold by ClickBench's geometric mean of (10 ms + time) ratios, faster on 18 of 43 hot queries (derived from page data). On c6a.metal it is 2.32x slower hot (35.22 vs 6.98 s summed) and 1.14x slower cold, and on c8g.metal-48xl 1.93x slower hot, while ClickHouse (2026-12-09) is 3.1x faster hot on the c6a.4xlarge (derived from page data). Reading the Parquet file directly, roastedDuck is 1.30x slower hot than DuckDB over the same file (derived from page data). |
| **Workload** | roastedDuck's runs: TPC-H SF10 and a ClickBench hits database, 65 queries at 1 and 14 threads, one warm-up and three timed repetitions, best time and whole-process peak RSS per query against DuckDB 1.5.6 built from source. ClickBench: the 100-million-row hits table loaded into each engine's native database file, 43 queries through the CLI, three runs each, the first after a page-cache drop; hot is the better of runs two and three. |
| **Metric** | query time (cold and hot), peak memory (RSS) in roastedDuck's runs |
| **Hardware** | roastedDuck's runs: Apple M4 Pro, 48 GiB. ClickBench: AWS c6a.4xlarge (16 vCPU AMD EPYC, 32 GB), c6a.metal (192 vCPU) and c8g.metal-48xl (192 vCPU Graviton4), 500 GB gp2 |
| **OS** | macOS 27.0.1 (roastedDuck's runs); Ubuntu 24.04 (ClickBench) |
| **Toolchain** | roastedDuck 1.5.6.post2 release archive (ClickBench); DuckDB from install.duckdb.org (ClickBench) or the pinned 1.5.6 source build (roastedDuck's runs) |
| **Measured** | 2026-11-11 |
| **Last commit** | 2026-11-20 |
| **Platforms** | macOS arm64 and Linux arm64/x86-64 (CLI, Python wheels, C API, ADBC, Go and Swift); not published on crates.io |
| **Install** | brew install amirbaron/roastedduck/roastedduck, or pip install roastedduck (imported as duckdb), or a release archive from GitHub |
| **Links** | [repository](https://github.com/amirbaron/roastedDuck) · [documentation](https://amirbaron.github.io/roastedDuck/) · [benchmark](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/roastedduck/results/20261111/c6a.4xlarge.json) |

## Verdict

roastedDuck's pitch is memory, not speed: 60-76% lower peak RSS by geometric mean than DuckDB 1.5.6 on its own macOS runs, at the price of 7-16% longer best times (23-25% summed on ClickBench). ClickBench's independent Linux runs bear out the time cost on a 16-vCPU c6a.4xlarge (1.02x slower hot and 1.03x cold by geometric mean, 1.33x by summed hot time) but show it growing on big machines: 2.3x slower hot on the 192-vCPU c6a.metal and 1.9x on the c8g.metal-48xl. The memory saving, the reason to choose it, has no independent measurement.

**Why tier B:** The speed comparison comes from ClickBench's public harness, independent of the author, with roastedDuck pinned to 1.5.6.post2 and machines stated. The memory claim is first-party on one Apple M4 Pro, with the harness and every timed sample published but no rustc version or flags stated.

## Use it when

- You want a DuckDB-compatible engine in Rust with lower memory use and can accept somewhat slower queries on machines of up to a few dozen cores
- You want to embed DuckDB-compatible SQL and files in a project that prefers a Rust implementation

## Skip it when

- You want speed: DuckDB was never slower on ClickBench, and was 2x faster hot on 192-vCPU machines
- You need full DuckDB compatibility or production support: it is a public preview with listed exceptions

## How it is fast

roastedDuck reimplements DuckDB's vectorized, morsel-parallel execution engine and its storage format in Rust, aiming at the same SQL and file compatibility. Its stated advantage is memory: lower whole-process peak RSS on most queries, which the author trades against somewhat longer execution times. ClickBench suggests its parallel scaling is the weak point: level with DuckDB on 16 vCPUs, about half its speed on 192.

## What it costs

- Loading the hits table took 174 s against DuckDB's 111 s on the same machine
- Some stress cases are much slower than DuckDB in the author's own runs (VARIANT 5.391x, checkpoint/index 3.042x)

## Problems with the evidence

- The memory figures are geometric means of per-query peaks on one Mac, including the Python measurement driver, not a bound on the largest query; the largest single-thread ClickBench peak was nearly unchanged
- ClickBench's DuckDB is the installer's current release, newer than the 1.5.6 that roastedDuck targets
- roastedDuck's own numbers come from a November 6, 2026 candidate measured on macOS; native Linux performance is not established by them

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> on macOS arm64 TPC-H SF10 and ClickBench workloads, at 1 and 14 threads, geometric-mean whole-process peak RSS was **60–76% lower**, with geometric-mean best execution times **7–16% longer**, versus the pinned C++ reference.
>
> — [github.com/amirbaron/roastedDuck/blob/26c67aaec3b8b0eed4f644e8a987f…](https://github.com/amirbaron/roastedDuck/blob/26c67aaec3b8b0eed4f644e8a987ffb8f48df8a1/README.md)

> ClickBench summed best times were **23–25% longer**.
>
> — [github.com/amirbaron/roastedDuck/blob/26c67aaec3b8b0eed4f644e8a987f…](https://github.com/amirbaron/roastedDuck/blob/26c67aaec3b8b0eed4f644e8a987ffb8f48df8a1/README.md)

> roastedDuck is an independent Rust implementation targeting the DuckDB 1.5.6 SQL, storage, and selected client contracts.
>
> — [github.com/amirbaron/roastedDuck/blob/26c67aaec3b8b0eed4f644e8a987f…](https://github.com/amirbaron/roastedDuck/blob/26c67aaec3b8b0eed4f644e8a987ffb8f48df8a1/README.md)

> ClickBench / 14 1.156 0.399 1.254
>
> — [amirbaron.github.io/roastedDuck/benchmarks/](https://amirbaron.github.io/roastedDuck/benchmarks/)

> as an Apple M4 Pro with 48 GiB RAM, running macOS 27.0.1.
>
> — [amirbaron.github.io/roastedDuck/benchmarks/](https://amirbaron.github.io/roastedDuck/benchmarks/)

> VARIANT 5.391× / 0.376× , batch reclaim 3.115× / 0.774× , compressed CSV 1.494× / 1.102× , checkpoint/index 3.042× / 0.593×
>
> — [amirbaron.github.io/roastedDuck/benchmarks/](https://amirbaron.github.io/roastedDuck/benchmarks/)

> Native Linux and physical iOS performance are not established by these measurements.
>
> — [amirbaron.github.io/roastedDuck/benchmarks/](https://amirbaron.github.io/roastedDuck/benchmarks/)

> VERSION=1.5.6.post2
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/roastedduck/install)

> "system": "roastedDuck", "date": "2026-11-11", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/roastedduck/results/20261111/c6a.4xlarge.json)

> "load_time": 174,
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/roastedduck/results/20261111/c6a.4xlarge.json)

> "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/roastedduck/results/20261111/c6a.metal.json)

> "machine": "c8g.metal-48xl",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/roastedduck/results/20261111/c8g.metal-48xl.json)

> "system": "roastedDuck (Parquet, single)",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/roastedduck-parquet/results/20261111/c6a.4xlarge.json)

> "system": "DuckDB", "date": "2026-11-12", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb/results/20261112/c6a.4xlarge.json)

> "load_time": 111,
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb/results/20261112/c6a.4xlarge.json)

> "system": "DuckDB", "date": "2026-11-10", "machine": "c6a.metal",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb/results/20261110/c6a.metal.json)

> curl https://install.duckdb.org | sh
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/duckdb/install)

> "system": "ClickHouse", "date": "2026-12-09", "machine": "c6a.4xlarge",
>
> — [github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017…](https://github.com/ClickHouse/ClickBench/blob/2707276668c4ae80a39546eebc017a6d76d443a5/clickhouse/results/20261209/c6a.4xlarge.json)

</details>
