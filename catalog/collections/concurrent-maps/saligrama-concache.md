# concache (lock-free concurrent hash map)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Concurrent maps](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> 2018 MIT PRIMES lock-free hash map, 7-18x faster than a 2019 RwLock<HashMap> but matched or beaten by ccl/dashmap in its own log.

| | |
|---|---|
| **Beats** | Arc<RwLock<HashMap>> from std (and chashmap) |
| **Claimed result** | 1 reader + 1 writer, uniform keys, ops/s: std 162040 reads and 158394 writes; chashmap 1634056 and 1498353; ccl::DHashMap 3799135 and 2559753; concache::manual 2939068 and 1210613. About 18x reads and 7.6x writes over std (derived from page data) |
| **Workload** | Reader and writer threads hammering random keys (uniform or Zipf 1.03) out of 10,000 for 5 s; 1-32 readers, 1-4 writers |
| **Metric** | throughput (ops/s per thread) |
| **Hardware** | 40-core machine, Intel Xeon E5-2660 v3 @ 2.60GHz |
| **Measured** | 2019-07 |
| **Last commit** | 2020-01-04 |
| **Platforms** | Any |
| **Install** | cargo add concache |
| **Links** | [repository](https://github.com/saligrama/concache) · [documentation](https://docs.rs/concache) · [benchmark](https://github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8d7fe938e/results.log) |

## Verdict

Against a 2019 std RwLock<HashMap> it is an order of magnitude ahead (1 reader + 1 writer: 2,939,068 vs 162,040 reads/s and 1,210,613 vs 158,394 writes/s), and with many readers the std writer starves to 0 ops/s. But the same log shows ccl::DHashMap (the precursor of dashmap) matching it on reads and beating it 2-7x on writes, the table never resizes, and std's RwLock was reimplemented on futexes in Rust 1.62, so the baseline it beat no longer exists.

**Why tier C:** First-party; the benchmark binary, run script and raw log are public and the CPU is named, but no toolchain is stated.

## Use it when

- Studying lock-free hash map designs (it accompanies the paper 'A practical analysis of Rust's concurrency story')

## Skip it when

- Production use: dashmap, papaya or scc are maintained and resize
- Your key count grows: concache never resizes and slows as chains lengthen

## How it is fast

Fixed array of buckets, each a lock-free linked list, with memory reclaimed by crossbeam-epoch or a hand-written quiescent-state scheme, so readers never take a lock and writers only CAS one bucket.

## What it costs

- No resizing
- Linked-list buckets: pointer chasing and per-node allocation

## Problems with the evidence

- std RwLock in this run is the pre-1.62 pthread implementation, which starved writers
- ccl::DHashMap beats it on writes in the same log
- Per-op cost includes Instant::now, a uniform draw and a Zipf draw for every backend

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

>  1  1 uniform    std          158394 ops/s write 0
>
> — [github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8…](https://github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8d7fe938e/results.log)

>  1  1 uniform    std          162040 ops/s read 0
>
> — [github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8…](https://github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8d7fe938e/results.log)

>  1  1 uniform    chashmap    1498353 ops/s write 0
>
> — [github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8…](https://github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8d7fe938e/results.log)

>  1  1 uniform    chashmap    1634056 ops/s read 0
>
> — [github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8…](https://github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8d7fe938e/results.log)

>  1  1 uniform    ccl::DHashMap  2559753 ops/s write 0
>
> — [github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8…](https://github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8d7fe938e/results.log)

>  1  1 uniform    ccl::DHashMap  3799135 ops/s read 0
>
> — [github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8…](https://github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8d7fe938e/results.log)

>  1  1 uniform    concache::manual  1210613 ops/s write 0
>
> — [github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8…](https://github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8d7fe938e/results.log)

>  1  1 uniform    concache::manual  2939068 ops/s read 0
>
> — [github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8…](https://github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8d7fe938e/results.log)

> 32  1 uniform    std               0 ops/s write 0
>
> — [github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8…](https://github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8d7fe938e/results.log)

> a 40-core machine with Intel(R) Xeon(R) CPU E5-2660 v3 @ 2.60GHz CPUs.
>
> — [github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8…](https://github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8d7fe938e/README.md)

> let span = 10000;
>
> — [github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8…](https://github.com/saligrama/concache/blob/0a23bfc41f5d8c4614038a473e502ec8d7fe938e/src/bin/benchmark.rs)

</details>
