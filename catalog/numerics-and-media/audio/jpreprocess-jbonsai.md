# jbonsai (HMM speech synthesis engine, against HTS Engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Rust rewrite of the HTS Engine speech synthesiser: identical audio 1.5-2.2x faster across x86, Apple M2 and Raspberry Pi.

| | |
|---|---|
| **Beats** | HTS Engine API, the C engine it rewrites, built with CMake Release flags (and separately with native CPU flags) |
| **Claimed result** | i5-13500: 0.9408125 s vs 1.8076678 s (native 0.8016296 vs 1.4573735); Apple M2 0.9127072 vs 2.0302433; Raspberry Pi 4 8.2963959 vs 14.1488875; CM3 22.0358614 vs 32.7140591 (README: 1.6–2.2× faster) |
| **Workload** | Synthesising the preamble of the Japanese Constitution with the tohoku-f01-neutral voice: 128 s of 48 kHz audio from full-context labels |
| **Metric** | mean wall time per run (hyperfine, 5 warm-up + 25 timed runs) |
| **Hardware** | Intel Core i5-13500; Apple M2; Raspberry Pi 4; Raspberry Pi Compute Module 3 |
| **OS** | Manjaro Linux; macOS 26.4.1; Debian 13 |
| **Toolchain** | rustc 1.98.0-nightly; Clang 22.1 for HTS Engine |
| **Measured** | 2026-06 |
| **Last commit** | 2026-07-04 |
| **Platforms** | Linux, macOS, Windows, WebAssembly |
| **Install** | cargo add jbonsai |
| **Links** | [repository](https://github.com/jpreprocess/jbonsai) · [documentation](https://docs.rs/jbonsai) · [benchmark](https://github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06ea25152dbc/README.md) |

## Verdict

Synthesising 128 s of speech (bitwise-identical output) took 0.94 s vs 1.81 s on a Core i5-13500, 0.91 s vs 2.03 s on an Apple M2, 8.30 s vs 14.15 s on a Raspberry Pi 4 and 22.04 s vs 32.71 s on a Compute Module 3 with default builds, i.e. 1.5-2.2x; with native-CPU builds of both the x86 gap is 0.80 s vs 1.46 s (ratios derived from page data). The headline '1.6–2.2×' picks the best jbonsai build per platform; the default-vs-default Compute Module 3 result is about 1.5x. Numbers are from June 2026 with current toolchains.

**Why tier A:** First-party, but the hyperfine script (hts-bench/bench.sh) is in the repository at the cited commit, build flags, compilers and rustc version are listed per platform, and output parity was checked with cmp.

## Use it when

- Japanese TTS pipelines (e.g. through jpreprocess) that use HTS voices
- WebAssembly or embedded targets where the C engine is awkward to build

## Skip it when

- You depend on HTS Engine features jbonsai has not ported

## How it is fast

Restructured parameter generation and MLSA filtering in safe Rust that LLVM vectorises well, with fewer allocations than the C engine; can also stream audio.

## What it costs

- Streaming synthesis may matter more than total time for interactive use

## Problems with the evidence

- Headline uses the best jbonsai build per platform; default-vs-default on a Compute Module 3 is about 1.5x
- One long sentence and one voice benchmarked

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> We compared the execution time of HTS Engine and jbonsai v0.4.1 using a very long sentence (the preamble of Japanese Constitution; about 128 sec). jbonsai performed 1.6–2.2× faster than HTS Engine. The synthesized audio was identical between HTS Engine and jbonsai.
>
> — [github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06e…](https://github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06ea25152dbc/README.md)

> Note 1: This benchmark was taken on jbonsai v0.4.1, on June 2026.
>
> — [github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06e…](https://github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06ea25152dbc/README.md)

> | Intel Core i5-13500 | hts_engine_default |                1.8076678 | | Intel Core i5-13500 |  hts_engine_native |                1.4573735 | | Intel Core i5-13500 |    jbonsai_default |                0.9408125 | | Intel Core i5-13500 |        jbonsai_lto |                0.9374387 | | Intel Core i5-13500 |     jbonsai_native |                0.8016296 | |            Apple M2 | hts_engine_defau…
>
> — [github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06e…](https://github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06ea25152dbc/README.md)

> |      Raspberry Pi 4 | hts_engine_default |               14.1488875 |
>
> — [github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06e…](https://github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06ea25152dbc/README.md)

> |      Raspberry Pi 4 |    jbonsai_default |                8.2963959 |
>
> — [github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06e…](https://github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06ea25152dbc/README.md)

> |    Compute Module 3 | hts_engine_default |               32.7140591 |
>
> — [github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06e…](https://github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06ea25152dbc/README.md)

> |    Compute Module 3 |    jbonsai_default |               22.0358614 |
>
> — [github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06e…](https://github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06ea25152dbc/README.md)

> ### Core i5-13500 (Manjaro Linux, Clang 22.1.5, Rustc 1.98.0-nightly)
>
> — [github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06e…](https://github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06ea25152dbc/README.md)

> the raw audio outputs from the native builds of both engines were verified for bitwise identity using the `cmp` utility.
>
> — [github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06e…](https://github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06ea25152dbc/README.md)

> The benchmark suite was orchestrated via a standardized shell automation script (built upon commit `86441a40b74780afef9aa9901ac5602ffd8788fd`, `hts-bench/bench.sh`). Performance metrics were collected using `hyperfine` (v1.19.0 / v1.20.0).
>
> — [github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06e…](https://github.com/jpreprocess/jbonsai/blob/a77a27ae247a6280fe100803f67c06ea25152dbc/README.md)

</details>
