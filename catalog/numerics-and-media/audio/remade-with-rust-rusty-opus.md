# rusty-opus (pure-Rust Opus encoder, fork of opus-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Pure-Rust Opus codec forked from opus-rs; its CELT encoder is 1.5-1.8x libopus's speed, but its own benchmarks contradict each other on speech.

| | |
|---|---|
| **Beats** | libopus, the reference C Opus codec, single-threaded encode (version not stated for the README table; FFmpeg 8.1.2's -c:a libopus in the benchmarks doc) |
| **Claimed result** | "up to 1.6×" libopus's single-thread encode speed. README, i7-14650HX: CELT 48 kHz speech 32 kb/s 436× vs 291× realtime (1.50× faster), CELT 48 kHz stereo music 128 kb/s 213× vs 133× (1.60× faster), SILK 16 kHz VoIP speech 16 kb/s 155× vs 145× (1.07× faster). Benchmarks doc, same CPU, libopus through FFmpeg 8.1.2: CELT music @128k 262× vs 143× (1.8× faster), SILK speech @24k 135× vs 390× (2.9× slower), Hybrid speech @32k 114× vs 309× (2.7× slower); with frame-parallel encoding, ~3× faster wall-clock than ffmpeg -c:a libopus (85 vs 255 ms on 60 s speech) |
| **Workload** | Encoding speech and music clips to Opus on the CELT, SILK and Hybrid paths, single-threaded. README method: 300 s and 150 s clips run as processes, timed as the slope to cancel start-up and I/O, pinned to one core, CPU time, ABBA-interleaved, 31 repetitions. Benchmarks-doc method: median of best-of-7, libopus slope-corrected from 60 s and 30 s runs. |
| **Metric** | encode speed in multiples of realtime (single thread) |
| **Hardware** | Intel Core i7-14650HX (24 threads, AVX2) |
| **OS** | Windows |
| **Toolchain** | rustc 1.98.0 (pinned in rust-toolchain.toml), the repository's bench profile (release codegen without overflow checks); libopus through FFmpeg 8.1.2 in the benchmarks doc |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-05 |
| **Platforms** | x86_64 with runtime-selected AVX2/FMA, AVX and SSE2 kernels; NEON on aarch64; scalar fallback elsewhere; MSRV 1.85 |
| **Install** | cargo add rusty-opus (frame-parallel encoding behind the parallel feature) |
| **Links** | [repository](https://github.com/Remade-With-Rust/rusty-opus) · [documentation](https://docs.rs/rusty-opus) · [benchmark](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/README.md) |

## Verdict

The README's 'up to 1.6×' libopus's single-thread encode speed holds for CELT. Both of the project's measurements have its CELT encoder 1.5x-1.8x faster. For speech the two disagree: the README has SILK 1.07× faster, but the project's benchmarks doc, timing libopus through FFmpeg 8.1.2 on the same CPU, has SILK 2.9× and Hybrid 2.7× slower single-threaded. There, libopus encoded SILK at 390× realtime, against 145× in the README. Its CELT lead also comes with VBR that is effectively CBR, and the project publishes no decode timings against libopus; a third-party Node.js binding measured decoding at 0.89x to 0.93x of libopus's speed.

**Why tier C:** First-party. CPU, OS, toolchain pin and method are stated and the scripts are in the repository, but its two libopus measurements contradict each other on speech, the README's libopus column is from an earlier release and was not re-run, and its libopus version is not stated.

## Use it when

- You encode CELT-mode Opus (music or fullband speech) on x86_64 and want pure Rust with no C toolchain
- You encode long files and can use the parallel feature to spread one stream's frames across cores

## Skip it when

- You encode SILK or Hybrid speech single-threaded: the project's own FFmpeg-based comparison has libopus 2.7x to 2.9x faster
- You need libopus's VBR behaviour on dense or transient music: the CELT encoder's VBR is currently effectively CBR
- You need decode speed numbers: none against libopus are published

## How it is fast

rusty-opus forked opus-rs 0.1.23 and added pure-Rust AVX2 kernels for three SILK hot spots (LPC short-term prediction, warped autocorrelation and the noise-shaping quantizer), all byte-identical to the scalar code, plus runtime dispatch to AVX2/FMA, AVX and SSE2 on x86 and NEON on aarch64. Release 1.1.0 removed 15-20% of the encoder's executed instructions without changing output. Its biggest wall-clock win is frame-parallel encoding across threads, which libopus does not do within one stream. Its CELT path also skips some of libopus's VBR and tonality analysis.

## What it costs

- Uses unsafe code in its SIMD kernels, listed in UNSAFE.md; upstream opus-rs is forbid(unsafe_code)
- Frame-parallel output is not byte-identical to serial encoding (VBR chunk seams), though PEAQ-neutral by the project's measure

## Problems with the evidence

- The README and docs/benchmarks.md report very different libopus speeds on the same CPU (SILK 145× vs 390× realtime), at different bitrates (16 vs 24 kb/s) and with different harnesses; neither explains the gap
- The README's libopus column was measured alongside rusty-opus 1.0.0 (October 2026) and not re-run, while the SILK row for rusty-opus is from 1.1.0
- The README's libopus version and build are not stated
- The single-thread CELT lead comes with less VBR and tonality analysis, so it is not a like-for-like encode
- Apart from one third-party binding's run, no independent measurement found; upstream opus-rs now reports its own encoder at 0.805 of libopus's time on an AMD Zen 5
- A third-party Bun and Node.js binding (bun-rusty-opus 0.2.5, built on a patched vendored copy of rusty-opus) timed 10 s of 48 kHz stereo sine at a matched 64 kb/s on a shared 1.5-CPU VM against @discordjs/opus 0.11.0 (libopus): encoding was 1.49x to 1.52x faster, matching the README's CELT figure, but decoding was slower (0.89x to 0.93x), for 1.31x to 1.35x overall; binding overhead is included on both sides.

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-10</summary>

> at `libopus` quality and up to 1.6× its single-thread encode speed.
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/README.md)

> Single-thread encode on an Intel i7-14650HX (AVX2), CPU time, pinned, interleaved runs,
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/README.md)

> | CELT — 48 kHz speech, 32 kb/s | 436× realtime | 291× | 1.50× faster |
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/README.md)

> | CELT — 48 kHz stereo music, 128 kb/s | 213× realtime | 133× | 1.60× faster |
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/README.md)

> | SILK — 16 kHz VoIP speech, 16 kb/s | 155× realtime | 145× | 1.07× faster |
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/README.md)

> The `libopus` column was measured alongside 1.0.0 and was not re-run.
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/README.md)

> Two comparison profiles, both on an i7-14650HX (24 threads), Windows.
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> of best-of-7 for us; libopus is FFmpeg 8.1.2 `-c:a libopus -benchmark`, slope-corrected (60 s − 30 s) to strip process startup.
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> | CELT — music @128k | 262× | 143× | **1.8× faster** ⚠ | — |
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> | SILK — speech @24k | 135× | 390× | 2.9× slower | **878×** |
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> | Hybrid — speech @32k | 114× | 309× | 2.7× slower | — |
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> Our CELT is faster single-thread but our VBR is currently effectively CBR and does less tonality/VBR analysis
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> **Single-thread on speech we're ~2.9× behind** — libopus's NSQ inner loop and fixed-point macros are hand-written assembly; our kernels are pure-Rust AVX2.
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> end-to-end **`rff -c:a opus` is ~3× faster than `ffmpeg -c:a libopus` wall-clock** (85 vs 255 ms on 60 s speech)
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> Single-thread encode, i7-14650HX (Windows, AVX2). All encoders are run as processes on a 300 s and a 150 s clip and reported as the slope `t(300 s) − t(150 s)`, so process start-up and file I/O cancel.
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> Upstream `restsend/opus-rs` v0.1.23 had x86 AVX2 for pitch/PVQ/comb but **scalar** for the three SILK kernels we vectorized, and **no parallelism**.
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> 1.1.0 changes no output (same packets, same decoded samples) and removes 15–20% of the encoder's executed instructions and 8–16% of the decoder's
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/docs/benchmarks.md)

> channel = "1.98.0"
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/rust-toolchain.toml)

> `unsafe` is confined to documented SIMD kernels
>
> — [github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f89905…](https://github.com/Remade-With-Rust/rusty-opus/blob/74209ce21a0032499f899055d6562a89312453ba/README.md)

> Measured with `bench/bench.mjs` (10 s of 48 kHz stereo sine, 20 ms frames, 500 frames, best of 3 rounds).
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> Host: the assistant's Linux VM, shared 1.5 CPU, x86_64, portable (non-native) release build.
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> | @ndqp/bun-rusty-opus (v0.2.5) | ~60 ms | ~25 ms | ~84 ms |
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> | @discordjs/opus 0.11.0 (libopus) | ~89 ms | ~22 ms | ~111 ms |
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> Across runs: **encode 1.49–1.52x faster, decode 0.89–0.93x (slower), overall 1.31–1.35x**.
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

> v0.2.0's vendored-fork patches (below) to ~28 ms
>
> — [github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef2…](https://github.com/nemesisqp/bun-rusty-opus/blob/01086b4d40feb3920812b8eef28791c1d5879e6e/docs/PERFORMANCE.md)

</details>
