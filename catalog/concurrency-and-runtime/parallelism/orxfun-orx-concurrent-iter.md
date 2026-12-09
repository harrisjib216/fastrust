# orx-concurrent-iter (concurrent iterator over a generic Iterator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Data parallelism](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Thread-safe iterator that many threads pull from; chunked pulls ran 3x to 9x faster than rayon's par_bridge on the author's generic-iterator benchmark.

| | |
|---|---|
| **Beats** | rayon 1.x par_bridge over the same sequential iterator (rayon picks its thread count; the concurrent iterator uses 8 scoped std threads), and a sequential loop |
| **Claimed result** | README table, input size 65536: short process, sequential 4.65 ms, rayon 15.71 ms, ConcurrentIter (chunk_size = 1) 15.72 ms, ConcurrentIter (chunk_size = 64) 1.80 ms; long process, sequential 24.30 ms, rayon 23.08 ms, chunk 1 19.09 ms, chunk 64 7.27 ms. results.csv (ns): small process at 4096 items, seq 261312, rayon 2346026, orx 1352590, orx-c64 550141; at 65536, seq 4544577, rayon 19366086, orx 26042400, orx-c64 2355728; large output at 65536, seq 25931565, rayon 22039898, orx 26617474, orx-c64 7856610. Chunked ConcurrentIter is 8.7x faster than rayon par_bridge and 2.6x faster than sequential on the short process, and 3.2x faster than rayon on the long one (derived from page data). |
| **Workload** | Filter and map a sequence of random integers below 999 through a generic (non-indexed) iterator, then build a small struct per item (string formatting, Fibonacci, small Vecs) and collect, at 4,096 and 65,536 items; the concurrent iterator runs on 8 scoped threads. |
| **Metric** | time |
| **Toolchain** | criterion with orx-criterion; rayon 1.12.0 in the current Cargo.toml (rustc version not stated) |
| **Measured** | 2025-04 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Any Rust target with threads |
| **Install** | cargo add orx-concurrent-iter |
| **Links** | [repository](https://github.com/orxfun/orx-concurrent-iter) · [documentation](https://docs.rs/orx-concurrent-iter) · [benchmark](https://github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a54a3f7cfd36c4ea51/README.md) |

## Verdict

In the author's README table, mapping 65,536 items pulled from a filtered iterator took 1.80 ms with ConcurrentIter in chunks of 64 against 15.71 ms for rayon's par_bridge (8.7x) and 4.65 ms sequentially; with a heavier map the figures were 7.27, 23.08 and 24.30 ms (derived from page data). The win comes from pulling 64 items per lock: pulling one at a time tied rayon on the short process (15.72 vs 15.71 ms) and was slower than rayon at 65,536 items in the newer results.csv, where the 4,096-item cheap case is also 2.1x slower than sequential even in chunks. par_bridge is rayon's slow path; nothing was compared on slices or ranges, where rayon splits work without a lock.

**Why tier C:** First-party; the criterion benchmarks and a results.csv are in the repository, but no CPU, core count, OS or rustc version is given.

## Use it when

- You must parallelize over an iterator that is not indexed (a filter, a reader, a generator) and can pull items in chunks
- You want to write the worker loop yourself with std::thread::scope instead of using a parallel-iterator framework

## Skip it when

- The work per item is tiny and the input small: at 4,096 cheap items every parallel version, chunked or not, was slower than the sequential loop
- The data is a slice, Vec or range that rayon can split directly; only par_bridge was benchmarked
- You want map/filter/reduce pipelines over concurrent iterators rather than a hand-written pull loop; that is the sister crate orx-parallel

## How it is fast

Each thread pulls items from a shared iterator; for slices, vectors and ranges this is an atomic index bump, while a generic Iterator has to be locked per pull. A chunk puller takes many items per lock acquisition (64 in the benchmark) and hands them out as a plain iterator, so lock traffic falls by that factor. rayon's par_bridge instead feeds a generic iterator to its work-stealing pool item by item.

## What it costs

- The caller picks the chunk size: too small pays a lock per item, too large hurts load balancing
- Output order is not preserved when each thread collects its own results

## Problems with the evidence

- The comparison is against par_bridge, rayon's adaptor for non-indexed iterators, not rayon's usual indexed parallel iterators
- Thread counts differ: rayon chooses its own pool size while the concurrent iterator uses a fixed 8 threads
- No hardware or toolchain is stated; the README table dates from April 2025 and the README links a benchmark file (con_iter_of_iter_short.rs) that does not exist in the repository
- Pulling one item at a time (chunk_size = 1) was no faster than rayon and, in results.csv, slower than sequential at 65,536 items

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> | Process         | Input Size | Method                           | Computation Time (ms) | | --------------- | ---------- | -------------------------------- | --------------------- | | short `process` | 65536      | sequential                       | 4.65                  | |                 |            | rayon                            | 15.71                 | |                 |            |…
>
> — [github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a5…](https://github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a54a3f7cfd36c4ea51/README.md)

> *Default parallel iterator of rayon created by the par_bridge is used which might use available threads. For the concurrent iterator tests, 8 threads are spawned for each test case.*
>
> — [github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a5…](https://github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a54a3f7cfd36c4ea51/README.md)

> However, due to the fact that the provider is any iterator type (we lack any further useful information to optimize), pulling of elements from the iterator is synchronized.
>
> — [github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a5…](https://github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a54a3f7cfd36c4ea51/README.md)

> con_iter_of_iter,5,2,1,65536,seq,25931565 con_iter_of_iter,6,2,2,65536,rayon,22039898 con_iter_of_iter,7,2,3,65536,orx,26617474 con_iter_of_iter,8,2,4,65536,orx-c64,7856610 con_iter_of_iter_small,1,1,1,4096,seq,261312 con_iter_of_iter_small,2,1,2,4096,rayon,2346026 con_iter_of_iter_small,3,1,3,4096,orx,1352590 con_iter_of_iter_small,4,1,4,4096,orx-c64,550141 con_iter_of_iter_small,5,2,1,65536,seq,…
>
> — [github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a5…](https://github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a54a3f7cfd36c4ea51/benches/results.csv)

> Method::ConcurrentIterChunk => con_iter(values, 8, 64),
>
> — [github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a5…](https://github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a54a3f7cfd36c4ea51/benches/con_iter_of_iter.rs)

>         .filter(|x| *x % 3 > 0)         .map(|x| x + 1)         .par_bridge()
>
> — [github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a5…](https://github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a54a3f7cfd36c4ea51/benches/con_iter_of_iter.rs)

> rayon = "1.12.0"
>
> — [github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a5…](https://github.com/orxfun/orx-concurrent-iter/blob/fd3f96cbe4da28c81d4f95a54a3f7cfd36c4ea51/Cargo.toml)

</details>
