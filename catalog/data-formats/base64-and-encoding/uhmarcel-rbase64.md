# rbase64

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Base64 crate whose 4x to 5x wins over base64 0.20 on large buffers come from rayon multithreading; below 128 KiB, single-threaded, it is 1.2x to 4.5x faster.

| | |
|---|---|
| **Beats** | base64 0.20.0 (the de facto Rust base64 crate), data-encoding 2.3.2 and rustc-serialize 0.3.24; GNU base64 for the CLI |
| **Claimed result** | MacBook Air M1: encode 3 B 186.21 MiB/s vs 77.240 MiB/s for base64 0.20; encode 3072 B 2.7913 vs 2.3780 GiB/s; encode 10 MiB 11.133 vs 2.0549 GiB/s; decode 3 B 235.57 vs 52.127 MiB/s; decode 3072 B 3.4941 vs 2.9708 GiB/s; decode 20 MiB 14.251 vs 2.6512 GiB/s. CLI over 1 GiB: GNU base64 by a factor of 11x. |
| **Workload** | Criterion encode and decode of random buffers from 3 bytes to 20 MiB; CLI piping 1 GiB and 10 GiB random files through cat and pv. |
| **Metric** | throughput (MiB/s, GiB/s) |
| **Hardware** | MacBook Air M1 (2020) |
| **OS** | macOS |
| **Measured** | 2022-11 |
| **Last commit** | 2022-12-25 |
| **Platforms** | All Rust targets with std; parallel feature (rayon) on by default |
| **Install** | cargo add rbase64 |
| **Links** | [repository](https://github.com/uhmarcel/rbase64) · [documentation](https://docs.rs/rbase64) · [benchmark](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/README.md) |

## Verdict

Below its 128 KiB parallel threshold it is 1.2x to 2.4x faster than base64 0.20 at encoding and 1.2x to 4.5x at decoding, with the biggest ratios on tiny inputs; the 4x to 5x headline gains at 512 KB and up come from splitting the work across all cores with rayon, set against single-threaded competitors. The comparison is against base64 0.20, whose engine was rewritten in later releases, and the crate has not changed since 2022.

**Why tier C:** First-party Criterion numbers on a named laptop; the repository's bench file covers only rbase64, so the competitor runs cannot be reproduced from it, and no rustc version is given.

## Use it when

- A tool that base64-encodes or decodes multi-megabyte buffers and can spare every core for it

## Skip it when

- Libraries and services: rbase64 sets mimalloc as the #[global_allocator] inside the library, overriding the allocator of any program that links it
- Servers where many small encodes run concurrently and a rayon pool per call would compete with other work
- You want SIMD single-threaded throughput: base64-simd or the current base64 crate are maintained alternatives

## How it is fast

Encoding works on 15-byte chunks packed into a u128 and decoding on lookup tables over 2-byte chunks, with no SIMD. Inputs above 128 KiB are split into batches and processed in parallel with rayon, which is where the multi-GiB/s figures come from.

## What it costs

- Pulls in mimalloc and installs it as the global allocator for the whole program
- Standard alphabet with padding only; no URL-safe or custom configurations

## Problems with the evidence

- Large-input comparisons pit rbase64 on all cores against single-threaded competitors
- Compared against base64 0.20.0 (2022); base64 has since moved to 0.22 with a different engine API
- The README's competitor numbers have no bench code in the repository (benches/benchmarks.rs measures only rbase64)
- No commit since December 2022

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Measurements below were taken by running benchmarks on a MacBook Air M1 2020 laptop.
>
> — [github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663…](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/README.md)

> | Bench (type / bytes) | *rbase64 (v2.0.3)* | [base64 (v0.20.0)](https://github.com/marshallpierce/rust-base64) | [data-encoding (v2.3.2)](https://github.com/ia0/data-encoding) | [rustc-serialize (v0.3.24)](https://github.com/rust-lang/rustc-serialize) |
>
> — [github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663…](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/README.md)

> | encode/3 | 186.21 MiB/s | 77.240 MiB/s | 77.208 MiB/s | 91.615 MiB/s |
>
> — [github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663…](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/README.md)

> | encode/3072 | 2.7913 GiB/s | 2.3780 GiB/s | 2.4211 GiB/s | 1.4501 GiB/s |
>
> — [github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663…](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/README.md)

> | encode/10485760 | 11.133 GiB/s | 2.0549 GiB/s | 2.1037 GiB/s | 1.3438 GiB/s |
>
> — [github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663…](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/README.md)

> | decode/3 | 235.57 MiB/s | 52.127 MiB/s | 55.164 MiB/s | 96.523 MiB/s |
>
> — [github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663…](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/README.md)

> | decode/3072 | 3.4941 GiB/s | 2.9708 GiB/s | 2.2418 GiB/s | 609.78 MiB/s |
>
> — [github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663…](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/README.md)

> | decode/20971520 | 14.251 GiB/s | 2.6512 GiB/s | 2.1692 GiB/s | 596.77 MiB/s |
>
> — [github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663…](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/README.md)

> it still achieves high performance compared to other alternatives (for example, GNU base64 by a factor of 11x).
>
> — [github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663…](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/README.md)

> pub const PARALLEL_THRESHOLD_BYTES: usize = 2 << 16; // 128 KiB
>
> — [github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663…](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/src/common.rs)

> #[global_allocator] static GLOBAL: MiMalloc = MiMalloc;
>
> — [github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663…](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/src/lib.rs)

> default = ["parallel"]
>
> — [github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663…](https://github.com/uhmarcel/rbase64/blob/716b8dcd421e9bf724a6859c87fb1c6663b87071/Cargo.toml)

</details>
