# mih-rs (multi-index hashing for Hamming search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Vector similarity search](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Multi-index hashing for exact Hamming-space neighbour search; its 19-94x lead over linear search is measured against a scan that allocates and fully sorts all 10 million distances per query.

| | |
|---|---|
| **Beats** | Exhaustive linear scan over all binary codes (the crate's own LinearSearch) |
| **Claimed result** | 10 million u64 codes, ms per query: LinearSearch 629.1 vs MIH 6.7 (K=1) and 33.2 (K=100); u32: LinearSearch 626.87 vs MIH 0.38 (K=1) and 4.35 (K=100). README headline: 19-94 times faster than linear search when k = 1..100 |
| **Workload** | Top-k Hamming-distance search (k = 1, 10, 100) for 100 random queries over N random 32- or 64-bit codes, N = 10,000 to 10,000,000 |
| **Metric** | Average milliseconds per query |
| **Hardware** | MacBook Pro (2019), quad-core Intel Core i5 @2.4 GHz, 16 GB RAM |
| **OS** | macOS (implied by the machine) |
| **Last commit** | 2024-02-17 |
| **Platforms** | Any Rust target |
| **Install** | cargo add mih-rs |
| **Links** | [repository](https://github.com/kampersanda/mih-rs) · [documentation](https://docs.rs/mih-rs) · [benchmark](https://github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a2951b28bf6/README.md) |

## Verdict

The headline is 19-94x faster than linear search for top-k on 10 million 64-bit codes (629.1 ms per query against 33.2 ms at k=100 and 6.7 ms at k=1). The linear baseline is heavier than it needs to be. For every query it allocates a fresh 10-million-entry vector of (id, distance) pairs and then stably sorts all of it, where a top-k scan would keep a k-element heap or use select_nth_unstable. Most of the 629 ms is that allocation and the full sort, not the popcounts. Multi-index hashing does beat a linear scan by a wide margin at this size, but the published multiples overstate it.

**Why tier C:** Benchmark program in the repository and the machine is stated, but no rustc version or flags, and it is first-party with a deliberately naive baseline.

## Use it when

- Exact range or top-k search over millions of 32/64-bit binary codes (image hashes, LSH sketches)

## Skip it when

- Small collections: at 10,000 u64 codes MIH at k=100 (0.41 ms) is slower than the linear scan (0.36 ms) in the README's own table
- You need wider codes than u64 or approximate search

## How it is fast

Splits each code into m substrings and indexes every substring in its own hash table (Norouzi et al.). By the pigeonhole principle a neighbour within radius r must match some substring within radius r/m, so a query probes only small neighbourhoods in each table and grows the radius until k results are certain.

## What it costs

- Index memory and build time on top of the raw codes
- Speedup shrinks as k or the radius grows

## Problems with the evidence

- The LinearSearch baseline allocates an N-element result vector per query and runs a stable full sort on it instead of a top-k selection, which inflates its time
- Timings use whole milliseconds summed over 100 queries; no rustc version or target-cpu flag is given (popcount speed depends on it)
- Measured on library v0.2.0; first-party

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> on 10 million 64-bit codes, `mih-rs` can perform top-k searches 19−94 times faster than linear search when k = 1..100.
>
> — [github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a29…](https://github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a2951b28bf6/README.md)

> - **Machine**: MacBook Pro (2019) of Quad-Core Intel Core i5 @2.4 GHz with 16 GB of RAM.
>
> — [github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a29…](https://github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a2951b28bf6/README.md)

> | MIH (K=1)    |     0.01 |      0.02 |        0.07 |         0.38 |
>
> — [github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a29…](https://github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a2951b28bf6/README.md)

> | MIH (K=100)  |     0.13 |      0.22 |        1.22 |         4.35 |
>
> — [github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a29…](https://github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a2951b28bf6/README.md)

> | LinearSearch |     0.36 |      4.40 |       50.96 |       626.87 |
>
> — [github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a29…](https://github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a2951b28bf6/README.md)

> | MIH (K=1)    |     0.10 |      0.36 |        1.46 |          6.7 |
>
> — [github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a29…](https://github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a2951b28bf6/README.md)

> | MIH (K=100)  |     0.41 |      1.53 |        7.02 |         33.2 |
>
> — [github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a29…](https://github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a2951b28bf6/README.md)

> | LinearSearch |     0.36 |      4.36 |       52.28 |        629.1 |
>
> — [github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a29…](https://github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a2951b28bf6/README.md)

> let mut answers = mih_rs::ls::exhaustive_search(&codes[0..size], qcode);             answers.sort_by_key(|x| x.1);
>
> — [github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a29…](https://github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a2951b28bf6/bench/src/timeperf_topk.rs)

> let mut answers = Vec::<(u32, u32)>::new();
>
> — [github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a29…](https://github.com/kampersanda/mih-rs/blob/298c8465bdc1e6d609ff005824b74a2951b28bf6/src/ls.rs)

</details>
