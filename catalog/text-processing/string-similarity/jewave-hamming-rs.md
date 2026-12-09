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

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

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

</details>
