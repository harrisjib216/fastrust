# Claxon (pure-Rust FLAC decoder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Audio](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Pure-Rust FLAC decoder that claims libFLAC-like speed; its 2018 measurement has it 10% slower than libFLAC 1.3.2.

| | |
|---|---|
| **Beats** | libFLAC 1.3.2, the reference implementation, through its flac -d command-line decoder |
| **Claimed result** | Decode time normalized to libFLAC 1.3.2: Claxon 1.10 ± 0.01, libFLAC 1.00 ± 0.01 (11 runs, five files); README: "Its performance is similar to the reference decoder"; Claxon decodes at about 0.91x libFLAC's speed (derived from page data) |
| **Workload** | Decoding five real-world FLAC files to WAV with Claxon's decode example and with flac -d, alternating, 11 rounds, CPU governor set to performance. |
| **Metric** | wall time relative to libFLAC (mean ± propagated standard deviation, lower is faster) |
| **Hardware** | Intel Skylake Core i7 (model not stated) |
| **Toolchain** | Rust 1.26.0, RUSTFLAGS="-C target-cpu=native -C codegen-units=1 -g"; libFLAC 1.3.2 (build not stated) |
| **Measured** | 2018-08-31 |
| **Last commit** | 2025-12-03 |
| **Platforms** | Any Rust target; pure Rust with no SIMD intrinsics |
| **Install** | cargo add claxon |
| **Links** | [repository](https://github.com/ruuda/claxon) · [documentation](https://docs.rs/claxon) · [benchmark](https://github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036dd/readme.md) |

## Verdict

Claxon claims only to be similar in speed to libFLAC, and its one published measurement has it 10% slower (1.10 ± 0.01 of libFLAC's time decoding five files to WAV). So it is not faster than the default. The figure is from August 2018, on Rust 1.26 and libFLAC 1.3.2, and has not been re-run since.

**Why tier C:** First-party. The script that produced the number is in the repository and the build flags are stated, but the five 'real-world' files came from the author's own collection and the CPU is given only as a Skylake i7.

## Use it when

- You want a small, fuzzed, pure-Rust FLAC decoder with no C dependency and can accept about 10% more decode time than libFLAC
- You need to verify or analyse FLAC streams in Rust where decode throughput is not the bottleneck

## Skip it when

- You want a decoder faster than libFLAC: Claxon has never published one
- You build with Cargo's default codegen units and cannot set codegen-units=1, which the README says can cost up to 45%
- You need a maintained crate: the last release was in 2020

## How it is fast

Claxon is written in high-level Rust shaped so that LLVM can generate tight code, rather than libFLAC's hand-vectorized C. Its speed tracks the compiler: the README's earlier table had Claxon at 1.13 of libFLAC's time, and the author credits the LLVM upgrade in Rust 1.25 for the move to 1.10. Building with more than one codegen unit costs as much as 45%.

## What it costs

- Decode only, no encoding
- No seeking API
- Samples are always returned as i32

## Problems with the evidence

- The only measurement is from August 2018, on Rust 1.26.0 against libFLAC 1.3.2; both compilers and libFLAC (now 1.5) have changed since
- The five test files are whatever was in the author's testsamples/extra directory and are not identified; the decode example used for timing only accepts 16-bit stereo files, so 24-bit and mono decoding were not measured
- Compiled with target-cpu=native; a portable build may differ
- Both sides write WAV files to disk, but through different code (the flac tool, and Claxon's example using hound), so the timing includes I/O and WAV writing
- No independent comparison with libFLAC was found; the competing nanoaudio library's October 2026 benchmark (Apple M2 Pro, rustc 1.99, median of 11 runs, a level-5 44.1 kHz stereo 16-bit file decoded in memory to i16) timed Claxon 0.4 at 9.04 ns/sample, faster than nanoaudio-flac (12.6) but 1.38x slower than Symphonia 0.6 (6.55), so Claxon is no longer the fastest pure-Rust FLAC decoder.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> Claxon is a FLAC decoder written in pure Rust. It has been fuzzed and verified against the reference decoder for correctness. Its performance is similar to the reference decoder.
>
> — [github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036…](https://github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036dd/readme.md)

> These are the times to decode 5 real-world FLAC files to wav, average and standard deviation of 11 runs, normalized to version 1.3.2 of the [reference implementation][ref-flac]. Measurements were done on a Skylake i7. Claxon was compiled with Rust 1.26.0.
>
> — [github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036…](https://github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036dd/readme.md)

> | Claxon  | 1.10 ± 0.01      |
>
> — [github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036…](https://github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036dd/readme.md)

> | libflac | 1.00 ± 0.01      |
>
> — [github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036…](https://github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036dd/readme.md)

> Note that for decent performance, Claxon should be compiled with `-C codegen-units=1` on Rust ≥ 1.24.0. Not passing this `RUSTFLAG` can cause as much as a 45% increase in running time.
>
> — [github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036…](https://github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036dd/readme.md)

> | Claxon  | 1.13 ± 0.03      |
>
> — [github.com/ruuda/claxon/blob/895e62594ec3021215f064e3d49e9e2df2c7d3…](https://github.com/ruuda/claxon/blob/895e62594ec3021215f064e3d49e9e2df2c7d370/readme.md)

> export RUSTFLAGS="-C target-cpu=native -C codegen-units=1 -g"
>
> — [github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036…](https://github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036dd/tools/benchmark_against_libflac.sh)

> flac -d testsamples/extra/*.flac 2> /dev/null
>
> — [github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036…](https://github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036dd/tools/benchmark_against_libflac.sh)

> The benchmark script will also use these files for benchmarking.
>
> — [github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036…](https://github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036dd/testsamples/readme.md)

> assert!(reader.streaminfo().bits_per_sample == 16);
>
> — [github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036…](https://github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036dd/examples/decode.rs)

> Samples are now always `i32`. This is both simpler and faster.
>
> — [github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036…](https://github.com/ruuda/claxon/blob/5fcd0c1cf66fd182cd21360d8a630312f27036dd/changelog.md)

> - Host: Apple M2 Pro, macOS-27.0.1 (`aarch64-apple-darwin`), rustc 1.99.0 (b940084d7 2026-09-28).
>
> — [github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e…](https://github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e25008300a3f2/docs/benchmarks.md)

> | FLAC, 44.1 kHz stereo 16-bit, level 5 | nanoaudio-flac | 12.6 | 1.00× | 36.7 KiB state | bit-exact |
>
> — [github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e…](https://github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e25008300a3f2/docs/benchmarks.md)

> |  | claxon 0.4 | 9.04 | 0.72× | 34.0 KiB heap | bit-exact |
>
> — [github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e…](https://github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e25008300a3f2/docs/benchmarks.md)

> |  | symphonia 0.6 | 6.55 | 0.52× | 131.8 KiB heap | bit-exact |
>
> — [github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e…](https://github.com/AlixANNERAUD/nanoaudio/blob/9fcda1cff56e4d10134c4753e69e25008300a3f2/docs/benchmarks.md)

</details>
