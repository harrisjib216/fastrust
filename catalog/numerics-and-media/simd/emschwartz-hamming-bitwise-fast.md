# hamming-bitwise-fast (Hamming distance between bit vectors)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Auto-vectorised Hamming distance for binary embeddings; 4.6x faster than a plain u64 loop on 128-byte vectors on Zen 5 and ahead of simsimd and triple_accel when the size is a compile-time constant.

| | |
|---|---|
| **Beats** | A plain u64-chunk XOR and count_ones loop left to LLVM (the crate's own v1), plus the hamming, hamming_rs, simsimd and triple_accel crates |
| **Claimed result** | Single call at 64 / 128 / 256 bytes. Zen 5 (EPYC 9845): array::distance 1.8ns / 2.0ns / 2.8ns, slice::distance 2.7ns / 2.8ns / 3.6ns, triple_accel 2.7ns / 3.3ns / 4.7ns, simsimd 3.2ns / 3.6ns / 4.7ns, v1 4.3ns / 9.2ns / 18.2ns, hamming_rs 4.3ns / 8.4ns / 18.4ns, hamming 48ns / 96ns / 28ns. Zen 3 (EPYC 7713, AVX2): array::distance 4.3ns / 6.8ns / 11.5ns, triple_accel 5.4ns / 6.5ns / 10.7ns, v1 5.9ns / 12.7ns / 23.2ns, slice::distance 6.6ns / 9.8ns / 13.1ns, hamming 63ns / 123ns / 46ns. Apple M2 Max: array::distance 1.2ns / 2.4ns / 4.3ns, v1 1.5ns / 3.3ns / 6.1ns, hamming 3.9ns / 5.4ns / 19.3ns. Batch of 1000 comparisons on Zen 5: array::batch 414ns / 814ns / 1.7µs, triple_accel 4.0µs / 4.7µs / 6.5µs, simsimd 5.1µs / 5.7µs / 7.5µs, slice::batch 5.2µs / 6.3µs / 7.7µs, v1 9.7µs / 10.8µs / 20.6µs. LTO alone: array::distance 6.1ns to 2.0ns (3.1x); slice::batch 2.3µs to 6.3µs (2.7x slower). |
| **Workload** | Hamming distance between two random byte vectors of 64, 128 or 256 bytes (fresh inputs per batch via iter_batched_ref), and one source against 1,000 targets |
| **Metric** | latency per comparison or per batch |
| **Hardware** | AMD EPYC 9845 (Zen 5, AVX-512 VPOPCNTDQ) and AMD EPYC 7713 (Zen 3, AVX2) dedicated-CPU cloud instances; Apple M2 Max |
| **Toolchain** | criterion 0.8, bench profile with lto = true, multiversion runtime dispatch on x86; rustc not stated |
| **Measured** | 2026-05 |
| **Last commit** | 2026-05-20 |
| **Platforms** | Any Rust target; runtime AVX-512/AVX2/SSE4.2 dispatch on x86 via multiversion |
| **Install** | cargo add hamming-bitwise-fast (and set lto = true in the release profile) |
| **Links** | [repository](https://github.com/emschwartz/hamming-bitwise-fast) · [documentation](https://docs.rs/hamming-bitwise-fast) · [benchmark](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md) |

## Verdict

The fixed-size array functions beat the scalar u64 loop and every competitor nearly everywhere: on Zen 5 with AVX-512 VPOPCNTDQ, array::distance took 2.0 ns on 128-byte vectors against 9.2 ns for the plain loop (4.6x) and 96 ns for the hamming crate, and array::batch did 1,000 comparisons in 814 ns against 4.7 µs for the best competitor. The README is candid about the exceptions: on AVX2-only Zen 3, slice::distance trails triple_accel and even the plain loop at 64 bytes, and with LTO slice::batch on Zen 5 is slower than simsimd and triple_accel.

**Why tier C:** First-party criterion harness in the repository with the CPUs (Apple M2 Max, AMD EPYC 9845 and 7713 cloud instances) and LTO setting stated, but no rustc version or OS; the author notes 5-15% host-to-host variance on cloud VMs.

## Use it when

- Comparing fixed-size binary embeddings or perceptual hashes (for example 1024-bit vectors as [u8; 128]), one-to-one or one-to-many
- You can enable full LTO in the release profile

## Skip it when

- Vector sizes are only known at runtime on AVX2-only CPUs: slice::distance trailed triple_accel and hamming_rs there at some sizes
- Your hot path is slice::batch under LTO, which the README measured 2.7x slower than without LTO

## How it is fast

It writes the XOR-and-popcount loop over u64 words so LLVM can widen it into vector popcounts (VPOPCNTDQ on AVX-512, NEON CNT on ARM), compiles several x86 versions with multiversion and picks one by CPUID at runtime, and offers const-generic array versions where the length is known, so the loop fully unrolls.

## What it costs

- Best results depend on full LTO, which lengthens builds and, per the README, hurts slice::batch
- Runtime dispatch adds multiversion as a dependency and some code size

## Problems with the evidence

- First-party; competitors were run with default settings on the same harness
- Sub-nanosecond to few-nanosecond timings on cloud VMs; the README warns of 5-15% variance between hosts
- The hamming crate's 256-byte cells hit an alignment-dependent fast path, as the README notes

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> | Function            | 64 bytes  | 128 bytes | 256 bytes |
>
> — [github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dc…](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> | **array::distance** | **1.8ns**  | **2.0ns**  | **2.8ns**  | | **slice::distance** | **2.7ns**  | **2.8ns**  | **3.6ns**  | | triple_accel        | 2.7ns      | 3.3ns      | 4.7ns      | | simsimd             | 3.2ns      | 3.6ns      | 4.7ns      | | v1 (baseline)       | 4.3ns      | 9.2ns      | 18.2ns     | | hamming_rs          | 4.3ns      | 8.4ns      | 18.4ns     | | hamming             …
>
> — [github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dc…](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> | **array::distance** | **4.3ns**  | **6.8ns**  | **11.5ns** | | triple_accel        | 5.4ns      | 6.5ns²     | 10.7ns²    | | hamming_rs          | 5.7ns      | 11.1ns     | 24.8ns     | | v1 (baseline)       | 5.9ns      | 12.7ns     | 23.2ns     | | **slice::distance** | **6.6ns**  | **9.8ns**  | **13.1ns** | | simsimd             | 10.2ns     | 14.7ns     | 26.0ns     | | hamming             …
>
> — [github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dc…](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> | **array::distance** | **1.2ns** | **2.4ns** | **4.3ns** | | **slice::distance** | **1.2ns** | **2.4ns** | **4.2ns** | | v1 (baseline)       | 1.5ns     | 3.3ns     | 6.1ns     | | hamming             | 3.9ns     | 5.4ns     | 19.3ns    |
>
> — [github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dc…](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> ### Batch Comparison (1000 comparisons)
>
> — [github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dc…](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> | **array::batch** | **414ns** | **814ns** | **1.7µs** | | triple_accel     | 4.0µs     | 4.7µs     | 6.5µs     | | simsimd          | 5.1µs     | 5.7µs     | 7.5µs     | | **slice::batch** | **5.2µs** | **6.3µs** | **7.7µs** | | hamming_rs       | 5.9µs     | 10.3µs    | 19.1µs    | | v1 (baseline)    | 9.7µs     | 10.8µs    | 20.6µs    |
>
> — [github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dc…](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> #### x86 (AMD EPYC 9845 Zen 5, AVX-512 VPOPCNTDQ, with `lto = true`)
>
> — [github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dc…](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> #### x86 (AMD EPYC 7713 Zen 3, AVX2 only, with `lto = true`)
>
> — [github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dc…](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> | Default (no LTO)           | 6.1ns             | 3.4ns             | | **Default + `lto = true`** | **2.0ns (3.1x)**  | **2.8ns (1.2x)**  |
>
> — [github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dc…](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> | Default (no LTO)           | 1.10µs           | **2.3µs**          | | **Default + `lto = true`** | **814ns (1.4x)** | 6.3µs (**2.7x slower**) |
>
> — [github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dc…](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> > **Methodology note:** x86 numbers were measured on dedicated-CPU cloud > instances; ARM numbers on a quiescent Apple M2 Max. Cloud-VM placement > variance can shift sub-ns single-call timings by 5–15% between physical > hosts even at the same SKU.
>
> — [github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dc…](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> /// Original v1 implementation - u64 chunking with remainder, no architecture targeting. /// This is what auto-vectorization gives us without multiversion or target-cpu flags.
>
> — [github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dc…](https://github.com/emschwartz/hamming-bitwise-fast/blob/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/benches/competitors.rs)

</details>
