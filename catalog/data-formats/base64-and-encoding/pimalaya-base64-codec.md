# base64-codec (SIMD Base64 with MIME line wrapping)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> SIMD Base64 codec with MIME line handling: 12x to 34x the base64 crate on AVX-512 and about 8x on AVX2.

| | |
|---|---|
| **Beats** | The base64 crate 0.23 (run line by line for MIME, as mime-rs's wrapper does); also encodify 1.0.2 and base64-simd 0.8 |
| **Claimed result** | README: up to 4x faster than encodify and 34x faster than the base64 crate. Zen 5, AVX-512 backend: 4 KiB wrapped decoding 44.70 GiB/s vs base64 1.30 GiB/s; 1 MiB unwrapped decoding 48.31 vs 3.46 GiB/s (AVX2 backend 29.54, scalar backend 4.67, base64-simd 11.44); 1 MiB unwrapped encoding 49.71 vs 4.12 GiB/s. Authors' summary at 1 MiB: wrapped decoding 29x, wrapped encoding 15x, unwrapped 14x decoding and 12x encoding |
| **Workload** | Encoding and decoding pseudo-random data of 64 B, 4 KiB, 1 MiB and 10 MiB, unwrapped and wrapped in 76-character CRLF lines (MIME). |
| **Metric** | throughput (GiB/s of raw bytes, Criterion medians, one pinned core) |
| **Hardware** | AMD Ryzen AI Max+ 395 (Zen 5, AVX-512 VBMI), shared machine |
| **OS** | Linux x86_64 |
| **Toolchain** | rustc 1.99 |
| **Measured** | 2026-11-01 |
| **Last commit** | 2026-11-27 |
| **Platforms** | x86 (AVX-512, AVX2, SSSE3), aarch64 (NEON), scalar elsewhere; no_std |
| **Install** | cargo add base64-codec |
| **Links** | [repository](https://github.com/pimalaya/base64-codec) · [documentation](https://docs.rs/base64-codec) · [benchmark](https://github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac00aea76b5993/benches/README.md) |

## Verdict

The 34x is the best cell, MIME-wrapped decoding of 4 KiB on the AVX-512 VBMI backend (44.70 against 1.30 GiB/s for the base64 crate), but the gains are large everywhere: at 1 MiB the authors' own summary is 12x to 29x, and even the scalar backend beats the base64 crate (4.67 against 3.46 GiB/s unwrapped decoding). On AVX2 alone the unwrapped-decode gain over base64 falls to about 8.5x and over the SIMD crate base64-simd to about 2.6x (both derived from page data).

**Why tier A:** First-party, but the Criterion harness (benches/compare.rs) is in the repository and the page states the date, rustc version, CPU and core pinning, and discloses the run-to-run noise.

## Use it when

- Encoding or decoding MIME bodies (76-character wrapped Base64), where the base64 crate is 15x to 29x slower line by line
- Large payloads on x86 CPUs with AVX2 or AVX-512

## Skip it when

- Short tokens of a few dozen bytes: at 64 B it is about 2x the base64 crate and level with base64-simd
- You need strict decoding that rejects stray bytes by default: its decoder is lenient and reports rather than fails

## How it is fast

Runtime-dispatched AVX-512 VBMI, AVX2, SSSE3 and NEON kernels (one vpermi2b validates and translates 64 characters on AVX-512); MIME lines are processed in fixed periods of 16, 8 or 4 lines so line breaks are stitched at compile-time-known positions instead of decoding line by line.

## What it costs

- A second codec crate plus simd-cpu instead of the ubiquitous base64 crate

## Problems with the evidence

- First-party numbers on one Zen 5 machine shared with other work; the page says 1 MiB and 10 MiB cells move by up to 40% between runs
- The headline 34x needs AVX-512 VBMI; AVX2-only CPUs get roughly a third of the AVX-512 gain at 4 KiB
- Built with Claude Code under the Pimalaya AI policy; crate first published November 2026
- The application must install CPU features through simd-cpu, otherwise the build target's baseline (scalar on default x86_64) runs

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> up to 4x faster than encodify and 34x faster than the base64 crate
>
> — [github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac0…](https://github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac00aea76b5993/README.md)

> Measured on 2026-11-01, rustc 1.99, Linux x86_64 on an AMD Ryzen AI Max+ 395 (Zen 5, AVX-512 backend detected), pinned to one core with `taskset -c 13`
>
> — [github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac0…](https://github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac00aea76b5993/benches/README.md)

> the 1 MiB and 10 MiB sizes, bound by memory, move by up to 40% between runs
>
> — [github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac0…](https://github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac00aea76b5993/benches/README.md)

> - base64: the base64 crate 0.23, the backend of mime-rs's wrapper; wrapped, it runs line by line as that wrapper does.
>
> — [github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac0…](https://github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac00aea76b5993/benches/README.md)

> | input | base64-codec | avx2 | scalar | base64 | base64-simd | encodify | encodify lenient |
>
> — [github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac0…](https://github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac00aea76b5993/benches/README.md)

> | unwrapped, 1 MiB | 48.31 | 29.54 | 4.67 | 3.46 | 11.44 | 26.08 | 26.02 |
>
> — [github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac0…](https://github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac00aea76b5993/benches/README.md)

> | wrapped, 4 KiB | 44.70 | 26.43 | 4.74 | 1.30 | 1.41 | 16.55 | |
>
> — [github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac0…](https://github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac00aea76b5993/benches/README.md)

> | unwrapped, 1 MiB | 49.71 | 32.97 | 5.80 | 4.12 | 15.48 | 31.56 |
>
> — [github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac0…](https://github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac00aea76b5993/benches/README.md)

> Against what mime-rs runs today, the base64 crate line by line, at 1 MiB: wrapped decoding 29x, wrapped encoding 15x; unwrapped, 14x decoding and 12x encoding.
>
> — [github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac0…](https://github.com/pimalaya/base64-codec/blob/98a7060ae0a8cbcafa4164fbd6ac00aea76b5993/benches/README.md)

</details>
