# small-map (inline SIMD hash map for small maps)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Inline small hash map with a SIMD fingerprint probe; 5x faster than an FxHash HashMap at 4 entries and about level from 32, with larger wins over std HashMap mostly due to FxHash.

| | |
|---|---|
| **Beats** | std HashMap with its default RandomState (SipHash-1-3); also HashMap with rustc-hash's FxHash, hashbrown, BTreeMap, micromap, litemap and tinymap |
| **Claimed result** | Insert n u8 keys then get each, ns, for n = 4, 8, 16, 32, 64, 96, 128: small-map (FxHash) 12.1, 30.43, 93.51, 178.11, 340.9, 509.67, 652.58; FxHashMap 60.28, 107.08, 142.33, 188.8, 339.17, 504.71, 632.27; std HashMap 89.84, 176.52, 328.57, 644.75, 1274.57, 1965.68, 2551.81; hashbrown (RandomState) 72.07, 137.2, 253.01, 485.81, 959.14; micromap 8.73, 24.99, 95.65, 354.12, 1545.18; BTreeMap 27.17, 63.19, 179.84. Against std HashMap small-map is 7.4x, 5.8x, 3.5x, 3.6x, 3.7x and 3.9x faster at 4, 8, 16, 32, 64 and 128; against FxHashMap 5.0x, 3.5x, 1.5x, 1.06x, 0.99x and 0.97x (derived from page data). |
| **Workload** | Criterion bench: create a map with capacity n, insert keys 0..n with equal values, then get every key; u8 keys and values; inline capacity N equals n up to 16 and is 20 above that, so larger maps spill to the heap |
| **Metric** | time |
| **Hardware** | AMD Ryzen 9 7950X |
| **Toolchain** | RUSTFLAGS="-C target-cpu=native"; rustc version not stated |
| **Measured** | 2025-12 |
| **Last commit** | 2026-11-30 |
| **Platforms** | Any Rust target; SSE2 on x86-64 and NEON on aarch64 for the SIMD probe; no_std support |
| **Install** | cargo add small-map |
| **Links** | [repository](https://github.com/ihciah/small-map) · [documentation](https://docs.rs/small-map) · [benchmark](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md) |

## Verdict

Inserting then looking up n u8 keys took 12.1 ns at n=4 against 89.84 ns for std HashMap (7.4x) and 178.11 vs 644.75 ns at n=32 (3.6x). But small-map uses FxHash, and against a std HashMap with the same FxHash it is 5.0x faster at 4 entries, 1.5x at 16 and level from 32 up; most of the large-n gap to std is the hasher. micromap was faster at 4 and 8 entries.

**Why tier C:** First-party criterion benches in the repository run with target-cpu=native on a named CPU, but results are only in chart URLs, the workload is one insert-then-get loop of u8 keys, and no rustc version is given.

## Use it when

- Many short-lived maps with up to about 16 small keys (numbers, short strings), where allocation and hashing dominate
- You already accept a non-DoS-resistant hasher such as FxHash for these maps

## Skip it when

- Maps with more than a few dozen entries: it matched an FxHash HashMap from 32 entries up
- Keys can be chosen by an attacker; the inline hasher defaults to rapidhash, fxhash or ahash rather than SipHash
- Maps are moved or passed by value often, since the struct grows with N times the key and value size

## How it is fast

Up to N entries live inline in the struct, so there is no heap allocation; below the SIMD width it compares keys linearly without hashing, and above it compares a 16-byte (8 on aarch64) group of 1-byte hash fingerprints in one instruction, as hashbrown does. Past N it moves the data into a hashbrown map.

## What it costs

- Struct size grows with N * (1 + size of K + size of V)
- Fast, non-DoS-resistant inline hashers by default

## Problems with the evidence

- Numbers are only in quickchart.io chart URLs in the README
- The std HashMap and hashbrown baselines use SipHash (RandomState) while small-map uses FxHash; the same-hasher comparison is FxHashMap
- One workload with u8 keys and values on one CPU

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> %22labels%22%3A%5B4%2C8%2C16%2C32%2C64%2C96%2C128%5D
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md)

> %22label%22%3A%22small-map%20%28FxHash%29%22%2C%22data%22%3A%5B12.1%2C30.43%2C93.51%2C178.11%2C340.9%2C509.67%2C652.58%5D
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md)

> %22label%22%3A%22FxHashMap%22%2C%22data%22%3A%5B60.28%2C107.08%2C142.33%2C188.8%2C339.17%2C504.71%2C632.27%5D
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md)

> %22label%22%3A%22micromap%22%2C%22data%22%3A%5B8.73%2C24.99%2C95.65%2C354.12%2C1545.18%2C3439.17%2C5269.52%5D
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md)

> %22label%22%3A%22hashbrown%22%2C%22data%22%3A%5B72.07%2C137.2%2C253.01%2C485.81%2C959.14%2C1487.69%2C1934.55%5D
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md)

> %22label%22%3A%22std%20HashMap%22%2C%22data%22%3A%5B89.84%2C176.52%2C328.57%2C644.75%2C1274.57%2C1965.68%2C2551.81%5D
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md)

> %22label%22%3A%22BTreeMap%22%2C%22data%22%3A%5B27.17%2C63.19%2C179.84%2C417.64%2C1032.9%2C1746.43%2C2459.97%5D
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md)

> > The lower the time(ns), the better the performance. You can find the benchmark source code in the `benches` folder. > > Benchmark with u8 key/value on AMD Ryzen 9 7950X.
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/README.md)

> RUSTFLAGS="-C target-cpu=native" cargo bench --bench simple
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/benches/README.md)

>         for i in 0..$n {             $map.insert(i, i);         }         for i in 0..$n {             black_box($map.get(&i));         }
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/benches/simple.rs)

> bench_size!(big_group, 32, 20);
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/benches/simple.rs)

> std::collections::HashMap::<_, _, std::collections::hash_map::RandomState>::with_capacity(
>
> — [github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe9…](https://github.com/ihciah/small-map/blob/a3111209fa82b7a7c070b4d706d8e8cfe99c55cd/benches/simple.rs)

</details>
