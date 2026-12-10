# hamming_rs (AVX2 bitwise Hamming distance and popcount)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [String similarity and fuzzy matching](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Bitwise Hamming distance and popcount over byte slices with an AVX2 Harley-Seal path, about 3x faster than the hamming crate on large buffers.

| | |
|---|---|
| **Beats** | strsim::generic_hamming (0.11) and the hamming crate's distance_fast (0.1.3) |
| **Claimed result** | speedup of ~3 against hamming and of ~30 against strsim (AMD Ryzen 5 PRO 5675U, -C target-feature=+avx2,+fma) |
| **Workload** | Hamming distance between two 256-byte-aligned buffers from 32 bytes to 64 KB |
| **Metric** | time per call (criterion), shown as speedup |
| **Hardware** | AMD Ryzen 5 PRO 5675U @4.4Ghz laptop, 32 GB RAM |
| **Toolchain** | RUSTFLAGS="-C target-feature=+avx2,+fma" |
| **Last commit** | 2025-11-24 |
| **Platforms** | Any Rust target; AVX2 path on x86_64 detected at run time |
| **Install** | cargo add hamming_rs |
| **Links** | [repository](https://github.com/JeWaVe/hamming_rs) · [documentation](https://docs.rs/hamming_rs) · [benchmark](https://github.com/JeWaVe/hamming_rs/blob/97dba88f8cabbaa691bdab821384810f7999ed2c/README.md) |

## Verdict

The README reports about 3x over the hamming crate and about 30x over strsim on byte buffers. The hamming comparison is like for like (both count differing bits), though the chart shows no gain at 32 bytes. strsim::generic_hamming counts differing elements, not bits, so the 30x compares two different functions. The benchmark also builds both slices from the same buffer, so every run compares a buffer with itself.

**Why tier C:** First-party criterion run with CPU, RAM and RUSTFLAGS stated and benchmark code in the repository; per-size results are only in chart images, and no rustc version is given.

## Use it when

- Comparing binary hashes or bit vectors of hundreds of bytes or more (perceptual hashes, binary embeddings)

## Skip it when

- Counting differing characters in strings: that is what strsim computes, and hamming_rs answers a different question
- Short inputs around 32 bytes, where the chart shows no gain over the hamming crate

## How it is fast

For aligned inputs of at least 1 KB on CPUs with AVX2 it uses the Muła/Kurz/Lemire Harley-Seal carry-save popcount over 256-bit vectors; otherwise it falls back to a chunked XOR-and-count_ones loop that LLVM auto-vectorises.

## What it costs

- The AVX2 path needs equally aligned inputs of at least 1 KB

## Problems with the evidence

- The strsim comparison measures a different function (element mismatches, not bit mismatches)
- Both benchmark inputs are the same buffer
- Per-size numbers are only in images
- Built with +avx2,+fma for the benchmark
- An independent criterion comparison by the author of the competing hamming-bitwise-fast crate (README at commit 1ac2bc1, hamming_rs 0.2.25 and hamming 0.1.3, lto = true) covers only 64-256-byte single calls, below hamming_rs's 1 KB AVX2 threshold: hamming_rs took 4.3/8.4/18.4 ns against the hamming crate's 48/96/28 ns on an AMD EPYC 9845 and 5.7/11.1/24.8 ns against 63/123/46 ns on an EPYC 7713, so it led at every size, by about 1.5x-1.9x at 256 bytes where hamming hits its aligned fast path; that README also notes hamming_rs 0.2.25+ falls back to hamming-bitwise-fast's own algorithm.

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-10</summary>

> We ran benchmarks with `cargo bench` on a laptop with a AMD Ryzen 5 PRO 5675U @4.4Ghz with 32Gb of RAM. Before that, we set `export RUSTFLAGS="-C target-feature=+avx2,+fma"`.
>
> — [github.com/JeWaVe/hamming_rs/blob/97dba88f8cabbaa691bdab821384810f7…](https://github.com/JeWaVe/hamming_rs/blob/97dba88f8cabbaa691bdab821384810f7999ed2c/README.md)

> We notice a speedup of \~3 against `hamming` and of \~30 against `strsim`
>
> — [github.com/JeWaVe/hamming_rs/blob/97dba88f8cabbaa691bdab821384810f7…](https://github.com/JeWaVe/hamming_rs/blob/97dba88f8cabbaa691bdab821384810f7999ed2c/README.md)

> let yy = std::slice::from_raw_parts(x, *s);
>
> — [github.com/JeWaVe/hamming_rs/blob/97dba88f8cabbaa691bdab821384810f7…](https://github.com/JeWaVe/hamming_rs/blob/97dba88f8cabbaa691bdab821384810f7999ed2c/benches/distance.rs)

> b.iter(|| black_box(strsim::generic_hamming(data.0, data.1)))
>
> — [github.com/JeWaVe/hamming_rs/blob/97dba88f8cabbaa691bdab821384810f7…](https://github.com/JeWaVe/hamming_rs/blob/97dba88f8cabbaa691bdab821384810f7999ed2c/benches/distance.rs)

> Calculates the number of positions in the two sequences where the elements differ.
>
> — [docs.rs/strsim/0.11.1/strsim/fn.generic_hamming.html](https://docs.rs/strsim/0.11.1/strsim/fn.generic_hamming.html)

> the number of bits where x and y differ
>
> — [docs.rs/hamming/0.1.3/hamming/fn.distance_fast.html](https://docs.rs/hamming/0.1.3/hamming/fn.distance_fast.html)

> [`hamming_rs`](https://crates.io/crates/hamming_rs) (Linux/Windows only; AVX2 on x86 for ≥1024 bytes, v0.2.25+ uses this crate's v1.0 algorithm as fallback)
>
> — [raw.githubusercontent.com/emschwartz/hamming-bitwise-fast/1ac2bc123…](https://raw.githubusercontent.com/emschwartz/hamming-bitwise-fast/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> #### x86 (AMD EPYC 9845 Zen 5, AVX-512 VPOPCNTDQ, with `lto = true`)
>
> — [raw.githubusercontent.com/emschwartz/hamming-bitwise-fast/1ac2bc123…](https://raw.githubusercontent.com/emschwartz/hamming-bitwise-fast/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> | hamming_rs          | 4.3ns      | 8.4ns      | 18.4ns     | | hamming             | 48ns       | 96ns       | 28ns¹      |
>
> — [raw.githubusercontent.com/emschwartz/hamming-bitwise-fast/1ac2bc123…](https://raw.githubusercontent.com/emschwartz/hamming-bitwise-fast/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> | hamming_rs          | 5.7ns      | 11.1ns     | 24.8ns     |
>
> — [raw.githubusercontent.com/emschwartz/hamming-bitwise-fast/1ac2bc123…](https://raw.githubusercontent.com/emschwartz/hamming-bitwise-fast/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

> | hamming             | 63ns       | 123ns      | 46ns¹      |
>
> — [raw.githubusercontent.com/emschwartz/hamming-bitwise-fast/1ac2bc123…](https://raw.githubusercontent.com/emschwartz/hamming-bitwise-fast/1ac2bc123d91ddad9dccb7e8a13f0f107046cd87/README.md)

</details>
