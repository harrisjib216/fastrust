# static-search-tree (S+ tree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · No open-source license · `Rust` · `MIT` · 🟡 stale

> Static B+-tree-style search tree for sorted u32 keys: about 10x faster than std binary_search one query at a time on large inputs, and 40x with batched, interleaved queries.

| | |
|---|---|
| **Beats** | Rust standard library slice::binary_search on a sorted Vec<u32>, one query at a time |
| **Claimed result** | 4GB input: std binary search 1150ns/query vs 27ns/query for the optimized S-tree with interleaved queries, 'over 40x speedup!' (single thread); 6 threads go from 27ns to 7ns. At 1GB: binary search around 1150ns/query, Eytzinger 6x faster at 200ns/query. One query at a time, the S-tree goes from 240ns/query (Eytzinger) to 140ns/query (auto-vectorized) and 115ns/query (hand-optimized); batching saturates at 45ns/query (2.5x faster) around batch size 16. S-tree one-at-a-time vs binary search is about 10x (derived from page data) |
| **Workload** | lower_bound queries (smallest value >= q) on a sorted list of random 32-bit unsigned integers, with input sizes from in-cache up to 4GB, and random queries |
| **Metric** | ns per query (throughput) |
| **Hardware** | Intel i7-10750H laptop with the frequency fixed to 2.6GHz; 32KiB L1 and 256KiB L2 per core, 12MiB shared L3 |
| **OS** | Linux (not stated precisely) |
| **Toolchain** | nightly Rust (version not stated) with -C target-cpu=native; AVX2 only |
| **Measured** | 2024-12-18 |
| **Last commit** | 2025-10-29 |
| **Platforms** | x86-64 with AVX2 (the SIMD code targets AVX2); nightly Rust |
| **Install** | Not on crates.io; git dependency on https://github.com/RagnarGrootKoerkamp/static-search-tree (nightly Rust, build with -C target-cpu=native) |
| **Links** | [repository](https://github.com/RagnarGrootKoerkamp/static-search-tree) · [documentation](https://curiouscoding.nl/posts/static-search-tree/) · [benchmark](https://curiouscoding.nl/posts/static-search-tree/) |

## Verdict

The 'over 40x' headline (1150ns/query for std binary search vs 27ns) needs the S-tree's batched, interleaved query API with prefetching on 4GB of u32 keys. Answering one query at a time, the hand-optimized S-tree is 115ns/query, which is about 10x faster than binary search at 1GB (derived from page data). The code is a research project that the author says is not meant to be used as a dependency, and it needs nightly Rust and AVX2.

**Why tier C:** First-party blog post with the CPU, its fixed frequency and cache sizes, and a public bench binary and plot scripts. The rustc nightly version is not stated, and the repo has changed since the post.

## Use it when

- High-throughput lower_bound lookups on a large, static sorted array of u32 keys that is much bigger than the L2/L3 cache
- You can submit queries in batches and accept answers in batch order
- You want a reference design to port into your own index (suffix-array search, for example)

## Skip it when

- The array fits in L2 cache: there the Eytzinger layout performs as well as binary search, and the gains are small
- You need a stable-Rust, documented crate, dynamic inserts, or key types other than u32
- Lookups arrive one at a time with latency requirements: the 40x figure depends on batching

## How it is fast

Keys are laid out as a static, implicit B+ tree of 64-byte cache-line nodes (16 u32 keys each), so each level costs one cache miss instead of about four for binary search. The in-node search is a branchless SIMD compare-and-popcount. Queries are processed in batches, with the next level's nodes prefetched, so many memory loads are in flight at once. Interleaving queries at different tree levels balances the CPU-bound top levels against the memory-bound bottom ones. It costs about 6% extra space.

## What it costs

- About 6% space overhead and a build step for the static layout
- Static only: rebuild to change the keys

## Problems with the evidence

- The headline compares a batched, interleaved API against one-at-a-time std::binary_search
- All plots measure throughput over a whole batch of queries (index.query(all_queries)), not single-lookup latency
- The baseline 1150ns/query is quoted at both 1GB and 4GB input
- A single laptop CPU with a fixed clock; in-cache sizes were not the focus
- With 6 threads the runtime is limited by total RAM throughput

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> As a baseline, we will use the Rust standard library binary search implementation.
>
> — [curiouscoding.nl/posts/static-search-tree/](https://curiouscoding.nl/posts/static-search-tree/)

> At 1GB input, binary search needs around 1150ns/query , while Eytzinger is 6x faster at 200ns/query .
>
> — [curiouscoding.nl/posts/static-search-tree/](https://curiouscoding.nl/posts/static-search-tree/)

> Thus, all plots will show the throughput of doing index.query(all_queries).
>
> — [curiouscoding.nl/posts/static-search-tree/](https://curiouscoding.nl/posts/static-search-tree/)

> Figure 6: Using the S-tree with an optimized find function improves throughput from 240ns/query for Eytzinger to 140ns/query for the auto-vectorized one, and down to 115ns/query for the final hand-optimized version, which is over 2x speedup!
>
> — [curiouscoding.nl/posts/static-search-tree/](https://curiouscoding.nl/posts/static-search-tree/)

> until it saturates at 45ns/query (2.5x faster) around 16
>
> — [curiouscoding.nl/posts/static-search-tree/](https://curiouscoding.nl/posts/static-search-tree/)

> All together, we went from 1150ns/query for binary search on 4GB input to 27ns for the optimized S-tree with interleaved queries, over 40x speedup!
>
> — [curiouscoding.nl/posts/static-search-tree/](https://curiouscoding.nl/posts/static-search-tree/)

> A large part of this improvement is due to batching queries and prefetching upcoming nodes.
>
> — [curiouscoding.nl/posts/static-search-tree/](https://curiouscoding.nl/posts/static-search-tree/)

> Figure 34: When using 6 threads, runtime goes down from 27ns to 7ns
>
> — [curiouscoding.nl/posts/static-search-tree/](https://curiouscoding.nl/posts/static-search-tree/)

> i7-10750H CPU, with the frequency fixed to 2.6GHz
>
> — [curiouscoding.nl/posts/static-search-tree/](https://curiouscoding.nl/posts/static-search-tree/)

> 32KiB L1 cache per core, 256KiB L2 cache per core, and 12MiB L3 cache shared
>
> — [curiouscoding.nl/posts/static-search-tree/](https://curiouscoding.nl/posts/static-search-tree/)

> only be using AVX2 instructions here
>
> — [curiouscoding.nl/posts/static-search-tree/](https://curiouscoding.nl/posts/static-search-tree/)

> Eytzinger layout performs as good as binary search when the array fits in L2 cache
>
> — [curiouscoding.nl/posts/static-search-tree/](https://curiouscoding.nl/posts/static-search-tree/)

> Code is not really intended to be used as-is as a dependency in other
>
> — [github.com/RagnarGrootKoerkamp/static-search-tree/blob/e05b21596a64…](https://github.com/RagnarGrootKoerkamp/static-search-tree/blob/e05b21596a64c885e9d08bdad3f8103b64c0ba69/readme.org)

> faster, at the cost of 6% space overhead
>
> — [github.com/RagnarGrootKoerkamp/static-search-tree/blob/e05b21596a64…](https://github.com/RagnarGrootKoerkamp/static-search-tree/blob/e05b21596a64c885e9d08bdad3f8103b64c0ba69/readme.org)

> cargo run -r --bin bench -- --release
>
> — [github.com/RagnarGrootKoerkamp/static-search-tree/blob/e05b21596a64…](https://github.com/RagnarGrootKoerkamp/static-search-tree/blob/e05b21596a64c885e9d08bdad3f8103b64c0ba69/readme.org)

> let idx = self.vals.binary_search(&q).unwrap_or_else(|i| i);
>
> — [github.com/RagnarGrootKoerkamp/static-search-tree/blob/e05b21596a64…](https://github.com/RagnarGrootKoerkamp/static-search-tree/blob/e05b21596a64c885e9d08bdad3f8103b64c0ba69/src/binary_search.rs)

</details>
