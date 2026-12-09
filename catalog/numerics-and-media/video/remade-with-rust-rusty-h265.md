# rusty_h265 (pure-Rust HEVC/H.265 decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Video codecs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Pure-Rust, forbid(unsafe_code) HEVC decoder that is bit-exact on the conformance suite and within 0.80x to 1.37x of FFmpeg's single-thread speed, slower on mainstream content.

| | |
|---|---|
| **Beats** | FFmpeg 8.1.2's native hevc decoder (hand-written assembly), single thread |
| **Claimed result** | Single-thread decode, FFmpeg 8.1.2 vs rusty_h265 (per-arm medians): 720p 8-bit mainstream inter 175 ms vs 226 ms (0.80x); 720p 10-bit 203 ms vs 222 ms (0.94x, parity); deblocking-heavy 470 ms vs 505 ms (1.02x, parity); weighted prediction 600 ms vs 432 ms (1.37x faster). Longer content: x265 20 s 720p30 clip 0.82x and all-intra 720p 0.82x. Ratios are medians of 21 ABBA pairs; FFmpeg against itself reads 1.023x |
| **Workload** | Decoding four 720p HEVC streams (8-bit inter, 10-bit, deblocking-heavy, weighted prediction) plus a 20 s x265 clip and an all-intra clip, output discarded, internal decode time reported by each decoder |
| **Metric** | Decode time (ms, per-arm median) and median paired speed ratio |
| **OS** | Windows (PowerShell harness, QueryPerformanceCounter timing) |
| **Toolchain** | cargo build --release, portable x86-64 baseline with runtime-dispatched AVX2 kernels; rustc version not stated |
| **Measured** | 2026-11-07 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Any Rust target; AVX2 kernels on x86-64 selected at runtime; MSRV 1.85 |
| **Install** | cargo add rusty_h265 |
| **Links** | [repository](https://github.com/remade-with-rust/rusty_h265) · [documentation](https://docs.rs/rusty_h265) · [benchmark](https://github.com/remade-with-rust/rusty_h265/blob/ca8c64df8a3d849bd10d75394ae3eb3778b2c23e/README.md) |

## Verdict

The headline 'faster than ffmpeg' holds only for the weighted-prediction stream (1.37x). On mainstream 8-bit inter content it is 0.80x of FFmpeg's speed, and on longer content (an x265 20 s 720p clip and all-intra 720p) 0.82x; 10-bit and deblocking-heavy streams are at parity. Its own decoder is single-threaded, so multi-threaded FFmpeg would widen the gap.

**Why tier C:** First-party; the paired ABBA harness (tools/bench/codec-bench.ps1) is public and the method is detailed, but the CPU, OS version and rustc version are not stated and the test streams other than conformance vectors are not identified.

## Use it when

- You need an HEVC decoder with no C, no FFI and no unsafe in the decoder core, for example on untrusted input or under a permissive licence
- Your content leans on weighted prediction, the one stream type where it beat FFmpeg

## Skip it when

- Raw decode throughput on ordinary 8-bit content matters: FFmpeg was about 1.25x faster single-threaded
- You need multi-threaded decode; the pipeline is single-threaded

## How it is fast

Hot stages (motion compensation, inverse transform, intra prediction, deblocking, SAO) have AVX2 kernels behind a runtime-dispatched accel crate, each with a bit-identical scalar twin; recent releases cut instruction counts by fusing passes, writing deblocking strength at parse time, removing opaque runtime-length memcpy/memset calls and pooling picture buffers.

## What it costs

- Memory safety and a permissive licence in exchange for roughly a fifth less single-thread speed on mainstream content
- Some range extensions (16-bit extended precision) are not yet supported

## Problems with the evidence

- The 'faster than ffmpeg' headline covers one of four streams; the longer clips were 0.82x
- Both arms were pinned to one core, which removes FFmpeg's frame and slice threading
- Hardware and rustc version are not stated, and the millisecond columns drift with the machine per the README

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | stream | ffmpeg 8.1.2 | **this release** | ratio | paired verdict | |---|---:|---:|---:|---| | 720p 8-bit, mainstream inter | 175 ms | **226 ms** | 0.80x | 3/21, z = -3.27 | | 720p 10-bit, same content | 203 ms | **222 ms** | 0.94x | 7/21, z = -1.53 -- parity, not a verdict | | deblocking-heavy | 470 ms | **505 ms** | 1.02x | 13/21, z = +1.09 -- parity, not a verdict | | weighted prediction | 60…
>
> — [github.com/remade-with-rust/rusty_h265/blob/ca8c64df8a3d849bd10d753…](https://github.com/remade-with-rust/rusty_h265/blob/ca8c64df8a3d849bd10d75394ae3eb3778b2c23e/README.md)

> Measured 2026-11-07 with `tools/bench/codec-bench.ps1`: pinned to one core at High priority, arms ABBA-alternated, 21 pairs
>
> — [github.com/remade-with-rust/rusty_h265/blob/ca8c64df8a3d849bd10d753…](https://github.com/remade-with-rust/rusty_h265/blob/ca8c64df8a3d849bd10d75394ae3eb3778b2c23e/README.md)

> The resolution floor -- ffmpeg measured against itself, same session -- is **1.023x**. The same comparison, run once earlier the same day under background load, gave 0.80x / 0.99x / 1.02x / 1.37x: the ratios replicate even when the milliseconds do not. On longer content the gap is similar: an x265-encoded 20 s 720p30 clip reads **0.82x** and all-intra 720p **0.82x** (15/15 pairs each).
>
> — [github.com/remade-with-rust/rusty_h265/blob/ca8c64df8a3d849bd10d753…](https://github.com/remade-with-rust/rusty_h265/blob/ca8c64df8a3d849bd10d75394ae3eb3778b2c23e/README.md)

> - Multi-threaded decode: tiles and wavefronts are parsed, but the pipeline is   single-threaded.
>
> — [github.com/remade-with-rust/rusty_h265/blob/ca8c64df8a3d849bd10d753…](https://github.com/remade-with-rust/rusty_h265/blob/ca8c64df8a3d849bd10d75394ae3eb3778b2c23e/README.md)

> timing comes from `Stopwatch` (QueryPerformanceCounter, sub-us), or       better from a self-reported internal time via `-OursMs`/`-RefMs`, which       also excludes process launch.
>
> — [github.com/remade-with-rust/rusty_h265/blob/ca8c64df8a3d849bd10d753…](https://github.com/remade-with-rust/rusty_h265/blob/ca8c64df8a3d849bd10d75394ae3eb3778b2c23e/tools/bench/codec-bench.ps1)

</details>
