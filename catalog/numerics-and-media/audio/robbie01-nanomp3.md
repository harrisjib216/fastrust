# nanomp3 (pure-Rust port of minimp3)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Safe, bit-exact Rust port of minimp3; 6% to 21% faster than minimp3's SIMD build on three streams on one Windows x86-64 machine.

| | |
|---|---|
| **Beats** | minimp3, the single-header C MP3 decoder behind the minimp3 and rmp3 crates, built from the upstream submodule with clang -O3 in its default SSE/NEON SIMD configuration (MP3-only, float output) |
| **Claimed result** | "Faster than minimp3." Throughput decoding in memory, MiB/s of MP3 input, nanomp3 vs minimp3 (SIMD) vs minimp3 (scalar): 48 kHz stereo, 320 kbps 76.0 vs 71.9 vs 67.8; 22 kHz MPEG-2, mixed bitrates 72.7 vs 60.3 vs 53.0; mode switching, short blocks 52.6 vs 47.5 vs 42.5. That is 1.06x, 1.21x and 1.11x minimp3's SIMD build (derived from page data) |
| **Workload** | Decoding three in-memory MP3 streams frame by frame to f32 PCM through each decoder's frame API: a real 48 kHz, 320 kbps joint-stereo recording, minimp3's 22.05 kHz MPEG-2 all-bitrates conformance vector, and its mono/short-block/intensity-stereo vector. |
| **Metric** | decode throughput (MiB/s of MP3 input, higher is better) |
| **Hardware** | x86-64 (CPU not stated) |
| **OS** | Windows |
| **Toolchain** | minimp3 built with clang -O3 through the cc crate, with -ffp-contract=off and -ftrivial-auto-var-init=zero; rustc version not stated; nanomp3 with its default wide SIMD feature |
| **Measured** | 2026-09-28 |
| **Last commit** | 2026-10-07 |
| **Platforms** | Any Rust target; no_std (the frame decoder needs no allocator); explicit SIMD through the wide crate, falling back to auto-vectorized plain arrays; MSRV 1.89 (1.80 without wide) |
| **Install** | cargo add nanomp3 (or nanomp3-core for the frame decoder alone) |
| **Links** | [repository](https://github.com/robbie01/nanomp3) · [documentation](https://docs.rs/nanomp3) · [benchmark](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/README.md) |

## Verdict

The README's own table supports 'faster than minimp3', but narrowly: 76.0 vs 71.9 MiB/s on real 320 kbps stereo music (about 1.06x), 52.6 vs 47.5 on short blocks (about 1.11x) and 72.7 vs 60.3 on 22 kHz MPEG-2 (about 1.21x). It is one unnamed Windows x86-64 machine with no rustc version, two of the three inputs are conformance vectors, and the README did not time ARM64; an independent October 2026 comparison on an Apple M2 Pro found minimp3 about twice as fast as nanomp3 0.2 (4.30 vs 8.54 ns/sample).

**Why tier B:** The README's numbers are first-party with the Criterion harness in the repository but no CPU or rustc version; an independent downstream user (nanoaudio) timed nanomp3 0.2 against minimp3 on ARM64 with stated hardware, compiler and method, and got the opposite result to the README's x86-64 run.

## Use it when

- You decode MP3 (or MP1/MP2) and want pure Rust, no unsafe and no C toolchain, with output identical to minimp3
- You use the minimp3 or rmp3 bindings today and want gapless playback, sample-accurate seeking and tag skipping from the same decoder in Rust

## Skip it when

- You need a measured speedup on ARM64 or WebAssembly: only Windows x86-64 was timed
- Decode speed is the reason to switch: on the real 320 kbps music file the lead over minimp3's SIMD build is about 6%

## How it is fast

nanomp3 is a line-for-line port of minimp3 that keeps its output bit-identical, then adds SIMD kernels through the wide crate in which each lane does exactly the scalar arithmetic. minimp3's own SSE/NEON build gives up bit-exactness and is still a little slower in the published run. Version 0.1 of the port was slower than both minimp3 builds (55.7 MiB/s on the 320 kbps file), so the lead comes from the 0.2 SIMD work rather than from the port itself.

## What it costs

- A young port (0.2.0, September 2026) with a short track record, though tested bit for bit against minimp3 and differentially fuzzed
- Without the wide feature the kernels rely on auto-vectorization and run a few percent slower

## Problems with the evidence

- One run on one machine; the CPU, the rustc version and any variance are not stated
- Two of the three inputs are minimp3 conformance vectors rather than typical music files
- The C reference is built with -ftrivial-auto-var-init=zero, which minimp3 is not normally built with; nanomp3 zeroes the same per-frame scratch memory, so both sides pay for it
- The README notes that its prose was written with an LLM and is due for a rewrite
- nanoaudio, an audio library whose MP3 decoder is built on nanomp3 (not a competitor), compared decoders in October 2026 on an Apple M2 Pro with rustc 1.99, median of 11 runs decoding a 128 kbit/s stereo file in memory to i16: nanomp3 0.2 took 8.54 ns/sample against 4.30 for minimp3's C code through the minimp3 0.6 crate, so on ARM64 minimp3 was about 2x faster; the C build flags of that crate differ from nanomp3's own harness.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-10</summary>

> **Faster than minimp3.** SIMD kernels (via [`wide`](https://crates.io/crates/wide)) are written so each lane does exactly the scalar arithmetic, so the speedup doesn't cost bit-exactness. Upstream's own SIMD build doesn't manage that.
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/README.md)

> Throughput decoding in memory, in MiB/s of MP3 input (higher is better; Windows, x86-64, both C builds compiled with clang `-O3`):
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/README.md)

> | | nanomp3 | minimp3 (SIMD) | minimp3 (scalar) | nanomp3 0.1 |
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/README.md)

> | 48 kHz stereo, 320 kbps | **76.0** | 71.9 | 67.8 | 55.7 |
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/README.md)

> | 22 kHz MPEG-2, mixed bitrates | **72.7** | 60.3 | 53.0 | 40.6 |
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/README.md)

> | mode switching, short blocks | **52.6** | 47.5 | 42.5 | 32.6 |
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/README.md)

> Run `cargo bench -p nanomp3-parity` to reproduce.
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/README.md)

> Output is identical, bit for bit, to upstream's reference build on every one of its conformance vectors, and the reader behaves exactly like `minimp3_ex`. CI checks this on x86-64 and ARM64.
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/README.md)

> Without it, the same kernels run on plain arrays and rely on LLVM's auto-vectorizer (a few percent slower, no dependencies).
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/README.md)

> // Real music: MPEG-1, 48 kHz, joint stereo, 320 kbps.
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/parity/benches/decode.rs)

> ("lsf_22k", std::fs::read(root.join("minimp3/vectors/M2L3_bitrate_22_all.bit")).unwrap()),
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/parity/benches/decode.rs)

> // Upstream defaults with SSE/NEON intrinsics; for benchmarks, not bit-exact.     ("simd_f32", &["MINIMP3_ONLY_MP3", "MINIMP3_FLOAT_OUTPUT"]),
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/parity/build.rs)

> .flag_if_supported("-ftrivial-auto-var-init=zero")
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/parity/build.rs)

> *(I’m aware that Claude-prose is grating to read, and I empathize with such concerns. A README rewrite is on the horizon. Please enjoy the library in the meantime.)*
>
> — [github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5…](https://github.com/robbie01/nanomp3/blob/75f63e3c1192b85dc46fbd3ac43f413ba5c73fad/README.md)

> - Host: Apple M2 Pro, macOS-27.0.1 (`aarch64-apple-darwin`), rustc 1.99.0 (b940084d7 2026-09-28).
>
> — [github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e…](https://github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e25008300a3f2/docs/benchmarks.md)

> Every decoder starts from the encoded file in memory, parses its container, and writes interleaved `i16`.
>
> — [github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e…](https://github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e25008300a3f2/docs/benchmarks.md)

> |  | nanomp3 0.2 (frame decoder) | 8.54 | 1.00× | 22.3 KiB state | bit-exact |
>
> — [github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e…](https://github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e25008300a3f2/docs/benchmarks.md)

> |  | minimp3 (C, through minimp3 0.6) | 4.30 | 0.50× | 6.5 KiB state | off by up to 1 LSB, SNR 109 dB |
>
> — [github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e…](https://github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e25008300a3f2/docs/benchmarks.md)

</details>
