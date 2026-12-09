# ArrowMetal (datafusion-arrowmetal GPU optimizer rule)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Swift and Metal (GPU kernels), with a Rust crate for DataFusion` · `Apache-2.0` · 🟢 active

> DataFusion optimizer rule that runs large sorts and some group-bys on the Apple silicon GPU: full sorts 6.9-28.8x faster than DataFusion on an M4 Max.

| | |
|---|---|
| **Beats** | Apache DataFusion 55.1.0 running the same SQL on the CPU (16 partitions, its own SortExec and hash aggregates) |
| **Claimed result** | Full sorts of 250,000 to 50,000,000 rows 6.9x to 28.8x faster than DataFusion alone; ORDER BY an int64 key over 50,000,000 rows 1,581.22 ms (6,104.1 CPU-ms) vs 69.74 ms (125.8 CPU-ms), 22.7x. Ten group-by series 2.31x to 4.27x warm (count(*) over 1,000,000 groups 75.36 vs 17.63 ms), 1.24x to 2.17x on the first run after 500 ms idle. Left to DataFusion because slower on the GPU: top-k 0.14x to 0.41x, filters 0.31x to 0.79x. 13,632 query pairs, 0 mismatches |
| **Workload** | SQL queries over in-memory tables (MemTable) and Parquet of 250,000 to 50,000,000 rows, run in a DataFusion SessionContext with and without the ArrowMetal physical optimizer rule; answers compared before timing |
| **Metric** | wall time and CPU time per query (ms) |
| **Hardware** | Apple M4 Max (12 performance + 4 efficiency cores), 64 GB unified memory |
| **OS** | macOS 27.0 |
| **Toolchain** | rustc 1.95.0, --release with thin LTO; DataFusion 55.1.0, arrow-rs 59.3.0 |
| **Measured** | 2026-09-29 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Apple silicon, macOS 14 or later |
| **Install** | cargo add datafusion-arrowmetal (with datafusion =55.1.0; loads libArrowMetalC.dylib) |
| **Links** | [repository](https://github.com/singhpratech/ArrowMetal) · [documentation](https://docs.rs/datafusion-arrowmetal) · [benchmark](https://github.com/singhpratech/ArrowMetal/blob/48c847be6add22ccac30463c02851875a40b288a/README.md) |

## Verdict

For the plan nodes the rule takes by default, full sorts of 250,000 rows and up and ten group-by shapes, the speed-ups hold in recorded runs with every answer checked against DataFusion's (13,632 pairs, 0 mismatches), and the rule declines the shapes where the GPU loses (top-k at 0.14-0.41x, filters at 0.31-0.79x). The large sort figure partly reflects DataFusion using only about four cores, and first-run group-bys are a smaller 1.24-2.17x.

**Why tier A:** First-party, but the benchmark source, result CSVs, machine (Apple M4 Max), macOS version, rustc 1.95.0 and build flags are all in the repository.

## Use it when

- Analytical DataFusion queries on Apple silicon with full ORDER BY over hundreds of thousands of rows or more
- You want to free CPU time: a 50-million-row sort costs 126 CPU-ms instead of 6,104

## Skip it when

- Anything other than macOS on Apple silicon
- Queries dominated by top-k, filters or joins, which stay on the CPU
- Sorts above filters or joins, where DataFusion only has estimated row counts and the default rule leaves them

## How it is fast

A physical optimizer rule swaps DataFusion's SortExec and selected hash aggregates for a MetalExec that runs them as Metal compute kernels over Arrow buffers in unified memory, so there is no copy across a bus; it only takes nodes whose exact row count and column types fall in shapes measured faster, and leaves the rest of the plan to DataFusion.

## What it costs

- Depends on a Swift/Metal dynamic library alongside the Rust crate
- MetalExec emits a single partition, so DataFusion may have to repartition above it

## Problems with the evidence

- DataFusion's own 50-million-row sort used only about four of sixteen cores on average, inflating the ratio; Polars sorts the same data in 380 ms (1.0) and 149 ms (2.0)
- Warm figures are higher than first-run figures after idle (group-bys 1.24-2.17x)
- DataFusion is pinned to 55.1.0

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Full sorts **6.9x to 28.8x** faster than DataFusion alone (250,000 to 50,000,000 rows), ten group-by series **2.31x to 4.27x**; 13,632 query pairs, 0 mismatches. Left to DataFusion: top-k 0.14x to 0.41x, filters 0.31x to 0.79x.
>
> — [github.com/singhpratech/ArrowMetal/blob/48c847be6add22ccac30463c028…](https://github.com/singhpratech/ArrowMetal/blob/48c847be6add22ccac30463c02851875a40b288a/README.md)

> | `ORDER BY` an int64 key, 3 columns | 50,000,000 | 1,581.22 (6,104.1) | 69.74 (125.8) | **22.7x** | | `count(*)` over two int32 keys, 1,000,000 groups | 50,000,000 | 75.36 (1,127.5) | 17.63 (61.7) | **4.27x** |
>
> — [github.com/singhpratech/ArrowMetal/blob/48c847be6add22ccac30463c028…](https://github.com/singhpratech/ArrowMetal/blob/48c847be6add22ccac30463c02851875a40b288a/README.md)

> on the first run after 500 ms of idle against DataFusion's first run after the same idle, 1.24x to   2.17x
>
> — [github.com/singhpratech/ArrowMetal/blob/48c847be6add22ccac30463c028…](https://github.com/singhpratech/ArrowMetal/blob/48c847be6add22ccac30463c02851875a40b288a/README.md)

> DataFusion's own sort of 50,000,000 rows   spends 6,104.1 CPU-ms in 1,581.22 ms, about four of the sixteen cores on average, which is part of why   the figure is large
>
> — [github.com/singhpratech/ArrowMetal/blob/48c847be6add22ccac30463c028…](https://github.com/singhpratech/ArrowMetal/blob/48c847be6add22ccac30463c02851875a40b288a/README.md)

> **Machine and method.** Apple M4 Max (16 CPU cores: 12 performance, 4 efficiency), 64 GB, macOS 27.0; rustc 1.95.0, DataFusion 55.1.0, arrow-rs 59.3.0; the benchmark is `examples/bench.rs`, built `--release` with thin LTO.
>
> — [github.com/singhpratech/ArrowMetal/blob/48c847be6add22ccac30463c028…](https://github.com/singhpratech/ArrowMetal/blob/48c847be6add22ccac30463c02851875a40b288a/docs/DATAFUSION.md)

</details>
