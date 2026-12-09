# fixed-map (enum-keyed Map and Set)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Map and Set keyed by a #[derive(Key)] enum, stored as one slot per variant; lookups ran as fast as an array and 14x faster than hashbrown.

| | |
|---|---|
| **Beats** | hashbrown::HashMap (the table behind std's HashMap, with hashbrown's default hasher) created with with_capacity(N); a plain [Option<Key>; N] array is the target it aims to match |
| **Claimed result** | get: 209.57 ps (fixed, 4 keys) and 211.40 ps (32 keys) vs 2.9168 ns and 2.9428 ns for hashbrown; values: 213.82 ps vs 8.7674 ns at 32 keys; insert with the storage cloned each iteration: 422.47 ps vs 87.233 ns at 4 keys. The plain array was within a few percent of fixed in every row. That is about 14x faster lookups and 41x faster value iteration than hashbrown (derived from page data). |
| **Workload** | Criterion micro-benchmarks on a derived Key enum with 4, 8, 16 or 32 variants: get, insert (cloning the storage in each iteration) and iterating values |
| **Metric** | time per operation (ps/ns, Criterion estimate) |
| **Toolchain** | cargo bench with Criterion (rustc version not stated) |
| **Measured** | 2022-10 |
| **Last commit** | 2026-12-01 |
| **Platforms** | Any Rust target; no_std supported (std and hashbrown are default features); MSRV 1.85 |
| **Install** | cargo add fixed-map |
| **Links** | [repository](https://github.com/udoprog/fixed-map) · [documentation](https://docs.rs/fixed-map) · [benchmark](https://github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a160243ec794/README.md) |

## Verdict

For maps keyed by a small fieldless enum, lookups and value iteration ran at the speed of a plain array and 14x (get) to 41x (values at 32 keys) faster than hashbrown. The insert gap of 100x or more mostly measures cloning, and so allocating, the hashbrown map in every iteration.

**Why tier C:** First-party Criterion output from benchmarks in the repository; no CPU, OS or rustc version given, and the numbers date from 2022.

## Use it when

- Keys are a small, closed enum (states, opcodes, directions) and you want map ergonomics with array speed
- You need a map on no_std without an allocator

## Skip it when

- Keys are open-ended (strings, integers from input) or the enum has many variants that are mostly empty, where an array-sized map wastes memory
- You can just index an array by the enum discriminant yourself and do not need the Map API

## How it is fast

The Key derive macro lays the storage out as one Option<V> slot per enum variant, so get and insert compile to a match on the discriminant: no hashing, no probing and no heap allocation for fieldless keys.

## What it costs

- Memory is proportional to the number of variants, not the number of entries
- Keys must implement the crate's Key trait through its derive macro

## Problems with the evidence

- The README includes hashbrown only for reference; std's HashMap with its default SipHash-1-3 would be slower still, not faster
- Insert rows clone the storage on every iteration, so for hashbrown they include an allocation; the 87 ns vs 0.42 ns gap is mostly that
- 2022 numbers with no hardware or toolchain stated

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> We include benchmarks to ensure that we abide by the expectation that a fixed map or set should perform roughly the same as an array with the same number of elements.
>
> — [github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a1602…](https://github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a160243ec794/README.md)

> * [`hashbrown`] - A high performance hash map. This is only included for   reference.   - Note: Maps are created with `HashMap::with_capacity(N)`. * `array` - A simple `[Option<Key>; N]` array.
>
> — [github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a1602…](https://github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a160243ec794/README.md)

> Note: for all `insert` benchmarks the underlying storage is cloned in each iteration.
>
> — [github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a1602…](https://github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a160243ec794/README.md)

> get/fixed/4             time:   [208.96 ps 209.57 ps 210.17 ps]
>
> — [github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a1602…](https://github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a160243ec794/README.md)

> get/fixed/32            time:   [211.02 ps 211.40 ps 211.79 ps]
>
> — [github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a1602…](https://github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a160243ec794/README.md)

> get/hashbrown/4         time:   [2.9134 ns 2.9168 ns 2.9210 ns]
>
> — [github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a1602…](https://github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a160243ec794/README.md)

> get/hashbrown/32        time:   [2.9387 ns 2.9428 ns 2.9466 ns]
>
> — [github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a1602…](https://github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a160243ec794/README.md)

> insert/fixed/4          time:   [421.82 ps 422.47 ps 423.22 ps]
>
> — [github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a1602…](https://github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a160243ec794/README.md)

> insert/hashbrown/4      time:   [87.002 ns 87.233 ns 87.475 ns]
>
> — [github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a1602…](https://github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a160243ec794/README.md)

> values/fixed/32         time:   [212.71 ps 213.82 ps 215.15 ps]
>
> — [github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a1602…](https://github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a160243ec794/README.md)

> values/hashbrown/32     time:   [8.7221 ns 8.7674 ns 8.8117 ns]
>
> — [github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a1602…](https://github.com/udoprog/fixed-map/blob/5e25c4f39da44b0fcf739be86376a160243ec794/README.md)

</details>
