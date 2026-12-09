# zipora

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · No open-source license · `Rust` · 🟢 active

> Search-engine data-structure toolkit (hash maps, tries, succinct structures, codecs) with a 1.4x faster u64 HashMap than std; faster or tied in 61% of its comparisons.

| | |
|---|---|
| **Beats** | std::collections::HashMap and hashbrown for its hash map; sucds, vers-vecs, qp-trie, radix_trie, memchr, stream-vbyte and tantivy for its other components |
| **Claimed result** | ZiporaHashMap<u64, u64>::get 65.29 ns vs std HashMap 90.87 ns (1.39x); [u8; 16] keys 77.26 ns vs hashbrown/ahash 185.60 ns (2.40x); CsppTrie contains 164.35 ns vs radix_trie 1010.63 ns (6.15x); simd_strstr 650.78 ns vs memchr::memmem 1665.31 ns (2.56x) but simd_strchr 0.98x of memchr; top-10 search 20,450.1 QPS vs tantivy 12,040.0 (1.70x). Faster or tied on 120/197 comparisons (60.9%) |
| **Workload** | Microbenchmarks per component family (hash maps and tries at 1M keys, rank/select on 1 Gbit, Elias-Fano, entropy coders, integer codecs, radix sort, string search) plus an end-to-end top-10 search over 100k documents |
| **Metric** | time per operation; queries per second |
| **Hardware** | AMD EPYC 7B13, 64 logical cores, pinned to one core |
| **OS** | Linux (THP disabled) |
| **Toolchain** | rustc 1.100.1 (2026-11-25), LLVM 23.1.5; -C target-cpu=haswell -C target-feature=+bmi2,+avx2,+popcnt -C codegen-units=1 -C llvm-args=-align-loops=32 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Linux x86_64 (primary) and aarch64; macOS best-effort; Windows not supported |
| **Install** | cargo add zipora (non-commercial licence) |
| **Links** | [repository](https://github.com/infinilabs/zipora) · [documentation](https://docs.rs/zipora) · [benchmark](https://github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938b51b3d7/README.md) |

## Verdict

The headline rows hold in the project's own generated table: ZiporaHashMap<u64, u64> gets at 65.29 ns vs std HashMap's 90.87 ns (1.39x) at 1M keys, and its search stack serves 20,450 QPS vs tantivy's 12,040. But by the README's own count Zipora is faster or tied in only 120 of 197 head-to-head comparisons (60.9%), and it ties memchr on strchr.

**Why tier A:** The README table is generated from benchmark JSON in the repository, with the host CPU, rustc version and full RUSTFLAGS stated; first-party, and tuned with target-cpu=haswell and loop-alignment flags.

## Use it when

- You are building a search engine or index and want succinct structures, tries and codecs from one library, for non-commercial use
- Your hot path is u64 or short-byte-key hash lookups at millions of keys on x86

## Skip it when

- You need it commercially: the Bindiego License prohibits commercial use without separate permission
- You are on Windows, which it does not support
- You only need byte search: it ties memchr::memchr

## How it is fast

A SwissTable-style map with 16-way SSE2 group probing, double-array and compressed Patricia tries, and AVX2/BMI2 kernels for rank/select, entropy decoding and string search, all tuned for one Haswell-or-newer x86 target.

## What it costs

- Non-commercial source-available licence (Bindiego License 1.0), not open source
- Large dependency set by default (tokio, zstd, serde, bincode)

## Problems with the evidence

- First-party, measured on one host with tuned RUSTFLAGS (target-cpu=haswell, align-loops) that ordinary builds won't use
- By its own count it leads in only 80 of 197 comparisons and is faster or tied in 120

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Measured on reference host `bindiego` (AMD EPYC 7B13, 64 logical cores, pinned core 23, `rustc 1.100.1 (20ddd0171 2026-11-25), LLVM 23.1.5`, `THP-off` via `PR_SET_THP_DISABLE`, `-C target-cpu=haswell -C target-feature=+bmi2,+avx2,+popcnt -C codegen-units=1 -C llvm-args=-align-loops=32`).
>
> — [github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938…](https://github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938b51b3d7/README.md)

> Zipora is **`LEADING` on 80/197** (primary within `-3.0%` and secondary space `<= +10.0%`) and **faster or tied on primary on 120/197 (60.9%)**.
>
> — [github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938…](https://github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938b51b3d7/README.md)

> | Hash Maps (`1M` keys) | `ZiporaHashMap<[u8; 16], u64>::get` | `77.26 ns/op` | `52.43 B/entry` | `hashbrown::HashMap` (`ahash`) | `185.60 ns/op` | **`2.40x`** |
>
> — [github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938…](https://github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938b51b3d7/README.md)

> | Hash Maps (`1M` keys) | `ZiporaHashMap<u64, u64>::get` | `65.29 ns/op` | `35.65 B/entry` | `std::collections::HashMap` | `90.87 ns/op` | **`1.39x`** |
>
> — [github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938…](https://github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938b51b3d7/README.md)

> | Tries (`1M` keys) | `CsppTrie::contains` (shared prefix) | `164.35 ns/op` | `9.60 B/key` | `radix_trie::Trie` | `1010.63 ns/op` | **`6.15x`** |
>
> — [github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938…](https://github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938b51b3d7/README.md)

> | String Search (`64 KiB`) | `simd_strchr` (128B AVX2) | `646.48 ns/call` | `0 B aux` | `memchr::memchr` | `635.94 ns/call` | **`0.98x`** |
>
> — [github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938…](https://github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938b51b3d7/README.md)

> | String Search (`64 KiB`) | `simd_strstr` (128B AVX2) | `650.78 ns/call` | `0 B aux` | `memchr::memmem` | `1665.31 ns/call` | **`2.56x`** |
>
> — [github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938…](https://github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938b51b3d7/README.md)

> | Systemic Search (`100k` docs) | `Zipora BMW` top-10 (`p50 = 20.85 us`) | `20,450.1 QPS` | `1.221 B/posting` (postings) | `tantivy` v0.26.2 (`p50 = 54.40 us`) | `12,040.0 QPS` | **`1.70x`** (`2.34x` vs uncompressed) |
>
> — [github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938…](https://github.com/infinilabs/zipora/blob/82cb1e778b0d2df97fc8e9a3e25664938b51b3d7/README.md)

</details>
