# MemoCache (fixed-size memoization cache, against HashMap and BTreeMap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [In-memory caches](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Fixed-size no_std memoization cache: lookups beat SipHash HashMap up to about 16-32 entries, then its linear scan loses.

| | |
|---|---|
| **Beats** | std HashMap with its default SipHash hasher, and BTreeMap, holding the same resident keys |
| **Claimed result** | Per lookup, MemoCache vs HashMap vs BTreeMap: size 8 2.0 ns vs 10 ns vs 3.4 ns; 16 3.4 ns vs 10 ns vs 4.7 ns; 64 14 ns vs 10 ns vs 6.9 ns; 128 30 ns vs 10 ns vs 8.5 ns |
| **Workload** | Hit-path lookups with all keys resident, cache sizes 8-128 |
| **Metric** | time per lookup (Criterion) |
| **Hardware** | One x86-64 machine (unspecified) |
| **Last commit** | 2026-07-20 |
| **Platforms** | Any Rust target, including no_std |
| **Install** | cargo add memo-cache |
| **Links** | [repository](https://codeberg.org/krisvanrens/memo-cache-rs) · [documentation](https://docs.rs/memo-cache) · [benchmark](https://codeberg.org/krisvanrens/memo-cache-rs/raw/commit/d7c2001a169348069de82b4b353ee0abf7db458d/README.md) |

## Verdict

For lookups of resident keys, MemoCache took 2.0 ns at 8 entries and 3.4 ns at 16 against a flat 10 ns for HashMap and 3.4-4.7 ns for BTreeMap, so it is fastest up to about 16-32 entries; at 64 and 128 entries its linear scan is slower than both (14 ns and 30 ns vs 10 ns). The README states this crossover itself, and the advantage over HashMap is partly the cost of std's default SipHash, so a map with a faster hasher would narrow it. Its real selling point is bounded memory with LFU eviction rather than raw speed.

**Why tier C:** First-party; the Criterion benchmarks are public, but the machine is described only as one x86-64 test machine and the figures are rounded indicative numbers.

## Use it when

- Memoizing a pure function with a small, bounded working set, including in no_std code

## Skip it when

- Caches of more than about 32 entries, where HashMap and BTreeMap were faster
- Working sets larger than the capacity, where eviction forces recomputation

## How it is fast

Keeps entries in a preallocated array and finds keys by linear scan, which for a handful of entries is cheaper than hashing the key; hot keys drift toward the front.

## What it costs

- Bounded memory and approximate LFU eviction instead of keeping everything

## Problems with the evidence

- Rounded numbers from one unnamed machine
- Baseline HashMap uses the default SipHash hasher

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Indicative numbers from the included benchmarks (per lookup, all keys resident, one x86-64 test machine):
>
> — [codeberg.org/krisvanrens/memo-cache-rs/raw/commit/d7c2001a169348069…](https://codeberg.org/krisvanrens/memo-cache-rs/raw/commit/d7c2001a169348069de82b4b353ee0abf7db458d/README.md)

> | 8          | 2.0 ns      | 10 ns     | 3.4 ns     | | 16         | 3.4 ns      | 10 ns     | 4.7 ns     | | 32         | 6.4 ns      | 10 ns     | 5.8 ns     | | 64         | 14 ns       | 10 ns     | 6.9 ns     | | 128        | 30 ns       | 10 ns     | 8.5 ns     |
>
> — [codeberg.org/krisvanrens/memo-cache-rs/raw/commit/d7c2001a169348069…](https://codeberg.org/krisvanrens/memo-cache-rs/raw/commit/d7c2001a169348069de82b4b353ee0abf7db458d/README.md)

> - Up to roughly 16-32 elements, `MemoCache` lookups are the fastest of the three; beyond that, the linear scan loses to both `HashMap` and `BTreeMap`.
>
> — [codeberg.org/krisvanrens/memo-cache-rs/raw/commit/d7c2001a169348069…](https://codeberg.org/krisvanrens/memo-cache-rs/raw/commit/d7c2001a169348069de82b4b353ee0abf7db458d/README.md)

> let mut cache = HashMap::new();
>
> — [codeberg.org/krisvanrens/memo-cache-rs/raw/commit/d7c2001a169348069…](https://codeberg.org/krisvanrens/memo-cache-rs/raw/commit/d7c2001a169348069de82b4b353ee0abf7db458d/benches/memo_cache.rs)

</details>
