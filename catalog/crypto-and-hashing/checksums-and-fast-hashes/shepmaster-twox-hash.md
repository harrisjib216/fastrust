# twox-hash (xxHash64, XXH3)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Checksums and fast hashes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust xxHash (XXH32, XXH64, XXH3) that matches the C library; its only published win over a std hasher is a 2017 table against SipHash-2-4.

| | |
|---|---|
| **Beats** | std::hash::SipHasher (SipHash-2-4, deprecated since Rust 1.13) in the 2017 README tables; std's DefaultHasher has been SipHash-1-3 since then, and crc32fast was never compared |
| **Claimed result** | twox-hash 1.0 tables, XXHash64 vs SipHasher: 1 byte 38 vs 52 MB/s (73%), 4 bytes 148 vs 210 MB/s (70%), 16 bytes 615 vs 615 MB/s, 32 bytes 1391 vs 914 MB/s (152%), 1024 bytes 6206 vs 1565 MB/s (397%), 1048576 bytes 7564 vs 1592 MB/s (475%); XXHash32 at 1048576 bytes 4127 MB/s (259%). Current comparison, against the C reference only, one-shot hashing of buffers from 256 KiB to 4 MiB on an AMD Ryzen 9 3950X: XXH64 16.7 vs 16.6 GiB/s, XXH3-64 57.7 GiB/s vs 57.2 GiB/s for C built with AVX2 and 25.8 GiB/s for the default C build. |
| **Workload** | 2017: Hasher::write of a byte buffer of 1 B to 1 MiB followed by finish, reusing one hasher across iterations. 2026: one-shot hashing of 256 KiB to 4 MiB buffers, Rust vs the C reference without LTO. |
| **Metric** | throughput |
| **Hardware** | Not stated for the 2017 tables; 2026 C comparison: AMD Ryzen 9 3950X (x86_64) and Apple M1 Max (aarch64) |
| **Toolchain** | 2017: nightly #[bench] (test crate), rustc version not stated; 2026: rustc 1.99.0, C built with MSVC 19.51 and Apple clang 21, no LTO |
| **Measured** | 2017-04 |
| **Last commit** | 2026-10-04 |
| **Platforms** | Any Rust target, no_std without the std feature; XXH3 picks AVX2 or SSE2 on x86_64 and NEON on aarch64 at runtime when std is enabled |
| **Install** | cargo add twox-hash |
| **Links** | [repository](https://github.com/shepmaster/twox-hash) · [documentation](https://docs.rs/twox-hash) · [benchmark](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/README.md) |

## Verdict

The only published comparison with a std hasher is from 2017: XXH64 up to 4.75x faster than SipHasher from 32 bytes up and slower than it at 1 and 4 bytes. That baseline was already not std's default, the table was dropped from the README in 2024, and today's benchmarks compare the crate only with the C reference, which it matches.

**Why tier C:** First-party README table; the nightly #[bench] code is in the repository at that commit, but no CPU, OS or rustc version is stated. The current C comparison names the CPUs and rustc but does not measure a Rust default.

## Use it when

- Fingerprinting or checksumming large buffers or files where you control the format: content-addressed caches, deduplication, change detection
- You need output identical to the C xxHash library (XXH64 or XXH3) from Rust without a C toolchain

## Skip it when

- HashMap keys: the 2017 table shows XXH64 slower than SipHasher at 1 and 4 bytes; small-key hashers such as foldhash or rapidhash are built for that case
- The format specifies CRC-32 (zip, gzip, PNG) or you need error-detection guarantees: use crc32fast
- Inputs come from an attacker: xxHash is not designed to resist HashDoS, so keep SipHash or use a random seed at minimum

## How it is fast

XXH64 keeps four 64-bit accumulators and consumes 32 bytes per round with a multiply, rotate and multiply per lane, so the work per byte is a few instructions instead of SipHash's ARX rounds. XXH3 processes 64-byte stripes against a 192-byte secret with 32x32-to-64-bit multiplies that map onto SSE2, AVX2 and NEON vectors, and has dedicated short-input paths for 0 to 240 bytes.

## What it costs

- Not a cryptographic hash and not HashDoS-resistant with a fixed seed
- XXH3's SIMD paths need the std feature for runtime CPU detection; no_std builds use the scalar path unless target features are set at compile time
- MSRV 1.81

## Problems with the evidence

- The SipHasher numbers date from twox-hash 1.0 in 2017 and measure SipHash-2-4, not std's DefaultHasher (SipHash-1-3); the table was removed from the README in October 2024
- The 2017 benchmark reuses one hasher across iterations without resetting it, so small sizes measure streaming writes rather than hashing a fresh key
- No published comparison with crc32fast or with a current DefaultHasher; the 2026 comparison is only against the C reference
- In the 2026 table the default C build uses SSE2 while the Rust crate detects AVX2 at runtime, which explains Rust's 57.7 vs 25.8 GiB/s; against C built with AVX2 they are equal

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-05</summary>

> |   Bytes | SipHasher (MB/s) | XXHash (MB/s) | Ratio |
>
> — [github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a0…](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/README.md)

> |       1 |               52 |            38 |   73% |
>
> — [github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a0…](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/README.md)

> |       4 |              210 |           148 |   70% |
>
> — [github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a0…](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/README.md)

> |      16 |              615 |           615 |  100% |
>
> — [github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a0…](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/README.md)

> |      32 |              914 |          1391 |  152% |
>
> — [github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a0…](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/README.md)

> |    1024 |             1565 |          6206 |  397% |
>
> — [github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a0…](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/README.md)

> | 1048576 |             1592 |          7564 |  475% |
>
> — [github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a0…](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/README.md)

> |   Bytes | SipHasher (MB/s) | XXHash32 (MB/s) | Ratio |
>
> — [github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a0…](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/README.md)

> | 1048576 |             1592 |            4127 |  259% |
>
> — [github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a0…](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/README.md)

> use std::hash::{Hasher,SipHasher};
>
> — [github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a0…](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/src/bench.rs)

> hasher.write(&bytes);         hasher.finish()
>
> — [github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a0…](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/src/bench.rs)

> version = "1.0.1"
>
> — [github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a0…](https://github.com/shepmaster/twox-hash/blob/8d5449bce7bf1f89a82ca8aee6c4a01de4330c92/Cargo.toml)

> Tests compare calling [the reference implementation in C](https://xxhash.com) against equivalent functions in this crate. No link-time optimization (LTO) is used, so the C performance numbers have additional overhead for each function call.
>
> — [github.com/shepmaster/twox-hash/blob/0222275b9e2faaa0a09eead8057753…](https://github.com/shepmaster/twox-hash/blob/0222275b9e2faaa0a09eead8057753609ff891d1/comparison/README.md)

> | Implementation | Throughput (GiB/s) | |----------------|--------------------| | Rust           | 16.7               | | C              | 16.6               |
>
> — [github.com/shepmaster/twox-hash/blob/0222275b9e2faaa0a09eead8057753…](https://github.com/shepmaster/twox-hash/blob/0222275b9e2faaa0a09eead8057753609ff891d1/comparison/README.md)

> | Implementation | Throughput (GiB/s) | |:---------------|-------------------:| | Rust           |               57.7 | | C              |               25.8 | | C (scalar)     |               14.4 | | C (SSE2)       |               26.0 | | C (AVX2)       |               57.2 |
>
> — [github.com/shepmaster/twox-hash/blob/0222275b9e2faaa0a09eead8057753…](https://github.com/shepmaster/twox-hash/blob/0222275b9e2faaa0a09eead8057753609ff891d1/comparison/README.md)

> Compares the **speed** of hashing an entire buffer of data in one function call. Data sizes from 256 KiB to 4 MiB are tested.
>
> — [github.com/shepmaster/twox-hash/blob/0222275b9e2faaa0a09eead8057753…](https://github.com/shepmaster/twox-hash/blob/0222275b9e2faaa0a09eead8057753609ff891d1/comparison/README.md)

> | AMD Ryzen 9 3950X | 32 GiB | cl.exe 19.51.36260 |
>
> — [github.com/shepmaster/twox-hash/blob/0222275b9e2faaa0a09eead8057753…](https://github.com/shepmaster/twox-hash/blob/0222275b9e2faaa0a09eead8057753609ff891d1/comparison/README.md)

> Tests were run with `rustc 1.99.0 (b940084d7 2026-09-28)`.
>
> — [github.com/shepmaster/twox-hash/blob/0222275b9e2faaa0a09eead8057753…](https://github.com/shepmaster/twox-hash/blob/0222275b9e2faaa0a09eead8057753609ff891d1/comparison/README.md)

</details>
