# simd-yenc (yEnc decoding and CRC-32, against rapidyenc)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust port of rapidyenc's SIMD yEnc decoder with the same output; its README reports 1.6x-2x rapidyenc's decode speed, from a harness that is not published.

| | |
|---|---|
| **Beats** | rapidyenc (C++, commit d223ecc, built with its own CMake flags), the SIMD yEnc decoder used by SABnzbd's sabctools |
| **Claimed result** | MB/s on one core, rapidyenc vs simd-yenc. Apple M4 Pro: article decode with 128 KiB reads 9,914 vs 17,875 (1.80×); CRC-32 on 128 KiB chunks 11,970 vs 101,446 (8.48×). Intel Core Ultra 7 258V (AVX2): article decode 13,982 vs 22,884 (1.64×); no escapes 27,052 vs 31,449 (1.16×); CRC-32 54,577 vs 91,593 (1.68×). With SSBD on, decode rows 1.02× to 1.74× |
| **Workload** | Decoding generated yEnc NNTP article bodies with reads of 1 KiB to 128 KiB, escape-heavy and dot-stuffed variants, and CRC-32 over chunks of 32 bytes to 128 KiB |
| **Metric** | throughput (MB/s, one core) |
| **Hardware** | Apple M4 Pro; Intel Core Ultra 7 258V (Lion Cove P-core) |
| **Toolchain** | Rust 1.100.1 pinned in rust-toolchain.toml; rapidyenc with its own CMake flags; build flags for the benchmark not stated |
| **Last commit** | 2026-12-07 |
| **Platforms** | x86-64 (SSE2 to AVX-512 VBMI2) and arm64 NEON with run-time kernel selection, scalar elsewhere; MSRV 1.94 |
| **Install** | cargo add simd-yenc |
| **Links** | [repository](https://github.com/infinidysk/simd-yenc) · [documentation](https://docs.rs/simd-yenc) · [benchmark](https://github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be624b88283e5/README.md) |

## Verdict

The README reports a Rust port of rapidyenc's algorithm decoding articles 1.6x-2.0x faster than rapidyenc itself on an Apple M4 Pro and an Intel Core Ultra 7, but the harness that ran both is not in the repository, nothing explains why a port beats its source by that much, and with the SSBD mitigation on the decode gains drop to 1.02x-1.74x. The 8.5x CRC-32 rows on arm64 compare different CRC implementations (crc32fast's PMULL fold against rapidyenc's arm64 path).

**Why tier C:** First-party numbers on two named CPUs with the rapidyenc commit stated, but the comparison harness is not published (the repository has no benchmark code), no run counts or variance are given, and no date.

## Use it when

- You decode Usenet binaries in Rust and want rapidyenc-class speed without a C++ build
- You need yEnc encode and decode plus CRC-32 in one dependency-free crate

## Skip it when

- You already call rapidyenc through sabctools or bindings and need independently verified gains

## How it is fast

It ports rapidyenc's approach: SIMD kernels classify 16-64 bytes at a time for escape, CR/LF and dot-stuffing characters and compact the payload with shuffle tables or AVX-512 VBMI2 compress, chosen per CPU at first use; CRC-32 goes to crc32fast or a PCLMUL fold depending on which measured faster on the CPU.

## What it costs

- unsafe SIMD intrinsics and writes into Vec spare capacity
- Encoding speed is not benchmarked

## Problems with the evidence

- No benchmark code in the repository, so the rapidyenc comparison cannot be rerun
- With Speculative Store Bypass Disable on, decode gains were 1.02x-1.74x
- CRC-32 rows on arm64 reflect crc32fast's PMULL code against rapidyenc's CRC path, not the yEnc kernels
- A new crate (0.2, first published December 2026)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Each row runs rapidyenc and simd-yenc in the same process, one after the other, on the same generated data.
>
> — [github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be6…](https://github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be624b88283e5/README.md)

> ### Apple M4 Pro (arm64, NEON)
>
> — [github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be6…](https://github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be624b88283e5/README.md)

> | Article decode, 128 KiB reads | 9,914 | 17,875 | **1.80×** |
>
> — [github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be6…](https://github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be624b88283e5/README.md)

> | CRC-32, 128 KiB chunks | 11,970 | 101,446 | **8.48×** |
>
> — [github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be6…](https://github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be624b88283e5/README.md)

> ### Intel Core Ultra 7 258V (x86-64, Lion Cove P-core, AVX2)
>
> — [github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be6…](https://github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be624b88283e5/README.md)

> | Article decode, 128 KiB reads | 13,982 | 22,884 | **1.64×** |
>
> — [github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be6…](https://github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be624b88283e5/README.md)

> | No escapes, line breaks only | 27,052 | 31,449 | **1.16×** |
>
> — [github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be6…](https://github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be624b88283e5/README.md)

> | CRC-32, 128 KiB chunks | 54,577 | 91,593 | **1.68×** |
>
> — [github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be6…](https://github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be624b88283e5/README.md)

> On the same laptop with the Speculative Store Bypass Disable (SSBD) mitigation on, every decode row is between 1.02× and 1.74×.
>
> — [github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be6…](https://github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be624b88283e5/README.md)

> simd-yenc is a Rust port of the algorithm of [rapidyenc](https://github.com/animetosho/rapidyenc), the decoder behind SABnzbd's sabctools.
>
> — [github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be6…](https://github.com/infinidysk/simd-yenc/blob/91c16427f2d37a17904819ab552be624b88283e5/README.md)

</details>
