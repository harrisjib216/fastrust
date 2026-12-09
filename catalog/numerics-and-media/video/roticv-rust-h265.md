# rust_h265 (pure-Rust HEVC decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Video codecs](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Standalone pure-Rust HEVC decoder that by its own benchmarks is 1.5x-1.6x slower than single-threaded FFmpeg on 8-bit video and 1.3x-1.5x faster on 10-bit.

| | |
|---|---|
| **Beats** | FFmpeg 9.0.2's built-in HEVC decoder (libavcodec/hevc, Homebrew arm64 build with NEON), single-threaded and with its default threading |
| **Claimed result** | Apple M4, single thread, ours vs ff-t1 vs ff-tN (all cores): 8-bit bbb_1080p_5s_safe 795 Mpx/s vs 1214 Mpx/s vs 4147 Mpx/s (1.53× slower); bbb_720p_10s_safe 640 vs 987 vs 3511 (1.54× slower); bbb_1080p_5s_medium 585 vs 946 vs 2347 (1.62× slower); bbb_1080p_5s_slow 578 vs 918 vs 2326 (1.59× slower). 10-bit bbb_1080p_5s_10bit_safe 607 vs 469 vs 1914 (1.29× faster); bbb_1080p_5s_10bit_medium 464 vs 305 vs 1106 (1.52× faster). Threads, fps, bbb_1080p_5s_safe: ours 387 / 1157 / 1414 at 1 / 4 / 8 threads vs FFmpeg 600 / 1482 / 2143 at 1 / 4 / default; bbb_1080p_5s_10bit_medium: 238 / 586 / 714 vs 152 / 456 / 606. Counting CPU cycles gives a 1.37-1.44× gap on 8-bit and 0.63-0.75× on 10-bit. FFmpeg's default threading is 4.0x to 5.5x faster than single-threaded rust_h265 on 8-bit (derived from page data). |
| **Workload** | Decoding 5-10 second Big Buck Bunny segments (720p and 1080p, 120-240 frames) transcoded to HEVC with x265 safe, medium and slow presets, 8-bit Main and 10-bit Main 10 |
| **Metric** | throughput |
| **Hardware** | Apple M4 (10 cores: 4 performance, 6 efficiency) |
| **OS** | macOS (Darwin 25.2.0) |
| **Toolchain** | rustc 1.99.1, release build; FFmpeg 9.0.2 from Homebrew |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-11 |
| **Platforms** | Any Rust target; compiler-vectorised, no hand-written SIMD |
| **Install** | cargo add rust_h265 |
| **Links** | [repository](https://github.com/roticv/rust_h265) · [documentation](https://docs.rs/rust_h265) · [benchmark](https://github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2e18e45/BENCHMARK.md) |

## Verdict

The README's own numbers say it is slower than single-threaded FFmpeg on 8-bit content, the common case (578-795 vs 918-1214 Mpx/s, 1.53x to 1.62x slower), and faster only on 10-bit (607 vs 469 and 464 vs 305 Mpx/s, 1.29x and 1.52x). With threads it reaches about 0.8x FFmpeg's speed on 8-bit at 4 threads, and FFmpeg's default all-core decoding stays ahead except on 10-bit at 8 threads. The claims are stated honestly; only the 10-bit case beats the default.

**Why tier A:** Public benchmark examples that fetch and transcode the source, with machine, OS, rustc and FFmpeg versions and the method stated; first-party, and run on a machine with load average 3-5 from other work.

## Use it when

- You need a software HEVC decoder as a Rust library without linking FFmpeg, for example as a portable fallback when hardware decoding is unavailable
- 10-bit (Main 10) content decoded single-threaded, where it beat FFmpeg

## Skip it when

- 8-bit content where FFmpeg is available: FFmpeg was 1.5x-1.6x faster single-threaded and further ahead with its default threading
- 4:2:2, monochrome, above-12-bit or screen-content streams, which it rejects

## How it is fast

Motion compensation, SAO and the inverse transform are written so the compiler vectorises them, 10-bit uses the same generic pixel code path (keeping 76% of its 8-bit throughput where FFmpeg keeps 39%), and frame threading lets each picture wait only for the reference rows its motion vectors reach.

## What it costs

- No hand-written SIMD yet
- unsafe confined to one module for shared picture tables in multithreaded decoding

## Problems with the evidence

- The machine had a load average of 3-5 from other work during the runs, affecting both decoders
- FFmpeg times come from its -benchmark rtime field, rust_h265's from wall-clock best-of-N
- One Apple M4; FFmpeg's x86 assembly paths are not measured

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> | Machine | Apple M4 (10-core, 10 logical) | | OS | macOS (Darwin 25.2.0) | | Rust | rustc 1.99.1 | | FFmpeg | 9.0.2 (Homebrew arm64 with NEON) |
>
> — [github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2…](https://github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2e18e45/BENCHMARK.md)

> | Fixture | Resolution | Frames | ours | ff-t1 | ff-tN | gap (ff-t1) |
>
> — [github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2…](https://github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2e18e45/BENCHMARK.md)

> | `bbb_1080p_5s_safe` | 1920×1080 | 120 | 795 Mpx/s (383 fps) | 1214 Mpx/s | 4147 Mpx/s | **1.53× slower** | | `bbb_720p_10s_safe` | 1280×720 | 240 | 640 Mpx/s (695 fps) | 987 Mpx/s | 3511 Mpx/s | **1.54× slower** | | `bbb_1080p_5s_medium` | 1920×1080 | 120 | 585 Mpx/s (282 fps) | 946 Mpx/s | 2347 Mpx/s | **1.62× slower** | | `bbb_1080p_5s_slow` | 1920×1080 | 120 | 578 Mpx/s (279 fps) | 918 Mpx/s …
>
> — [github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2…](https://github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2e18e45/BENCHMARK.md)

> | `bbb_1080p_5s_10bit_safe` | 1920×1080 | 120 | 607 Mpx/s (293 fps) | 469 Mpx/s | 1914 Mpx/s | **1.29× faster** | | `bbb_1080p_5s_10bit_medium` | 1920×1080 | 120 | 464 Mpx/s (224 fps) | 305 Mpx/s | 1106 Mpx/s | **1.52× faster** |
>
> — [github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2…](https://github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2e18e45/BENCHMARK.md)

> The machine was not idle (load average 3-5 from other work), which affects both decoders. Counting CPU cycles instead of wall-clock time (`/usr/bin/time -l`, minimum of 5 runs) gives a slightly smaller 8-bit gap, 1.37-1.44×, and 0.63-0.75× on 10-bit.
>
> — [github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2…](https://github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2e18e45/BENCHMARK.md)

> | Fixture | ours, 1 | 2 | 4 | 8 | FFmpeg, 1 | 4 | default |
>
> — [github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2…](https://github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2e18e45/BENCHMARK.md)

> | `bbb_1080p_5s_safe` | 387 | 864 | 1157 | 1414 | 600 | 1482 | 2143 |
>
> — [github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2…](https://github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2e18e45/BENCHMARK.md)

> | `bbb_1080p_5s_10bit_medium` | 238 | 501 | 586 | 714 | 152 | 456 | 606 |
>
> — [github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2…](https://github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2e18e45/BENCHMARK.md)

> - With 4 threads we are at about 0.8x FFmpeg's speed on 8-bit and 1.3x on   10-bit; with 8, 10-bit matches or beats FFmpeg's default (all cores).
>
> — [github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2…](https://github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2e18e45/BENCHMARK.md)

> Our 10-bit throughput is 76% of our 8-bit throughput, while FFmpeg's drops to 39% (see Interpretation).
>
> — [github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2…](https://github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2e18e45/BENCHMARK.md)

> > - **Speed:** no hand-written SIMD yet; single-threaded, about 1.5–1.6× slower >   than single-threaded FFmpeg on 8-bit content and 1.3–1.5× faster on >   10-bit.
>
> — [github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2…](https://github.com/roticv/rust_h265/blob/b822f95d23248a1996f65491a0c16d2ba2e18e45/README.md)

</details>
