# compact-dict

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (nightly, portable_simd)` · `MIT` · 🟢 active

> An append-only, linear-probing string-key dictionary that beats hashbrown 1.5x-1.8x at 500k-1M keys but loses at other sizes and on random gets and misses.

| | |
|---|---|
| **Beats** | hashbrown 0.14 (with its default AHash) and std HashMap (SipHash), string keys, both pre-sized with with_capacity |
| **Claimed result** | Init+insert+query vs hashbrown: 500k keys 0.06847 s vs 0.10188 s (~1.5x), 1M 0.13251 s vs 0.24084 s (~1.8x), 50M 13.56649 s vs 19.67217 s (~45% faster), but 10M 2.23751 s vs 1.92807 s (hashbrown ~16% faster). Read-heavy 1M: 0.324 s vs 0.629 s (~1.9x). Losses: 10k random gets ~143 µs vs ~74 µs, and all-miss lookups 0.021 s vs 0.011 s (hashbrown ~1.9x faster) |
| **Workload** | String keys inserted and then queried and mutated (workload_bench) at sizes from 1k to 50M; Criterion lookup of 10k random gets (dict_bench); and 1M-element scenarios for 90% reads, ~85% load factor and 100% misses (diverse_bench). |
| **Metric** | time |
| **Toolchain** | Nightly Rust with RUSTFLAGS="-C target-cpu=native", bench profile opt-level 3, LTO, codegen-units 1 |
| **Measured** | 2026-03 |
| **Last commit** | 2026-03-11 |
| **Platforms** | Any target nightly Rust supports |
| **Install** | cargo add compact-dict (requires a nightly toolchain) |
| **Links** | [repository](https://github.com/gustawdaniel/compact-dict) · [documentation](https://docs.rs/compact-dict) · [benchmark](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/README.md) |

## Verdict

The README's own tables show a bimodal result: compact-dict is about 1.5x-1.8x faster than hashbrown between 500k and 1M string keys and 45% faster at 50M, but ties at 1k-10k, loses by about 12-16% at 50k, 5M and 10M, and is about 2x slower for pure random lookups and for misses. It is also append-only (no deletion) and needs nightly Rust, so it is not a general replacement for the default map.

**Why tier C:** First-party; the benchmark code and the release/bench profiles (LTO, codegen-units 1, target-cpu=native) are in the repository, but no hardware, rustc nightly version or repeat counts are stated, and the workload benches are single Instant-timed runs.

## Use it when

- Build-once, read-many string-keyed tables of roughly 100k to 1M entries, with deletions not needed
- You can use nightly Rust and want an rkyv-archivable dictionary for zero-copy reads

## Skip it when

- You need remove() or frequent mutation of the key set
- Many lookups miss: linear probing is about 2x slower than hashbrown there
- Stable Rust is required

## How it is fast

All keys and values live in one contiguous allocation probed linearly with an AHash- or Fx-derived string hash, so successful lookups in a mid-sized table walk adjacent memory the hardware prefetcher already has. There is no deletion path, so lookups never step over tombstones.

## What it costs

- Append-only: no deletion
- Nightly-only because of std::simd
- Sensitive to load factor: the README recommends staying below 0.7 to avoid primary clustering
- Heavy use of unsafe raw-pointer code

## Problems with the evidence

- No hardware, OS or nightly version stated; the workload numbers are single timed runs
- The 'pointer chasing' story in the README does not describe hashbrown, which is also an open-addressing table in one allocation; the measured differences come from probing scheme, hasher and layout
- The headline 'compact_dict_fx' vs std_hashmap comparison also changes the hasher (Fx vs SipHash), which accounts for part of the gap
- Results swing between winner and loser across sizes (1k tie, 50k loss, 1M win, 10M loss, 50M win), so the size of your own table decides

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> | **500k** | ~12.5 MB | 0.06847 s | 0.10188 s | 0.10495 s | **compact-dict (~1.5x faster)**
>
> — [github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba1…](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/README.md)

> | **1M** | ~25 MB | 0.13251 s | 0.24084 s | 0.24170 s | **compact-dict (~1.8x faster)**
>
> — [github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba1…](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/README.md)

> | **10M** | ~250 MB | 2.23751 s | 1.92807 s | 3.17355 s | **hashbrown (~16% faster)** |
>
> — [github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba1…](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/README.md)

> | **50M** | ~1.25 GB | 13.56649 s | 19.67217 s | 27.40097 s | **compact-dict (~45% faster)**
>
> — [github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba1…](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/README.md)

> | **50k** | ~1.25 MB | 0.00332 s | 0.00294 s | 0.00387 s | **hashbrown (~12% faster)** |
>
> — [github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba1…](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/README.md)

> | **Read-Heavy Workload (90% Reads)** | 0.324 s | 0.629 s | **compact-dict (~1.9x faster)**
>
> — [github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba1…](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/README.md)

> | **Unsuccessful Lookups (100% Misses)**| 0.021 s | 0.011 s | **hashbrown (~1.9x faster)** |
>
> — [github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba1…](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/README.md)

> compact_dict: ~143 µs
>
> — [github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba1…](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/README.md)

> hashbrown: ~74 µs
>
> — [github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba1…](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/README.md)

> Currently, `compact-dict` is optimized for **Append-Only** or **Static** workloads.
>
> — [github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba1…](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/README.md)

> - **Rust Nightly**: The crate strictly uses `#![feature(portable_simd)]` and relies on the `std::simd` features, meaning you must compile it with the nightly Rust toolchain.
>
> — [github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba1…](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/README.md)

> let mut dic = BrownHashMap::with_capacity(n);
>
> — [github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba1…](https://github.com/gustawdaniel/compact-dict/blob/2c75618be97f19c13c2736ba14abe7c33a504962/benches/workload_bench.rs)

</details>
