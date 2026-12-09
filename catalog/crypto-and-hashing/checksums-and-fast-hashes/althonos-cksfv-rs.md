# cksfv.rs (Rust reimplementation of the cksfv SFV checker)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Drop-in Rust cksfv that hashes a 1.6 GiB file 12.59x faster than the C original by using crc32fast's carry-less-multiply CRC32.

| | |
|---|---|
| **Beats** | The C cksfv tool (the binary packaged by Arch Linux), which computes CRC32 with a byte-at-a-time table |
| **Claimed result** | Hash a 1.6GiB file: cksfv 4.376 s vs 387.9 ms (stable) and 347.6 ms (nightly, all features), '12.59 ± 0.56 times faster'; check against the .sfv: 4.672 s vs 300.4 ms, '15.55 ± 0.72 times faster' |
| **Workload** | Generate and verify an SFV (CRC32) listing for one 1.6 GiB video file, 10 hyperfine runs each |
| **Metric** | Wall-clock time (hyperfine mean) |
| **Hardware** | Intel i7-8550U |
| **OS** | Arch Linux (implied by the packaged cksfv binary) |
| **Toolchain** | Rust stable and nightly via cargo run --release (versions not stated) |
| **Measured** | 2019-12 |
| **Last commit** | 2023-10-03 |
| **Platforms** | Any Rust target; the CLI mirrors cksfv's options |
| **Install** | cargo install cksfv |
| **Links** | [repository](https://github.com/althonos/cksfv.rs) · [documentation](https://docs.rs/cksfv) · [benchmark](https://github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e75dffc2/README.md) |

## Verdict

hyperfine on a 1.6 GiB file has the C cksfv at 4.376 s and the Rust port at 387.9 ms (347.6 ms with mmap on nightly), 12.59x faster; verifying against an .sfv listing is 15.55x faster. The gap comes from crc32fast's PCLMULQDQ-based CRC32 against the original's table-driven loop, which is a well-known and durable difference, and the C tool has not changed its CRC code since. The Rust timings even include `cargo run` overhead. The numbers are from December 2019 on one laptop with a warm page cache, and only one large file was tested.

**Why tier C:** First-party hyperfine output with the exact command lines and the CPU named; rustc versions, the C cksfv version and the date are not stated.

## Use it when

- You script around cksfv and want the same CLI and .sfv format, much faster on large files

## Skip it when

- You only need a CRC32 of a file: any crc32fast-based tool or a library call does the same
- You want a stronger integrity check than CRC32 (use SHA-256 or BLAKE3 manifests)

## How it is fast

Delegates CRC32 to crc32fast, which uses PCLMULQDQ folding (several bytes per cycle) instead of cksfv's one-byte-per-step lookup table; an optional feature memory-maps the file instead of reading it through a buffer.

## What it costs

- The README's 'multithreading for several files' item is an unchecked roadmap entry, so files are still hashed one at a time

## Problems with the evidence

- Single 1.6 GiB file with a warm page cache; cold-disk runs would be I/O bound and the gap would shrink
- Rust and C cksfv versions and the benchmark date are not stated (the numbers date from the initial December 2019 commit)
- The mmap feature depends on the unmaintained memmap crate

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Benchmark where conducted using a 1.6GiB file using the `cksfv` binary distributed with ArchLinux, or this program compiled with either stable or nightly Rust, running [`hyperfine`](https://github.com/sharkdp/hyperfine), on an [Intel i7-8550U CPU](https://en.wikichip.org/wiki/intel/core_i7/i7-8550u):
>
> — [github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e…](https://github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e75dffc2/README.md)

> Benchmark #1: cksfv test.mkv   Time (mean ± σ):      4.376 s ±  0.120 s
>
> — [github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e…](https://github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e75dffc2/README.md)

> Benchmark #2: cargo +stable run --release -- test.mkv   Time (mean ± σ):     387.9 ms ±   9.3 ms
>
> — [github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e…](https://github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e75dffc2/README.md)

> Benchmark #4: cargo +nightly run --all-features --release test.mkv   Time (mean ± σ):     347.6 ms ±  12.3 ms
>
> — [github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e…](https://github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e75dffc2/README.md)

> 12.59 ± 0.56 times faster than 'cksfv test.mkv'
>
> — [github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e…](https://github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e75dffc2/README.md)

> Benchmark #1: cksfv -f test.sfv   Time (mean ± σ):      4.672 s ±  0.102 s
>
> — [github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e…](https://github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e75dffc2/README.md)

> Benchmark #4: cargo +nightly run --all-features --release -- -f test.sfv   Time (mean ± σ):     300.4 ms ±  12.4 ms
>
> — [github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e…](https://github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e75dffc2/README.md)

> 15.55 ± 0.72 times faster than 'cksfv -f test.sfv'
>
> — [github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e…](https://github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e75dffc2/README.md)

> use crc32fast::Hasher;
>
> — [github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e…](https://github.com/althonos/cksfv.rs/blob/5049f167a21cb856eabc52004aa4db97e75dffc2/src/lib.rs)

</details>
