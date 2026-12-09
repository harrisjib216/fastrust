# cute-nucleotides (SIMD 2-bit DNA encoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (core::arch intrinsics, unsafe)` · `MIT` · 🔴 abandoned

> Bit-twiddling AVX2/BMI2 routines that pack DNA into 2-bit codes about 15x faster than a scalar lookup table, faster than memcpy.

| | |
|---|---|
| **Beats** | A scalar lookup-table loop (one byte in, two bits out), with memcpy (std::ptr::copy_nonoverlapping) as a speed ceiling |
| **Claimed result** | Strings of 40,000 nucleotides on an Intel Core i9-9880H: encoding 28.962 GiB/s (movemask, AVX2 and BMI2) vs 1.9777 GiB/s for the scalar lookup table, about 14.6x, and above memcpy's 23.599 GiB/s; decoding 30.224 GiB/s (shuffle) vs 1.8257 GiB/s, about 16.6x (ratios derived from page data) |
| **Workload** | Convert ASCII nucleotide strings (A/C/G/T, case-insensitive) to packed 2-bit codes and back, 40,000 nucleotides per call |
| **Metric** | Throughput (GiB/s) |
| **Hardware** | Intel Core i9-9880H (Coffee Lake-H), 2.3 GHz base, 4.8 GHz turbo |
| **Toolchain** | RUSTFLAGS="-C target-cpu=native" cargo bench (rustc version not stated) |
| **Measured** | 2020 |
| **Last commit** | 2020-12-29 |
| **Platforms** | x86-64 with AVX2 and BMI2 (some methods need PCLMULQDQ) |
| **Install** | Not published on crates.io; copy the functions from src/ |
| **Links** | [repository](https://github.com/Daniel-Liu-c0deb0t/cute-nucleotides) · [benchmark](https://github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e617261955418fb16bbc760c88/README.md) |

## Verdict

On 40,000-nucleotide strings the AVX2/BMI2 encoder ran at 28.962 GiB/s against 1.9777 GiB/s for the lookup table, about 14.6x, and slightly above a plain memcpy; decoding went from 1.8257 to 30.224 GiB/s, about 16.6x (ratios derived from page data). The code and Criterion benches are public. It is an experiment repository, not a maintained crate.

**Why tier A:** Public benchmark code with the build flags (RUSTFLAGS=-C target-cpu=native, cargo bench), input size and CPU stated; the rustc version is not given.

## Use it when

- You encode or decode large DNA/RNA sequences on AVX2 machines and the scalar loop shows up in profiles
- You want reference implementations of pext, movemask and multiply-based packing tricks

## Skip it when

- You need a maintained, safe crate or non-x86 targets
- Your sequences are short, where setup overhead eats the gain
- You run on AMD CPUs before Zen 3, where pext/pdep are microcoded and slow

## How it is fast

The two bits that distinguish A, C, G and T are already bits 1-2 of their ASCII codes, so the encoder masks 32 bytes at a time and packs the bit pairs with movemask (or pext, or a multiply used as a bit shuffle) instead of looking up each byte. The decoder spreads bit pairs into bytes and uses a 16-entry pshufb table to turn them back into letters.

## What it costs

- x86-only unsafe code
- Needs target-cpu=native or runtime feature detection you add yourself

## Problems with the evidence

- Experiment repository, not a crate; the companion nuc2bit library was left unfinished
- One laptop CPU, no rustc version; the outputs are allocated inside the timed region for every method
- Lots of unsafe intrinsics code; not updated since 2020

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> All benchmarks were ran on a Intel Core i9-9880H (Coffee Lake-H) CPU with a clock rate of 2.3 GHz (4.8 GHz turbo boost). Run times were measured on byte strings with 40,000 nucleotides.
>
> — [github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e…](https://github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e617261955418fb16bbc760c88/README.md)

> | n_to_bits_lut          | 1.9777 GiB/s     |
>
> — [github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e…](https://github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e617261955418fb16bbc760c88/README.md)

> | **n_to_bits_movemask** | **28.962 GiB/s** |
>
> — [github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e…](https://github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e617261955418fb16bbc760c88/README.md)

> | memcpy                 | 23.599 GiB/s     |
>
> — [github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e…](https://github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e617261955418fb16bbc760c88/README.md)

> | bits_to_n_lut          | 1.8257 GiB/s     |
>
> — [github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e…](https://github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e617261955418fb16bbc760c88/README.md)

> | **bits_to_n_shuffle**  | **30.224 GiB/s** |
>
> — [github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e…](https://github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e617261955418fb16bbc760c88/README.md)

> These should all run on x86 CPUs that support AVX2 and BMI2 instructions (so modern Intel and AMD CPUs).
>
> — [github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e…](https://github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e617261955418fb16bbc760c88/README.md)

> RUSTFLAGS="-C target-cpu=native" cargo bench
>
> — [github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e…](https://github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e617261955418fb16bbc760c88/README.md)

> Note that all methods (including `memcpy`) allocate memory for the output first, which actually takes a nontrivial amount of time.
>
> — [github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e…](https://github.com/Daniel-Liu-c0deb0t/cute-nucleotides/blob/019827c1aab413e617261955418fb16bbc760c88/README.md)

</details>
