# signvec (Vec with sign-indexed lookups)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Vec that tracks positive and negative indices: O(1) sign counts and samples, 679-1106x over re-scanning a Vec.

| | |
|---|---|
| **Beats** | A plain Vec<T>, filtering by sign with iterators on each query |
| **Claimed result** | 1,000-element vector: count 225.74 ps vs Vec 153.38 ns (~679x faster); indices 86.42 ns vs 1.11 µs (~12.8x); values 579.37 ns vs 1.13 µs (~1.95x); random 857.86 ps vs 950.84 ns (~1106x); SignVec set 1.3922 ns (no Vec figure) |
| **Workload** | Counting, listing and randomly sampling the positive or negative elements of a 1,000-element i32 vector |
| **Metric** | time per operation (Criterion) |
| **Hardware** | AMD Ryzen 5 5600G, 58.8 GiB RAM |
| **OS** | Guix System (64-bit) |
| **Last commit** | 2025-06-11 |
| **Platforms** | Any Rust target |
| **Install** | cargo add signvec |
| **Links** | [repository](https://github.com/b-vitamins/signvec) · [documentation](https://docs.rs/signvec) · [benchmark](https://github.com/b-vitamins/signvec/blob/9e083412d77c13f42076c30f0c51461d6abee3c8/README.md) |

## Verdict

The 679x and 1106x compare SignVec's maintained index sets (O(1) count and random pick) with a Vec that is re-scanned on every call; the Vec 'random' baseline even collects all matching values into a new Vec before picking one. The speedups are real for read-heavy sign queries, but they are bought on every write (set costs 1.39 ns, with no Vec figure given), and for 'values', which still walks the elements, the gain is 1.95x.

**Why tier C:** First-party Criterion benchmarks with the CPU and OS stated and the bench code public; no rustc version or flags.

## Use it when

- Monte Carlo or simulation loops that repeatedly sample or count elements by sign

## Skip it when

- Write-heavy vectors or rare sign queries: every write updates the index sets
- Memory-constrained code: two extra index sets per vector

## How it is fast

Keeps two fastset index sets (positive and negative positions) updated on every write, so counts, index lists and uniform random picks by sign need no scan.

## What it costs

- Extra memory and work on every mutation

## Problems with the evidence

- Vec baselines rebuild a filtered Vec per call
- No benchmark of write cost against Vec

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | `count`[^1] | 225.74 ps | 153.38 ns | ~679x faster | | `indices`[^2] | 86.42 ns | 1.11 µs | ~12.8x faster | | `values`[^3] | 579.37 ns | 1.13 µs | ~1.95x faster | | `random`[^4] | 857.86 ps | 950.84 ns | ~1106x faster |
>
> — [github.com/b-vitamins/signvec/blob/9e083412d77c13f42076c30f0c51461d…](https://github.com/b-vitamins/signvec/blob/9e083412d77c13f42076c30f0c51461d6abee3c8/README.md)

> | `set` | 1.3922 ns | - | - |
>
> — [github.com/b-vitamins/signvec/blob/9e083412d77c13f42076c30f0c51461d…](https://github.com/b-vitamins/signvec/blob/9e083412d77c13f42076c30f0c51461d6abee3c8/README.md)

> - Processor: AMD Ryzen™ 5 5600G with Radeon™ Graphics x 12 - Memory: 58.8 GiB - Operating System: Guix System
>
> — [github.com/b-vitamins/signvec/blob/9e083412d77c13f42076c30f0c51461d…](https://github.com/b-vitamins/signvec/blob/9e083412d77c13f42076c30f0c51461d6abee3c8/README.md)

> // For Vec, we simulate a similar 'random' operation                     let filtered_values: Vec<i32> = vec                         .iter()                         .cloned()                         .filter(|&x| (op == Sign::Plus && x > 0) || (op == Sign::Minus && x < 0))                         .collect();
>
> — [github.com/b-vitamins/signvec/blob/9e083412d77c13f42076c30f0c51461d…](https://github.com/b-vitamins/signvec/blob/9e083412d77c13f42076c30f0c51461d6abee3c8/bench/signvec.rs)

> let data: Vec<i32> = (0..1000)
>
> — [github.com/b-vitamins/signvec/blob/9e083412d77c13f42076c30f0c51461d…](https://github.com/b-vitamins/signvec/blob/9e083412d77c13f42076c30f0c51461d6abee3c8/bench/signvec.rs)

</details>
