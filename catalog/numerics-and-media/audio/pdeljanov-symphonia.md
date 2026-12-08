# Symphonia (pure-Rust audio decoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Pure-Rust audio demuxing and decoding; faster than FFmpeg on FLAC, ALAC and MP1/MP2 in its author's 2023 run, slower on AAC and Vorbis.

| | |
|---|---|
| **Beats** | FFmpeg's libavcodec/libavformat (main branch, early 2023), single-threaded, through a statically linked decode-only tool (ffbench) |
| **Claimed result** | Decode time, Symphonia vs FFmpeg in ms (relative time): Core i7-4790K FLAC 44 kHz 16-bit 190.9 vs 267.8 (0.71), ALAC 426.7 vs 586.7 (0.73), MP1 192 kbps 91.9 vs 202.0 (0.45), MP3 320 kbps 187.6 vs 222.9 (0.84), MP3 128 kbps 262.2 vs 253.0 (1.04), Vorbis 317.6 vs 302.9 (1.05), AAC-LC 148.8 vs 123.5 (1.21); Apple M1 Pro FLAC 48 kHz 24-bit 179.2 vs 349.6 (0.51), AAC-LC 127.4 vs 115.6 (1.10), Vorbis 307.9 vs 247.6 (1.24), ADPCM IMA 1191.3 vs 789.4 (1.51); Raspberry Pi 4B FLAC 734.2 vs 704.2 (1.04), MP1 428.2 vs 514.9 (0.83), MP3 128 kbps 964.4 vs 899.5 (1.07), AAC-LC 566.6 vs 446.8 (1.27); README: generally +/-15% the performance of FFmpeg |
| **Workload** | Decoding the first audio track of one or two files per codec (AAC-LC, ADPCM IMA and MS, ALAC, FLAC, MP1, MP2, MP3, Vorbis) as fast as possible, output discarded, single thread; hyperfine, 3 warmup runs and at least 30 timed runs per file. |
| **Metric** | wall time per file (mean), and Symphonia's time relative to FFmpeg's |
| **Hardware** | Intel Core i7-4790K (4C/8T, 4.0 GHz); Apple M1 Pro; Raspberry Pi 4B (Cortex-A72, 1.5 GHz) |
| **Toolchain** | rustc 1.67.0, RUSTFLAGS="-C target-cpu=native", SIMD features on; FFmpeg built with ./configure defaults and statically linked into ffbench |
| **Measured** | 2023-02-03 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Pure Rust, no unsafe in the symphonia crate; optional SSE, AVX and Neon FFT kernels through rustfft; MSRV 1.85 for 0.6 |
| **Install** | cargo add symphonia (codecs such as aac, alac, mp3 and isomp4 behind feature flags) |
| **Links** | [repository](https://github.com/pdeljanov/Symphonia) · [documentation](https://docs.rs/symphonia) · [benchmark](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md) |

## Verdict

Symphonia beats FFmpeg on lossless and older MPEG codecs on x86_64 and Apple M1 (FLAC 0.51-0.74 of FFmpeg's time, ALAC 0.73-0.81, MP1 0.45-0.64), but it is slower on AAC-LC (1.10-1.27) and Vorbis (1.05-1.24) on every machine, 1.51x slower on ADPCM IMA on M1, and close to parity on a Raspberry Pi. That matches the README's 'generally +/-15%', not 'faster'. The run is from February 2023 on rustc 1.67 with target-cpu=native, a few files per codec from the author's own library.

**Why tier C:** First-party. Method, commands, CPUs and rustc version are stated and both tools are public, but the test files come from the author's personal media library and are not published, so the run cannot be reproduced.

## Use it when

- You decode FLAC, ALAC, WAV or MPEG audio and want no C dependency or FFmpeg licensing and build setup
- You need a memory-safe decoder for untrusted files, where the speed is close enough to FFmpeg's

## Skip it when

- AAC or Vorbis decode throughput is your bottleneck: Symphonia took 5% to 27% longer than FFmpeg on every machine tested
- You need Opus, HE-AAC or other codecs Symphonia does not yet decode
- You decode FLAC or ALAC with FFmpeg's frame threading, which the single-threaded comparison leaves out

## How it is fast

Symphonia is written in safe Rust and leans on LLVM's auto-vectorization, which is why the benchmarks are built with target-cpu=native and why the author warns that the compiler version strongly affects speed. The FFT behind the MDCT-based codecs can use rustfft's SSE, AVX or Neon kernels. Its lead is largest on FLAC, ALAC and MP1/MP2, and it trails on AAC and Vorbis, so the gains come from individual decoder implementations rather than a shared technique.

## What it costs

- Fewer codecs than FFmpeg: no Opus or HE-AAC decoding, and several formats are only rated Good or Great rather than fully compliant
- Decoders are single-threaded
- MPL-2.0 licence (file-level copyleft), unlike most of the MIT/Apache Rust ecosystem

## Problems with the evidence

- Benchmarks last updated February 3, 2023, against a development build of the 0.5 series on rustc 1.67; Symphonia is now 0.6.1 and no newer run has been published
- Only one or two files per codec, taken from the author's own library and test vectors, which the author notes were also used to tune the decoders
- Built with target-cpu=native; a portable release build may be slower, and the author warns results depend strongly on the Rust compiler version
- OS and FFmpeg version or commit are not stated; FFmpeg was the main branch at the time

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-08</summary>

> **Last Updated**: February 3, 2023
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> Symphonia is built with `RUSTFLAGS="-C target-cpu=native"`, SIMD optimizations enabled, and the latest Rust compiler (currently `1.67.0`).
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> Each file is benchmarked for a minimum of 30 runs after 3 discarded cache warmup runs.
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> In these tests, only a couple files are tested per decoder from the author's personal media library and test vectors. It should be assumed that the decoders are optimized for these files the best since they were used to test and validate the decoders themselves.
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> ### Intel Core i7-4790K, 4C/8T @ 4.0 GHz
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> ### Apple M1 Pro, 8C/8T Firestorm (Performance) Cores @ 3.2 GHz + 2C/2T Icestorm (Efficiency) Cores @ 2.0 GHz
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> ### Raspberry Pi 4B, Broadcom BCM2711, 4C/4T Cortex-A72 (ARM v8) @ 1.5 GHz
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | Codec | Symphonia (ms) | FFmpeg (ms) | Relative (Smaller is Better) |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | AAC-LC #1 (44 kHz, 260 kbps) | 148.8 ± 1.5 | 123.5 ± 1.1 | 1.21 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | ALAC (44 kHz, 16 bit) | 426.7 ± 3.4 | 586.7 ± 1.5 | 0.73 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | FLAC (44 kHz, 16 bit) | 190.9 ± 1.0 | 267.8 ± 1.3 | 0.71 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | MP1 (44 kHz, 192 kbps) | 91.9 ± 0.8 | 202.0 ± 1.8 | 0.45 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | MP3 (44 kHz, 128 kbps) | 262.2 ± 2.0 | 253.0 ± 1.0 | 1.04 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | MP3 (44 kHz, 320 kbps) | 187.6 ± 1.5 | 222.9 ± 1.1 | 0.84 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | Vorbis (44 kHz, ~256 kbps) | 317.6 ± 2.2 | 302.9 ± 2.5 | 1.05 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | AAC-LC #1 (44 kHz, 260 kbps) | 127.4 ± 0.6 | 115.6 ± 0.7 | 1.10 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | ADPCM IMA (44 kHz) | 1191.3 ± 1.6 | 789.4 ± 0.9 | 1.51 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | FLAC (48 kHz, 24 bit) | 179.2 ± 0.4 | 349.6 ± 0.8 | 0.51 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | Vorbis (44 kHz, ~256 kbps) | 307.9 ± 0.6 | 247.6 ± 0.6 | 1.24 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | AAC-LC #1 (44 kHz, 260 kbps) | 566.6 ± 2.5 | 446.8 ± 2.6 | 1.27 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | FLAC (44 kHz, 16 bit) | 734.2 ± 2.6 | 704.2 ± 2.0 | 1.04 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | MP3 (44 kHz, 128 kbps) | 964.4 ± 8.1 | 899.5 ± 6.8 | 1.07 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> | MP1 (44 kHz, 192 kbps) | 428.2 ± 11.7 | 514.9 ± 3.5 | 0.83 |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> Since Symphonia depends heavily on auto-vectorization and LLVM optimizations, the Rust compiler version may strongly impact performance.
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> FFmpeg supports decoding ALAC and FLAC using multiple threads, however, this does not appear to be the default behaviour of the library. Currently, Symphonia decoders do not use more than one thread.
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/BENCHMARKS.md)

> Currently, Symphonia's decoders are generally +/-15% the performance of FFMpeg.
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/README.md)

> | Opus                         | -         | -       | `opus`       | Yes     | `symphonia-codec-opus`     |
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/README.md)

> 100% safe Rust
>
> — [github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa5…](https://github.com/pdeljanov/Symphonia/blob/a0fded45fa47152393f544ce1a65fa56c9b3a46a/README.md)

</details>
