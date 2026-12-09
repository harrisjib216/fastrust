# minlz (S2 and MinLZ codecs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> Pure-Rust S2 (Snappy-compatible) and MinLZ codec whose decoder is reported 6x to 25x faster than Go's s2 per core, while its standard encoder is up to 2x slower.

| | |
|---|---|
| **Beats** | The Go reference implementation github.com/klauspost/compress/s2 v1.18.6 (AMD64 assembly, GOAMD64=v3), single-threaded |
| **Claimed result** | Decode (i9-14900K, single thread): 1 KB random 37.8 GiB/s (40597 MB/s) vs Go 6360 MB/s (6.4×); 10 KB random 103.8 GiB/s vs 5279 MB/s (21.1×); 100 KB text 69.8 GiB/s vs 5390 MB/s (13.9×). Standard encode: 10 KB text 18403 vs 27667 MB/s (0.67×), 100 KB repeated 15007 vs 32433 MB/s (0.46×). Better encode: 10 KB random 11383 vs 7259 MB/s (1.57×) but 100 KB text 8897 vs 10791 MB/s (0.82×). The README's table instead shows standard encode at 10 KB random as 8.2 GiB/s vs 23.1 GiB/s (0.36×), and the CLI claims 12-98x over Go's s2c/s2d. |
| **Workload** | Single-threaded block encode and decode of synthetic random, repeated, text and sequential inputs of 1 KB, 10 KB and 100 KB, Criterion for Rust and go test -bench -cpu=1 for Go, on the same machine. |
| **Metric** | throughput (MB/s and GiB/s) |
| **Hardware** | Intel Core i9-14900K |
| **OS** | Linux 6.12.41-gentoo |
| **Toolchain** | rustc 1.95.0, RUSTFLAGS="-C target-cpu=native", minlz 1.1.0; Go 1.25.3 with GOAMD64=v3 |
| **Measured** | 2026-05 |
| **Last commit** | 2026-06-25 |
| **Platforms** | All Rust targets; runtime AVX2 dispatch on x86_64 for the MinLZ decoder; MSRV 1.81 |
| **Install** | cargo add minlz |
| **Links** | [repository](https://github.com/KarpelesLab/minlz-rs) · [documentation](https://docs.rs/minlz) · [benchmark](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md) |

## Verdict

Decode is reported 6x to 25x faster than Go's s2, but standard-mode encode is 0.46x to 0.86x of Go, better-mode encode loses at 100 KB, and best-mode is a tie; the decode figures of 70 to 135 GiB/s are memcpy-class rates set against a Go harness that is not in the repository.

**Why tier C:** First-party; the Rust Criterion benches, CPU, OS, rustc 1.95.0 and RUSTFLAGS are given, but the Go bench_test.go it compares against is not published in the repository.

## Use it when

- Decode-heavy S2 or Snappy-compatible workloads in Rust such as caches, log decompression and streaming reads
- You need byte-for-byte S2 compatibility with Go's klauspost/compress/s2 from Rust

## Skip it when

- Encode-heavy pipelines in standard mode, where Go's s2 was 1.2x to 2.2x faster per core
- Plain Snappy, where the snap crate is the usual Rust default and was not compared

## How it is fast

The decoder skips zero-filling the destination (Vec::with_capacity plus set_len), replaces byte-by-byte overlapping copies with slice fills and doubling memmoves, and loads words with slice try_into. The encoders port klauspost's size-bucketed assembly loops (three hashes per iteration, repeat-first check) to bit-compatible Rust and can keep hash tables across calls in a stateful Encoder.

## What it costs

- The decode fast path uses a few unsafe blocks (documented as Miri-validated)
- The MinLZ dictionary format is crate-local and not interoperable with github.com/minio/minlz

## Problems with the evidence

- The Go harness (bench_test.go) named in BENCHMARKS.md is not in the repository, so the Go column cannot be reproduced from it
- Decode at 70 to 135 GiB/s per core on 1 KB to 100 KB blocks is cache-resident memcpy territory, and the Go decode column (about 5 GB/s on random data) is unusually low; how each side allocates the output buffer is not stated
- The README's encode table disagrees with BENCHMARKS.md (10 KB random standard encode 8.2 GiB/s vs 23.1 GiB/s in one, 17616 vs 24851 MB/s in the other)
- BENCHMARKS.md describes the 100 KB rows as DRAM-resident, but 100 KB fits in the i9-14900K's L2 cache
- Measured on minlz 1.1.0; the current release is 1.2.3
- No comparison with the snap crate or other Rust Snappy implementations

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> This document records the performance of the Rust implementation (`minlz`) against the Go reference (`github.com/klauspost/compress/s2`, v1.18.6).
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> - CPU: Intel Core i9-14900K
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> - OS: Linux 6.12.41-gentoo
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> - Rust: minlz 1.1.0 (rustc 1.95.0), `RUSTFLAGS="-C target-cpu=native"`
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> - Go: 1.25.3, `GOAMD64=v3` (enables AVX2)
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> Inputs are generated identically in both harnesses (see `benches/compression.rs` and `bench_test.go`).
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> | 1 KB | Random | 37.8 | 40597 | 6360 | **6.4×** |
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> | 10 KB | Random | 103.8 | 111442 | 5279 | **21.1×** |
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> | 100 KB | Text | 69.8 | 74970 | 5390 | **13.9×** |
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> | 10 KB | Text | 18403 | 27667 | 0.67× |
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> | 100 KB | Repeated | 15007 | 32433 | 0.46× |
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> | 10 KB | Random | 11383 | 7259 | **1.57×** |
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> | 100 KB | Text | 8897 | 10791 | 0.82× |
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> | 10 KB | Random | 17616 | 24851 | 0.71× |
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> is memory-bandwidth-bound at 70+ GiB/s for DRAM-resident inputs.
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> Skipping the `vec![0; n]` zero-fill of the destination buffer.
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/BENCHMARKS.md)

> | Standard | 10 KB | Random | 8.2 GiB/s | 23.1 GiB/s | 0.36× |
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/README.md)

> The S2 tools are cross-compatible with Go's s2c/s2d and offer 12-98x faster performance depending on the operation.
>
> — [github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a…](https://github.com/KarpelesLab/minlz-rs/blob/f59a64cac3a70b8fda63b4b46af40a8062f64acd/README.md)

</details>
