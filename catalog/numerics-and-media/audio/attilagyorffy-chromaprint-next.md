# chromaprint-next (pure-Rust Chromaprint, against the C library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT AND LGPL-2.1-or-later` · 🟢 active

> Pure-Rust Chromaprint with bit-identical fingerprints for all five algorithms, about 2x faster than the C library on long audio and 4x on short clips.

| | |
|---|---|
| **Beats** | C Chromaprint 1.6.2 (the AcoustID reference library) built as a static library, using Apple Accelerate/vDSP for its FFT on macOS |
| **Claimed result** | Single thread, Apple M1 Max, Test2 algorithm, 44.1 kHz mono: 2 sec 1.34 ms vs 0.32 ms (4.1x faster); 10 sec 2.23 ms vs 0.77 ms (2.9x); 30 sec 4.90 ms vs 2.29 ms (2.1x); 60 sec 9.24 ms vs 4.51 ms (2.0x); 120 sec 17.38 ms vs 8.98 ms (1.9x); 589 vs 304 Melem/s at 120 s |
| **Workload** | Computing the default (Test2) Chromaprint fingerprint of 2-120 s of 44.1 kHz mono audio: the C test suite's file for 2 s, synthetic multi-frequency audio for longer durations |
| **Metric** | time per fingerprint (Criterion median, averaged over two runs) and samples/s |
| **Hardware** | Apple M1 Max, single thread |
| **OS** | macOS 26.6 |
| **Toolchain** | Rust 1.96.0 release profile; C Chromaprint v1.6.2 via CMake with Accelerate/vDSP FFT |
| **Last commit** | 2026-12-01 |
| **Platforms** | Any Rust target; SIMD kernels with scalar fallbacks |
| **Install** | cargo add chromaprint-next |
| **Links** | [repository](https://github.com/attilagyorffy/chromaprint-next) · [documentation](https://docs.rs/chromaprint-next) · [benchmark](https://github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54bd613e9342c26654d25c/chromaprint-next/docs/benchmarks.md) |

## Verdict

With bit-identical fingerprints checked side by side against the C library, chromaprint-next fingerprinted 120 s of audio in 8.98 ms against C's 17.38 ms (1.9x) and short 2 s clips 4.1x faster on one M1 Max core, where C rebuilds its resampler filter bank per stream. The other pure-Rust port, rusty-chromaprint, is about 2.2x slower than C on the same harness. The only weakness is that every figure is from one Apple machine where C used vDSP; on Linux the C build uses KissFFT, so the gap may differ.

**Why tier A:** First-party, but the Criterion harness builds and links the C reference from a submodule, the CPU, OS and rustc version are stated, results are Criterion medians averaged over two runs, and output equality is tested separately.

## Use it when

- AcoustID/MusicBrainz fingerprinting in Rust without linking C or FFmpeg
- Many short clips, where per-stream setup dominated the C library's time

## Skip it when

- You need a permissive-only licence: the crate is MIT AND LGPL-2.1-or-later

## How it is fast

SIMD kernels in the resampler, FFT post-processing and windowing; batched resampler outputs; filter banks shared across streams instead of rebuilt per stream (setup is 37 µs); and register accumulation in chroma extraction, each change checked bit-exact against the code it replaced.

## What it costs

- Reproduces C's quirks deliberately to stay database-compatible, so it inherits the original algorithm's behaviour

## Problems with the evidence

- All figures are from one Apple M1 Max, where C used Apple's vDSP FFT; other platforms were not measured
- Inputs longer than 2 s are synthetic audio
- Single author; one 0.1.0 release on crates.io (February 2026)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Measured on Apple M1 Max, macOS 26.6, Rust 1.96.0 (release profile), single thread, against C chromaprint v1.6.2 (the `chromaprint` submodule). The C reference library uses Accelerate/vDSP for FFT. Times are criterion medians, averaged over two runs.
>
> — [github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54…](https://github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54bd613e9342c26654d25c/chromaprint-next/docs/benchmarks.md)

> | 2 sec | 1.34 ms | **0.32 ms** (4.1x faster) | 1.33 ms | | 10 sec | 2.23 ms | **0.77 ms** (2.9x faster) | 3.25 ms | | 30 sec | 4.90 ms | **2.29 ms** (2.1x faster) | 9.75 ms | | 60 sec | 9.24 ms | **4.51 ms** (2.0x faster) | 19.85 ms | | 120 sec | 17.38 ms | **8.98 ms** (1.9x faster) | 38.68 ms |
>
> — [github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54…](https://github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54bd613e9342c26654d25c/README.md)

> Test2 algorithm, 44.1 kHz mono, single thread, Apple M1 Max, C reference v1.6.2.
>
> — [github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54…](https://github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54bd613e9342c26654d25c/README.md)

> (589 vs 304 Melem/s)
>
> — [github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54…](https://github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54bd613e9342c26654d25c/README.md)

> Produces **bit-identical fingerprints** to the C reference implementation across all five algorithm variants
>
> — [github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54…](https://github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54bd613e9342c26654d25c/README.md)

> Short clips gain the most because per-stream setup is now 37 µs (see below), where C rebuilds its resampler filter bank for every stream.
>
> — [github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54…](https://github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54bd613e9342c26654d25c/chromaprint-next/docs/benchmarks.md)

> longer durations use synthetic multi-frequency audio
>
> — [github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54…](https://github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54bd613e9342c26654d25c/chromaprint-next/docs/benchmarks.md)

> // macOS auto-selects vDSP (Accelerate). Elsewhere, pin the vendored         // KissFFT so the build is hermetic regardless of installed FFmpeg/FFTW.
>
> — [github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54…](https://github.com/attilagyorffy/chromaprint-next/blob/6eb8d2aba5ff171a2d54bd613e9342c26654d25c/build-support/chromaprint_c.rs)

</details>
