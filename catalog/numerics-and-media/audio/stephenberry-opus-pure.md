# opus-pure (pure-Rust Opus codec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> A pure-Rust Opus encoder and decoder that encodes 1.09-1.76x faster than libopus 1.6.1 but decodes at 0.84-1.02x of its speed, in its own published comparison.

| | |
|---|---|
| **Beats** | libopus 1.6.1 (C), the float build a distribution ships, built CMAKE_BUILD_TYPE=Release with its NEON kernels and runtime dispatch, on the same machine and the same audio |
| **Claimed result** | reference/speed README, Apple M1 Pro, 48 kHz, 20 ms frames, complexity 9, encode/decode in multiples of realtime, opus-pure vs libopus: silk WB 32 kb/s stereo encode 67x vs 61x (1.11x), decode 985x vs 1084x (0.91x); hybrid FB 24 kb/s stereo encode 62x vs 55x (1.14x), decode 639x vs 629x (1.02x); celt FB 128 kb/s stereo encode 204x vs 116x (1.76x), decode 532x vs 615x (0.86x). Summary: encode advantage 1.34–1.76x in CELT and 1.09–1.12x in SILK; decode runs at 0.84–1.02x. README: "Encoding runs 1.1–1.8x libopus on the same machine and the same audio; decoding runs at 0.84–1.02x of it." |
| **Workload** | Encode and decode of 8 s of generated audio per case (speech-like for SILK, music for CELT) at 48 kHz in 20 ms frames, ten cases across SILK, hybrid and CELT at 8 to 256 kb/s, mono and stereo; both stacks read the same PCM file and report the fastest of 12 passes. |
| **Metric** | throughput (multiples of realtime) |
| **Hardware** | Apple M1 Pro |
| **OS** | macOS |
| **Toolchain** | opus-pure at cargo's default release settings, no RUSTFLAGS and no -march=native (NEON is baseline on aarch64); rustc not stated (MSRV 1.88.0). libopus 1.6.1 built with CMake Release, OPUS_USE_NEON=ON and runtime dispatch. |
| **Measured** | 2026-08-23 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Any target; hand-written SIMD kernels for aarch64 NEON and x86-64 SSE/AVX/AVX2 with runtime selection, tested on Linux x86-64 and aarch64, macOS aarch64 and Windows x86-64; MSRV 1.88.0 |
| **Install** | cargo add opus-pure |
| **Links** | [repository](https://github.com/stephenberry/opus-pure) · [documentation](https://docs.rs/opus-pure) · [benchmark](https://github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb931bf253518028/reference/speed/README.md) |

## Verdict

Encoding holds up: 1.09x to 1.12x libopus in SILK, 1.14x to 1.15x in hybrid and 1.34x to 1.76x in CELT, with the comparison harness, build script and settings published. Decoding does not beat the C library: it runs at 0.84x to 0.91x of libopus in nine of ten cases and only stereo hybrid edges ahead at 1.02x, which the README states plainly. A faster encoder with a slightly slower decoder, measured on one Apple M1 Pro.

**Why tier A:** First-party, but the harness (reference/speed with cspeed.c and rspeed), the libopus build script, the hardware, the build settings on both sides and the date are all published, and the methodology section explains how each side was kept fair (same audio file, fresh encoder per pass, fastest of N passes, matched encoder settings).

## Use it when

- You encode Opus in Rust and want to drop the C dependency; CELT (music, high bitrate) encoding is where the gain is largest
- Cross-compiling libopus is a burden (WebAssembly, mobile, unusual targets)

## Skip it when

- Decode throughput is what you need: libopus decoded faster in nine of the ten cases
- You need bit-exact float-libopus SILK output: this crate implements SILK's fixed-point encoder, which matches libopus's fixed-point build rather than the float build distributions ship

## How it is fast

A port of libopus with hand-written NEON and x86 SIMD kernels for CELT's hot loops (where the encode lead is largest), plus decoder profiling work that removed per-sample integer divisions from de-emphasis and reordered SILK's LPC synthesis accumulation to shorten its dependency chain. The SILK encoder follows libopus's fixed-point algorithm.

## What it costs

- The encoder makes about ten short-lived allocations per frame, which the README flags as worth measuring before running hundreds of streams
- A new implementation of a complex codec: conformance is tested against the RFC 6716 vectors and libopus output, but it has far less field use than libopus

## Problems with the evidence

- One machine (Apple M1 Pro); x86-64 throughput against libopus is not published
- Hybrid mode combines fixed-point SILK with float CELT, which no single libopus build matches, so the README says neither libopus column is exactly like-for-like there
- First-party numbers from a young crate (first released in 2026) whose README changes often

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> Apple M1 Pro, 48 kHz, 20 ms frames, complexity 9 unless the label says otherwise, 8 s of audio per case, fastest of 12 passes. Ratios above 1.00x mean this crate is faster.
>
> — [github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb93…](https://github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb931bf253518028/reference/speed/README.md)

> | silk WB 32 kb/s stereo | silk | 67x | 61x | **1.11x** | 985x | 1084x | 0.91x |
>
> — [github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb93…](https://github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb931bf253518028/reference/speed/README.md)

> | hybrid FB 24 kb/s stereo | hybrid | 62x | 55x | **1.14x** | 639x | 629x | **1.02x** |
>
> — [github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb93…](https://github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb931bf253518028/reference/speed/README.md)

> | celt FB 128 kb/s stereo | celt | 204x | 116x | **1.76x** | 532x | 615x | 0.86x |
>
> — [github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb93…](https://github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb931bf253518028/reference/speed/README.md)

> The **encode** advantage is largest in CELT (1.34–1.76x) and small in SILK (1.09–1.12x).
>
> — [github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb93…](https://github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb931bf253518028/reference/speed/README.md)

> **Decode** runs at 0.84–1.02x, and has been 0.61–0.72x and then 0.70–0.87x on the way here.
>
> — [github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb93…](https://github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb931bf253518028/reference/speed/README.md)

> **Both stacks get their SIMD.** libopus is built `CMAKE_BUILD_TYPE=Release` with `OPUS_USE_NEON=ON` and runtime dispatch
>
> — [github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb93…](https://github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb931bf253518028/reference/speed/README.md)

> This crate builds at cargo's default release settings with no `RUSTFLAGS` and no `.cargo/config.toml`, where NEON is baseline for aarch64. Neither side gets `-march=native`.
>
> — [github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb93…](https://github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb931bf253518028/reference/speed/README.md)

> Encoding runs 1.1–1.8x libopus on the same machine and the same audio; decoding runs at 0.84–1.02x of it.
>
> — [github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb93…](https://github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb931bf253518028/README.md)

> At that many streams the allocator is the other thing to watch: `encode` makes about ten short-lived allocations per frame
>
> — [github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb93…](https://github.com/stephenberry/opus-pure/blob/06c585ee101304e4801974f8cb931bf253518028/README.md)

</details>
