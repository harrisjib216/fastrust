# orx-parallel (parallel iterators on concurrent iterators)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Data parallelism](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Parallel iterators where workers pull chunks from a shared concurrent iterator; well ahead of rayon on early-exit and fallible pipelines, behind it on recursion and sorting.

| | |
|---|---|
| **Beats** | rayon 1.12.0 parallel iterators with RAYON_NUM_THREADS set to the same count; the catalog default (std::thread with hand-split work) was not measured |
| **Claimed result** | Author's results, orx-parallel 4.0 default pool vs rayon at 4 threads: find_first after filter_map over 2^20 cheap items 243385 vs 3544651 ns (sequential 591263 ns); fallible validation of 2^20 items 5041101 vs 6293722 ns; but n-body with 4096 bodies and 50 steps 922907781 vs 882827460 ns, map-collect of 2^20 cheap items 2260301 vs 217643 ns, tree reduce of depth 8 and fanout 8 756729748 vs 560710805 ns, and sorting 2^20 u64 1007770 vs 311731 ns. Rayon slows with more threads: map-collect of 2^16 heavy items 705365 ns at 4 threads and 5230299 ns at 32, against 689966 ns for orx-parallel at 32. Over all 209 configurations the rayon/orx-parallel time ratio has a geometric mean of 1.26x at 4 threads (orx-parallel faster in 112) and 3.88x at 32 threads, and 1.60x with each library at its best thread count (derived from page data). |
| **Workload** | Benchmarks in 14 categories (map, filter and flat_map pipelines collected, reduced or searched; fallible and early-exit pipelines; n-body, TSP 2-opt, genetic and simulated-annealing algorithms; tree recursion; slice sorting) at 2^16 and 2^20 items, 4 to 32 threads, each variant in its own process. |
| **Metric** | time |
| **Toolchain** | cargo run --release (edition 2024), mean of 100 runs after 20 warm-up runs; rustc version not stated |
| **Measured** | 2026-09 |
| **Last commit** | 2026-10-02 |
| **Platforms** | All std targets with threads; no_std with a fixed-chunk runner; wasm32 through Web Workers with the wasm feature |
| **Install** | cargo add orx-parallel |
| **Links** | [repository](https://github.com/orxfun/orx-parallel) · [documentation](https://docs.rs/orx-parallel) · [benchmark](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/README.md) |

## Verdict

In the author's 209 configurations, orx-parallel wins clearly on early-exit searches, fallible pipelines and non-indexed iterators, but at 4 threads rayon is ahead on the n-body, genetic and similar algorithm workloads, plain map-collect, tree recursion and sorting. The 2.5x to 3.9x average leads at 16 to 32 threads coincide with rayon slowing as threads are added while orx-parallel caps its pool at the machine's available parallelism, which suggests rayon was oversubscribed.

**Why tier C:** First-party results with public, runnable benchmark code and a runner in a separate repository, but no CPU, core count, OS or rustc version is stated.

## Use it when

- Searches that stop early (find, find_first, any) and fallible pipelines that should stop at the first error, where it won in every configuration at its best thread count
- Parallelizing iterators that are not indexed, such as filtered, chained or arbitrary iterators, or collections that implement its concurrent-iterator traits

## Skip it when

- Recursive divide-and-conquer and sorting: rayon won every tree benchmark at its best thread count, and the orx sort is experimental
- Plain map-and-collect or compute-heavy loops over slices at moderate thread counts, where rayon was as fast or faster at 4 threads
- You rely on rayon's ecosystem (join, scope, par_sort, crates with rayon features)

## How it is fast

Instead of rayon's recursive splitting and work stealing, a fixed set of workers repeatedly pulls chunks from one concurrent iterator through an atomic cursor. The default runner starts with small chunks, times them, then settles on a chunk size, which amortizes the atomic pulls for cheap items while keeping early-exit searches responsive. Workers are created once in a persistent pool and reused across computations.

## What it costs

- A second thread pool if the program also uses rayon, unless the persistent-pool-rayon feature puts orx-parallel on rayon-core's pool
- Smaller ecosystem than rayon and an API that changed across major versions (4.x in 2026)
- Relies on unsafe code in its pools and concurrent collections, including explicit Sync implementations for runners

## Problems with the evidence

- First-party results from September 2026 on an unstated machine; the thread counts go to 32, but the core count is not given.
- orx-parallel's pool never uses more threads than std::thread::available_parallelism(), while RAYON_NUM_THREADS starts that many threads; rayon's times rise sharply beyond 8 threads, so the high-thread-count rows probably compare an oversubscribed rayon with a capped orx-parallel.
- Each value is a mean of 100 runs from one process, with no spread reported; the sequential baseline itself varies by up to 1.5x between runs of the same input (2517526 ns vs 3109787 ns for map-collect of 2^16 heavy items).
- Inputs labelled 2e16 and 2e20 are 2^16 and 2^20 items; many light workloads are slower in parallel than sequentially for both libraries.

## Evidence

<details>
<summary>29 quotes from the sources, checked 2026-12-05</summary>

> method,num_threads,n,task,time (ns)
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/first/filtermap.csv)

> seq,4,2e20,light,591263
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/first/filtermap.csv)

> rayon,4,2e20,light,3544651
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/first/filtermap.csv)

> orx-basic,4,2e20,light,243385
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/first/filtermap.csv)

> orx-basic,4,2e20,success-heavy,5041101
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/fallible/validation_result.csv)

> rayon,4,2e20,success-heavy,6293722
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/fallible/validation_result.csv)

> method,num_threads,bodies,steps,time (ns)
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/algorithms/n_body.csv)

> rayon,4,4096,50,882827460
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/algorithms/n_body.csv)

> orx-basic,4,4096,50,922907781
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/algorithms/n_body.csv)

> rayon,4,2e20,light,217643
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/collect/map.csv)

> orx-basic,4,2e20,light,2260301
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/collect/map.csv)

> rayon,4,2e16,heavy,705365
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/collect/map.csv)

> rayon,32,2e16,heavy,5230299
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/collect/map.csv)

> orx-basic,32,2e16,heavy,689966
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/collect/map.csv)

> seq,4,2e16,heavy,2517526
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/collect/map.csv)

> seq,16,2e16,heavy,3109787
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/collect/map.csv)

> method,num_threads,depth,fanout,time (ns)
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/recursive/tree_reduce.csv)

> rayon,4,8,8,560710805
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/recursive/tree_reduce.csv)

> orx-basic,4,8,8,756729748
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/recursive/tree_reduce.csv)

> rayon,4,2e20,u64,311731
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/sort/slice.csv)

> orx-basic,4,2e20,u64,1007770
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/docs/results/sort/slice.csv)

> 1 << self.n
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/collect/map/src/input.rs)

> orx-parallel = { version = "4.0", default-features = false }
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/collect/map/Cargo.toml)

> rayon = { version = "1.12.0" }
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/collect/map/Cargo.toml)

> The runner sets both `RAYON_NUM_THREADS` and `ORX_NUM_THREADS` for each run.
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/README.md)

> --warmup-runs 20 \     --actual-runs 100
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/bench-runner-all/run-all.sh)

> let elapsed_ns_per_run = elapsed_ns / args.actual_runs as u128;
>
> — [github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f…](https://github.com/orxfun/orx-parallel-benchmarks/blob/3c6eda5ccad962452a6f2ce89325be64e7d31117/bench-helper/src/runner.rs)

> The number of worker threads is fixed at startup to the minimum of: - the value of `ORX_NUM_THREADS` environment variable (if set to a positive integer), and - the available system parallelism (`std::thread::available_parallelism()`).
>
> — [github.com/orxfun/orx-parallel/blob/a6b295c27c4fd405dd5aa9cc93f435c…](https://github.com/orxfun/orx-parallel/blob/a6b295c27c4fd405dd5aa9cc93f435c7258b6afe/docs/thread_usage.md)

> `AdaptiveChunkRunner` starts with small chunks, records timing in `complete_chunk(...)`, and then switches to a selected fixed chunk size.
>
> — [github.com/orxfun/orx-parallel/blob/a6b295c27c4fd405dd5aa9cc93f435c…](https://github.com/orxfun/orx-parallel/blob/a6b295c27c4fd405dd5aa9cc93f435c7258b6afe/docs/parallel_runner.md)

</details>
