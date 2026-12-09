# residue-rs (exact integer arithmetic in a Residue Number System)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Big integers and decimals](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Residue-number-system integers: 6.6x to 49x faster than GMP and num-bigint on dot and matrix products, if the data stays in RNS.

| | |
|---|---|
| **Beats** | num-bigint 0.4.8 (the default), GMP 6.3.0 through rug, and FLINT 3.6.0 |
| **Claimed result** | Data already in each library's format, residue vs GMP / FLINT / num-bigint: exact 100-bit dot product 3.3 vs 21.9 / 14.4 / 49.1 ns per element (4.3 times faster than FLINT); 64×64 matrix product 0.20 vs 3.89 / 0.28 / 9.84 ms; 64×64 determinant 2.18 vs 11.6 / 1.58 / 29.1 ms. Starting from i128: element-wise product 63.6 vs GMP 13.0 ns (GMP wins by 4.9 times) |
| **Workload** | Seven scenarios over 4096-element vectors and 32×32/64×64 matrices of 16- to 1024-bit integers, measured with data already in each library's representation and again starting from i128 and returning binary. |
| **Metric** | time per element or per operation (median of three sessions) |
| **Hardware** | Intel Xeon at 2.8 GHz, cloud VM with 2 vCPUs and AVX-512, single thread |
| **Toolchain** | rustc 1.97; GMP 6.3.0 via rug 1.30; FLINT 3.6.0 with -march=native |
| **Measured** | 2026 |
| **Last commit** | 2026-11-02 |
| **Platforms** | Any Rust target; no_std; no unsafe code |
| **Install** | cargo add residue-rs |
| **Links** | [repository](https://github.com/supportlibrariesp4droid/residue-rs2.0) · [documentation](https://docs.rs/residue-rs) · [benchmark](https://github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68ba2fcc7344600b2a40b5c4999f26/README.md) |

## Verdict

With data kept in RNS form, a 100-bit exact dot product took 3.3 ns per element against 14.4 for FLINT, 21.9 for GMP and 49.1 for num-bigint, and a 64×64 matrix product 0.20 ms against 3.89 (GMP), 0.28 (FLINT) and 9.84 (num-bigint). The README states the weakness itself: converting in and out of RNS is slow, so starting from i128 values GMP wins element-wise products by 4.9 times, a single 1024-bit product is 23 times slower than FLINT, and FLINT is 1.4 times faster on the 64×64 determinant. Against num-bigint it is faster in every measured row.

**Why tier A:** First-party, but the comparison benches (including the FLINT harness) are in the repository and the CPU, rustc version and library versions are stated, with medians of three sessions on a noisy VM.

## Use it when

- Exact linear algebra (dot products, matrix products) on large integers where data is converted once and used many times

## Skip it when

- One-off operations on binary inputs: conversion costs make GMP or FLINT faster
- Values that fit in i64 or i128

## How it is fast

Integers are stored as remainders modulo a set of word-sized primes, so multiplication and addition are independent, carry-free, SIMD-friendly word operations; the O(n²) conversions in and out are the price.

## What it costs

- Slow conversion to and from binary

## Problems with the evidence

- Wins depend on staying in RNS; the README shows the crossover points
- Measured on a 2-vCPU shared VM where repeat measurements differed by up to 1.75x

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> | Scenario | residue | GMP | FLINT | num-bigint |
>
> — [github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68b…](https://github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68ba2fcc7344600b2a40b5c4999f26/README.md)

> | A. Element-wise product, 126-bit (ns per element) | 3.6 / 63.6 | 6.3 / 13.0 | 7.2 / 24.5 | 40.3 / 75.6 |
>
> — [github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68b…](https://github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68ba2fcc7344600b2a40b5c4999f26/README.md)

> | B. Exact dot product, 100-bit (ns per element) | 3.3 / 44.9 | 21.9 / 27.0 | 14.4 / 31.7 | 49.1 / 73.0 |
>
> — [github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68b…](https://github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68ba2fcc7344600b2a40b5c4999f26/README.md)

> | F. Matrix product 64×64, 62-bit entries (ms) | 0.20 / 0.38 | 3.89 / 3.86 | 0.28 / 0.33 | 9.84 / 9.90 |
>
> — [github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68b…](https://github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68ba2fcc7344600b2a40b5c4999f26/README.md)

> | H. Determinant 64×64, 16-bit entries (ms) | 2.18 / 2.71 | 11.6 / 12.1 | 1.58 / 1.69 | 29.1 / 28.7 |
>
> — [github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68b…](https://github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68ba2fcc7344600b2a40b5c4999f26/README.md)

> 1.8 times faster than GMP on the element-wise product and 4.3 times faster than FLINT on the dot product. Starting from `i128`, the conversions cost more than the arithmetic and GMP wins, by 4.9 times on the element-wise product.
>
> — [github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68b…](https://github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68ba2fcc7344600b2a40b5c4999f26/README.md)

> but converting them in and out makes residue 23 times slower than FLINT.
>
> — [github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68b…](https://github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68ba2fcc7344600b2a40b5c4999f26/README.md)

> The measurements were taken on an Intel Xeon at 2.8 GHz in a cloud virtual machine with 2 vCPUs and AVX-512, on a single thread, with rustc 1.97, GMP 6.3.0 through `rug` 1.30, FLINT 3.6.0 built from source with `-march=native`, and `num-bigint` 0.4.8, with 4096 elements per vector.
>
> — [github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68b…](https://github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68ba2fcc7344600b2a40b5c4999f26/README.md)

> the same measurement differed by up to 1.75 times between sessions
>
> — [github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68b…](https://github.com/supportlibrariesp4droid/residue-rs2.0/blob/9227ea973f68ba2fcc7344600b2a40b5c4999f26/README.md)

</details>
