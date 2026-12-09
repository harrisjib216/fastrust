# Sonora (WebRTC audio processing)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Pure-Rust port of WebRTC's echo cancellation, noise suppression and gain control that runs within about 25% of the C++ original either way.

| | |
|---|---|
| **Beats** | Google's WebRTC AudioProcessing module (C++), which Sonora ports |
| **Claimed result** | Full pipeline (AEC3 + noise suppression + AGC2) per 10 ms frame, Rust vs C++ (ratio is Rust time over C++ time): Ryzen 9 5950X 16 kHz mono 5.7 vs 7.5 us (0.76x), 48 kHz mono 17.8 vs 17.4 us (1.02x), 48 kHz stereo 22.3 vs 23.5 us (0.95x); AGC2 alone 0.56x to 0.59x, echo canceller alone 1.19x to 1.22x. Apple M4 Max: 16 kHz mono 4.2 vs 4.0 us (1.05x), 48 kHz mono 13.3 vs 10.8 us (1.24x) |
| **Workload** | Process one 10 ms audio frame through the WebRTC APM pipeline (echo cancellation, noise suppression, gain control) at 16 and 48 kHz |
| **Metric** | time per 10 ms frame (ratio below 1 means Rust is faster) |
| **Hardware** | AMD Ryzen 9 5950X; Apple M4 Max |
| **Toolchain** | Rust 1.85 with -C target-cpu=native; C++ with GCC 13.3 and -march=native (x86_64) |
| **Measured** | 2026-02 |
| **Last commit** | 2026-12-03 |
| **Platforms** | x86_64 and aarch64 (NEON) SIMD backends; C API through sonora-ffi |
| **Install** | cargo add sonora |
| **Links** | [repository](https://github.com/dignifiedquire/sonora) · [documentation](https://docs.rs/sonora) · [benchmark](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md) |

## Verdict

Parity rather than a win: with all components on, Rust was 24% faster than C++ at 16 kHz on a Ryzen 9 5950X but 2% slower at 48 kHz, and on an Apple M4 Max it was 5% to 24% slower. Gain control alone is about 1.7x faster, while echo cancellation alone is 17% to 22% slower everywhere.

**Why tier A:** Rust-vs-C++ comparison harness in the repository (cargo make cpp-bench), CPUs, compilers and target-cpu flags stated; first-party.

## Use it when

- You want WebRTC-grade echo cancellation and noise suppression in Rust without building the C++ library
- You run on x86_64, where the full 16 kHz pipeline beat C++

## Skip it when

- Per-frame CPU on Apple silicon matters most: the full 48 kHz pipeline was 24% slower than C++ there
- You only need echo cancellation, which was slower than C++ on both machines

## How it is fast

It ports the C++ module's algorithms and SIMD paths (NEON sinc resampler convolution, PFFFT, Ooura FFT) with bounds checks removed from FFT inner loops; the authors' profile puts the remaining M4 gap in band splitting, noise-suppression inlining and Option-unwrap orchestration overhead.

## What it costs

- Builds with -C target-cpu=native in the benchmarks; a portable build was not measured

## Problems with the evidence

- First-party
- The README's M4 Max table gives 1.07x at 16 kHz mono and BENCHMARKS.md 1.05x for the same configuration
- No OS or date is stated next to the tables; they were committed in February 2026

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> Full pipeline processing a 10 ms frame with AEC3 + noise suppression + AGC2 enabled. Measured on Apple M4 Max (NEON backend), Rust 1.85, `-C target-cpu=native`:
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/README.md)

> | 16 kHz mono | 4.2 us | 4.0 us | 1.07x |
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/README.md)

> All times are per 10 ms audio frame. Ratio < 1.0 means Rust is faster.
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

> ### AMD Ryzen 9 5950X (x86_64), GCC 13.3, Rust 1.85, `-march=native` / `-C target-cpu=native`
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

> | 16 kHz mono (AGC2 only) | 496 ns | 836 ns | 0.59x |
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

> | 16 kHz mono (EC only) | 1.8 us | 1.5 us | 1.19x |
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

> | 16 kHz mono (all) | 5.7 us | 7.5 us | 0.76x |
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

> | 48 kHz mono (AGC2 only) | 1.1 us | 2.0 us | 0.56x |
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

> | 48 kHz mono (EC only) | 13.3 us | 10.9 us | 1.22x |
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

> | 48 kHz mono (all) | 17.8 us | 17.4 us | 1.02x |
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

> | 48 kHz stereo (all) | 22.3 us | 23.5 us | 0.95x |
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

> ### Apple M4 Max (NEON), Rust 1.85, `-C target-cpu=native`
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

> | 16 kHz mono (all) | 4.2 us | 4.0 us | 1.05x |
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

> | 16 kHz mono (EC only) | 1.4 us | 1.2 us | 1.17x |
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

> | 48 kHz mono (all) | 13.3 us | 10.8 us | 1.24x |
>
> — [github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254…](https://github.com/dignifiedquire/sonora/blob/6f6aaa807d4f35a68ccee6e646254d2b85c11698/BENCHMARKS.md)

</details>
