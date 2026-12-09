# thincollections (ThinMap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Open-addressing maps for small keys, claimed 2x to 5x faster than std HashMap in 2018 charts measured against std's pre-hashbrown implementation.

| | |
|---|---|
| **Beats** | std::collections::HashMap as of rustc 1.30 (the Robin Hood table with SipHash, before std switched to hashbrown in Rust 1.36) |
| **Claimed result** | README: ThinMap can be 2x to 5x faster than std::collections::HashMap; per-size insert and get results for (i32, u32) and (i64, u64) keys are charts only |
| **Workload** | Inserting N random keys into a map created with new(), and getting them back in shuffled order, for (i32, u32) and (i64, u64) pairs over a log-scale range of N; also both maps with the same trivial pass-through hasher, and an 'attack' pattern of 1.5 million shifted sequential keys. |
| **Metric** | throughput (million operations per second) |
| **Hardware** | Intel i7-7700K, 16 GB RAM |
| **OS** | Windows 10 |
| **Toolchain** | Rust nightly around rustc 1.30, no special flags |
| **Measured** | 2018 |
| **Last commit** | 2023-04-26 |
| **Platforms** | Anywhere Rust builds (MSRV 1.28) |
| **Install** | cargo add thincollections |
| **Links** | [repository](https://github.com/mohrezaei/thincollections) · [documentation](https://docs.rs/thincollections) · [benchmark](https://github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb08987c870ae58546087/benchmarks/map-results.md) |

## Verdict

The '2x to 5x faster than HashMap' figure comes from charts measured in 2018 on Windows against the pre-hashbrown std HashMap, which Rust 1.36 replaced with the SwissTable-based hashbrown; it was never re-run against the current std map, the numbers exist only as charts and a UTF-16 raw dump, and the crate has been idle since 2023.

**Why tier D:** First-party results published only as PNG charts (and a raw UTF-16 log); hardware and compiler are stated but no figures appear in text.

## Use it when

- Maps keyed by small integers where you have measured ThinMap against today's std HashMap (hashbrown) and a fast hasher such as foldhash or FxHash

## Skip it when

- General-purpose maps: std HashMap has been hashbrown since Rust 1.36, which the published charts do not include
- You need a maintained crate

## How it is fast

Keys implement ThinSentinel, so an empty slot is marked by a reserved key value rather than stored metadata, and unlike the old std table ThinMap does not store each entry's 64-bit hash, which shrinks the table for small (K, V) pairs. An adaptive, non-linear, cache-line-aware probe sequence lets it use a simpler hash, and inserts and removes never move other elements.

## What it costs

- Keys need a reserved sentinel value (ThinMap is for 'thin' key types)
- Smaller ecosystem and API than std's map

## Problems with the evidence

- Baseline is the std HashMap of rustc 1.30, replaced by hashbrown in Rust 1.36
- Results are charts only; the raw results file is UTF-16 and unreadable as text
- Measured on Windows 10 with the default SipHash hasher on the std side, so part of the gap is the hasher; with the same trivial hasher the README says the lead is smaller
- No commits since April 2023

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> `ThinMap` can be 2x to 5x faster than `std::collections::HashMap`.
>
> — [github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb0898…](https://github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb08987c870ae58546087/README.md)

> The following results were executed on an Intel i7-7700K with 16GB RAM, under Windows 10 with Rust nightly (around rustc 1.30).
>
> — [github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb0898…](https://github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb08987c870ae58546087/benchmarks/map-results.md)

> No special compiler flags were used (to be fair to the `std` impl).
>
> — [github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb0898…](https://github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb08987c870ae58546087/benchmarks/map-results.md)

> ## 32 bit x 32 bit Insert `(K,V) = (i32, u32)`
>
> — [github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb0898…](https://github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb08987c870ae58546087/benchmarks/map-results.md)

> We generate a random vector and insert N values into the map. N is the X axis in the graph. The Y axis is million operations per second.
>
> — [github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb0898…](https://github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb08987c870ae58546087/benchmarks/map-results.md)

> Here, we use the same trivial (pass-through) hasher for both maps. `ThinMap` maintains a smaller, but significant lead.
>
> — [github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb0898…](https://github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb08987c870ae58546087/benchmarks/map-results.md)

> For this benchmark, we're using 1.5 millions elements and measuring insert time.
>
> — [github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb0898…](https://github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb08987c870ae58546087/benchmarks/map-results.md)

> The minimum supported Rust version is 1.28 due to use of allocator api and NonZero*.
>
> — [github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb0898…](https://github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb08987c870ae58546087/README.md)

> //! It uses less memory because it doesn't store the hash value //! (64bit x load factor per entry) for every entry //! in the map. It's also faster for several reasons:
>
> — [github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb0898…](https://github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb08987c870ae58546087/src/thin_map.rs)

> /// Keys must implement `ThinSentinel`, which is already implemented for all primitives.
>
> — [github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb0898…](https://github.com/mohrezaei/thincollections/blob/345384c1ab0636fa3ceeb08987c870ae58546087/src/thin_map.rs)

</details>
