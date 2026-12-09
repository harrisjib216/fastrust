# pgm-extra (PGM learned index)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Sorting and searching](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> PGM learned index with BTreeSet/BTreeMap-like wrappers; 1.3x to 1.7x faster lookups than BTreeSet with a third of the memory, but about 2x slower than binary search on the same sorted keys.

| | |
|---|---|
| **Beats** | std BTreeSet, and slice::binary_search on a sorted Vec |
| **Claimed result** | README claim: "speedup of 2-4x over binary search on large datasets". README table (10K queries over 1M random u64 keys): HashMap 68.2 µs, Binary Search 266.8 µs, PGM (ε=256) 489.5 µs, PGM (ε=64) 520.3 µs, PGM (ε=16) 656.6 µs, BTreeSet 851.6 µs. PGM is 1.7x, 1.6x and 1.3x faster than BTreeSet; range queries 120.5 vs 174.3 µs (1.4x faster) and binary search + scan 129.9 µs. PGM vs binary search: 1.8x to 2.5x slower (derived from page data) |
| **Workload** | 10,000 point lookups (and 1,000 range queries scanning 100 elements) over 1M random u64 keys |
| **Metric** | time per batch |
| **Hardware** | Apple M1 Pro |
| **Toolchain** | just bench (Criterion); rustc version not stated |
| **Last commit** | 2026-07-28 |
| **Platforms** | Any Rust target; no_std supported; edition 2024 |
| **Install** | cargo add pgm-extra |
| **Links** | [repository](https://github.com/itsfoxstudio/pgm-extra-rs) · [documentation](https://docs.rs/pgm-extra) · [benchmark](https://github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf6296a04d0d8ac7aec0/README.md) |

## Verdict

The README's own table has PGM 1.3x to 1.7x faster than BTreeSet for point lookups and about 3x smaller, but plain binary search on the sorted keys was 266.8 µs against PGM's 489.5 to 656.6 µs, so the "speedup of 2-4x over binary search" stated in the same README is contradicted: PGM was 1.8x to 2.5x slower than binary search.

**Why tier A:** First-party; the Criterion benchmark (benches/pgm_bench.rs, run with just bench) is public and the CPU (Apple M1 Pro) and dataset are stated; no rustc version.

## Use it when

- You need an ordered set or map of integer keys that is mostly read-only, and BTreeSet's memory use (26 bytes per key here) is a problem
- You want range scans over sorted integers with a compact index

## Skip it when

- You can keep the keys in a sorted Vec and call binary_search, which was about twice as fast in the same benchmark
- Your data changes often: the README recommends read-only use because mutations rebuild the index
- You only need membership tests, where HashMap was 7x faster than PGM

## How it is fast

Fits piecewise linear models to the sorted keys so a lookup predicts a position and searches only a window of ε entries, instead of walking B-tree nodes; the index itself is small, so it stays in cache.

## What it costs

- Integer keys only
- Inserts and deletes trigger a rebuild in the dynamic variant

## Problems with the evidence

- The README's "Expected outcome" line (2-4x over binary search) is not what its own table shows
- One dataset of uniformly random keys; learned indexes do best on smooth key distributions and worse on clustered ones
- No OS or rustc version given; no date on the results

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> - **Expected outcome**: speedup of 2-4x over binary search on large datasets
>
> — [github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf629…](https://github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf6296a04d0d8ac7aec0/README.md)

> Benchmarks run on Apple M1 Pro. Dataset: 1M random u64 keys.
>
> — [github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf629…](https://github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf6296a04d0d8ac7aec0/README.md)

> #### Query Performance (10K queries, 1M keys)
>
> — [github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf629…](https://github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf6296a04d0d8ac7aec0/README.md)

> | HashMap | 68.2 | 146.6 M/s | 12.5x faster | | Binary Search | 266.8 | 37.5 M/s | 3.2x faster | | **PGM (ε=256)** | **489.5** | **20.4 M/s** | **1.7x faster** | | **PGM (ε=64)** | **520.3** | **19.2 M/s** | **1.6x faster** | | **PGM (ε=16)** | **656.6** | **15.2 M/s** | **1.3x faster** | | BTreeSet | 851.6 | 11.7 M/s | baseline |
>
> — [github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf629…](https://github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf6296a04d0d8ac7aec0/README.md)

> | **PGM + scan** | **120.5** | **1.4x faster** | | Binary Search + scan | 129.9 | 1.3x faster | | BTreeSet range | 174.3 | baseline |
>
> — [github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf629…](https://github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf6296a04d0d8ac7aec0/README.md)

> | BTreeSet | 25.0 MB | 26.18 | baseline |
>
> — [github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf629…](https://github.com/itsfoxstudio/pgm-extra-rs/blob/22c29bcbc6fecc4f45bcbf6296a04d0d8ac7aec0/README.md)

</details>
