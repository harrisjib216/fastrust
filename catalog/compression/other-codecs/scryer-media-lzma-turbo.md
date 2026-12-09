# lzma-turbo (LZMA, LZMA2 and .xz codec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (with 7-Zip's assembly decode loops on x86_64 and aarch64)` · `Apache-2.0` · 🟢 active

> Port of 7-Zip's LZMA/LZMA2/.xz codec; compresses about 1.9x faster than xz at identical output and decodes at 7-Zip speed, 1.5-3x faster than other Rust LZMA crates.

| | |
|---|---|
| **Beats** | xz 5.8.4 (XZ Utils), and the Rust crates liblzma 0.4.8 (bindings to XZ Utils), lzma-rust2 0.20.1 and lzma-rs 0.3.0; 7-Zip 26.04 as the speed reference |
| **Claimed result** | Geometric mean of reference time / lzma-turbo time, 16 threads: vs xz decode 1.10 (Sapphire Rapids) and 1.82 (Graviton4), encode 1.87 and 1.94, peak memory 0.86 and 0.88; vs 7-Zip decode 1.00. Single-threaded decode vs lzma-rust2 1.46 and 1.53, vs liblzma 1.08 and 1.91, vs lzma-rs 2.83 and 3.01; encode vs lzma-rust2 2.54 and 2.48. With every thread it decodes the same .xz files 11 to 19x faster than lzma-rust2. |
| **Workload** | 256 MiB payloads: .xz, raw LZMA2 and .lzma decoding and encoding at presets 1, 5 and 9 on 1 to all threads, with branch and delta filters |
| **Metric** | wall time, CPU time and peak RSS ratios (median of 3 after 1 warm-up) |
| **Hardware** | Intel Xeon Platinum 8488C (Sapphire Rapids, AWS c7i.4xlarge, 16 threads) and AWS Graviton4 (c8g.4xlarge, 16 threads) |
| **OS** | Linux |
| **Toolchain** | rustc 1.97.1, release profile, default features (asm loops, crc-turbo 1.11.0, aws-lc-rs SHA-256); xz built from the 5.8.4 source release |
| **Measured** | 2026-11-08 |
| **Last commit** | 2026-12-04 |
| **Platforms** | x86_64 and aarch64 with assembly; any target with the Rust port; no_std decoder; wasm32 |
| **Install** | cargo add lzma-turbo |
| **Links** | [repository](https://github.com/scryer-media/lzma-turbo) · [documentation](https://docs.rs/lzma-turbo) · [benchmark](https://github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3253a221426831/docs/benchmarks.md) |

## Verdict

On two idle 16-thread cloud machines it compresses about 1.9x faster than xz at the same output size and decodes as fast as 7-Zip; decoding gains over xz are small on x86 (1.10 geomean) and large on Graviton4 (1.82). Single-threaded decoding beats lzma-rust2 by about 1.5x and lzma-rs by about 3x. The README lists the rows where it loses.

**Why tier A:** Harness in the repository (bench/lzma-turbo-bench, fleet profile), rustc 1.97.1, named CPUs and instance types, 3 timed repeats after a warm-up, per-row wall, CPU and memory tables, and output sizes checked equal.

## Use it when

- You compress .xz or LZMA2 from Rust and want xz-sized output faster
- You decode .xz on aarch64, where xz trails 7-Zip's assembly loop by up to 1.9x

## Skip it when

- Your .xz files are single-block streams and you decode on x86: the gain over xz is around 5%
- You need no C compiler and cannot enable native-crypto

## How it is fast

It ports the LZMA SDK including Igor Pavlov's hand-written assembly decode loop and match-finder, decodes multi-block LZMA2/.xz streams on several threads, and compresses independent blocks in parallel with the SDK's encoder, so the bytes match the SDK.

## What it costs

- Default build links AWS-LC for SHA-256, which needs a C compiler
- Parallel block encoding needs a block size and uses more memory than one stream

## Problems with the evidence

- First-party numbers, though with the full per-row data published
- Decoding through the armthumb and sparc filters on Sapphire Rapids and the all-threads .7z decode are slightly slower than the references
- Parallel decoding needs streams written in independent blocks

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> Measured with lzma-turbo 0.10.3 against xz 5.8.4, 7-Zip 26.04 and the Rust libraries lzma-rust2 0.20.1, liblzma 0.4.8 and lzma-rs 0.3.0 on two idle machines, 2026-11-08. Each number is the reference's time or memory divided by lzma-turbo's, averaged (geometric mean) over every test that reference runs, so above 1.00 means lzma-turbo was faster or used less memory.  lzma-turbo decodes on several th…
>
> — [github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3…](https://github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3253a221426831/README.md)

> | CPU | threads | vs xz: decode | encode | peak memory | vs 7-Zip: decode | peak memory | vs lzma-rust2: decode | encode | vs liblzma: decode | encode | vs lzma-rs: decode | | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | | Sapphire Rapids | 16 | 1.10 | 1.87 | 0.86 | 1.00 | 1.08 | 1.46 | 2.54 | 1.08 | 2.53 | 2.83 | | Graviton4 | 16 | 1.82 | 1.94 | 0.88 | 1.00 |…
>
> — [github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3…](https://github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3253a221426831/README.md)

> - Decoding matches 7-Zip's speed. Against xz it is level to 1.16x on   Sapphire Rapids (3.3x through the 64-byte delta filter) and 1.4 to 1.9x   on Graviton4. - Compressing is 1.4 to 3.0x faster than xz, lzma-rust2 and liblzma at   every preset, thread count and filter, and the output is the same size. - Against the Rust libraries, single-threaded decoding is 1.4 to 1.7x faster   than lzma-rust2 a…
>
> — [github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3…](https://github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3253a221426831/README.md)

> Current measurements of lzma-turbo 0.10.3 against xz 5.8.4, 7-Zip 26.04 and three Rust libraries: lzma-rust2 0.20.1, liblzma (the `liblzma` crate 0.4.8 over XZ Utils) and lzma-rs 0.3.0, on two CPUs. Taken 2026-11-08 with the fleet harness in `bench/lzma-turbo-bench` (`--profile fleet`, 3 timed repeats after 1 warm-up, medians, 256 MiB payloads). How to reproduce a meas…
>
> — [github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3…](https://github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3253a221426831/docs/benchmarks.md)

> Build: `lzma-turbo` 0.10.3 default features (`asm` loops, `crc-turbo` 1.11.0, `aws-lc-rs` 1.18.1 SHA-256), release profile, rustc 1.97.1. The Rust libraries are built into the same `lzma-bench` binary with the versions in `Cargo.lock`, liblzma with its `parallel` feature. xz is built from the official 5.8.4 source release, and 7-Zip is the official 26.04 binary for each platform.
>
> — [github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3…](https://github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3253a221426831/docs/benchmarks.md)

> | column | CPU | threads | OS | 7-Zip build | | --- | --- | ---: | --- | --- | | Sapphire Rapids | Intel Xeon Platinum 8488C (Sapphire Rapids, AVX-512) | 16 | Linux, c7i.4xlarge | 7-Zip (z) 26.04 (x64) | | Graviton4 | AWS Graviton4 (Neoverse V2, SVE2) | 16 | Linux, c8g.4xlarge | 7-Zip (z) 26.04 (arm64) |
>
> — [github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3…](https://github.com/scryer-media/lzma-turbo/blob/3c7c68f329133fcc15e88c887f3253a221426831/docs/benchmarks.md)

</details>
