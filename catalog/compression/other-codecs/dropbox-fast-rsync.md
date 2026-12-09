# fast_rsync (pure-Rust librsync, MD4 format)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Pure-Rust librsync (MD4 format) whose SIMD signature calculation was 5.5x faster than the C library; deltas were only about 10% faster.

| | |
|---|---|
| **Beats** | librsync (C) through the librsync-rs bindings, legacy MD4 signature format |
| **Claimed result** | 4 MiB inputs, criterion median: signature 1.0696 ms (3.6519 GiB/s) vs librsync 5.8521 ms (683.51 MiB/s); diff with a 64KB edit 7.0596 ms vs 7.4649 ms; diff of random data 38.317 ms vs 42.758 ms; pathological 16 KiB diff 6.2550 ms vs 50.185 ms; apply 284.20 us vs 400.30 us. The README cites a 6X signature speedup with AVX2 and about 3-4X with only SSE2. Ratios: 5.5x, 1.06x, 1.12x, 8.0x and 1.41x (derived from page data). |
| **Workload** | Signature calculation, delta computation (64 KB edit, random data, a pathological many-collision input) and delta application on 4 MiB buffers in memory, from benches/rsync_bench.rs |
| **Metric** | time |
| **Hardware** | Intel Core i7-6820HQ @ 2.70GHz laptop (AVX2) |
| **Toolchain** | criterion; rustc version not stated |
| **Measured** | 2020-03 |
| **Last commit** | 2024-04-17 |
| **Platforms** | Any Rust target; SIMD on x86, x86-64 and aarch64 with runtime detection |
| **Install** | cargo add fast_rsync |
| **Links** | [repository](https://github.com/dropbox/fast_rsync) · [documentation](https://docs.rs/fast_rsync) · [benchmark](https://github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9589b1145/README.md) |

## Verdict

In Dropbox's 2020 criterion run, signature calculation on 4 MiB was 5.5x faster than librsync (1.0696 ms vs 5.8521 ms) and applying a delta 1.4x faster. Computing deltas, the usual hot path, was only 6% to 12% faster, which the README says itself; only the pathological many-collision case is 8x faster.

**Why tier C:** First-party: the criterion benchmark is in the repository and the CPU is named, but the rustc version, the librsync version and the OS are not, and the README calls the machine a noisy laptop.

## Use it when

- Generating many rsync signatures, where SIMD gives about 5.5x over librsync on AVX2
- You want librsync-compatible deltas without linking C, including on adversarial input that makes librsync slow

## Skip it when

- You need the BLAKE2 signature format; only legacy MD4 is supported
- Delta computation dominates: there it was within 12% of librsync
- You need integrity from the signature itself: MD4 is insecure and the README says to verify the output with a real hash

## How it is fast

The rolling checksum and the per-block MD4 hashes for signatures are computed several blocks at a time with SSE2/AVX2 or NEON, selected at runtime. Diffing uses std's HashMap for block lookup and detects inputs with many checksum collisions, and apply works directly on in-memory buffers.

## What it costs

- MD4 only, with no BLAKE2 signatures
- In-memory buffers rather than librsync's streaming job API

## Problems with the evidence

- Numbers are from 2020 on a laptop the README calls noisy; librsync's version is not stated
- In-memory, whole-buffer API comparison; no streaming or file I/O measured

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> These were taken on a noisy laptop with a `Intel(R) Core(TM) i7-6820HQ CPU @ 2.70GHz`. The source code is available in `benches/rsync_bench.rs`.
>
> — [github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9…](https://github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9589b1145/README.md)

> calculate_signature/fast_rsync::Signature::calculate/4194304                         time:   [1.0639 ms 1.0696 ms 1.0775 ms]                         thrpt:  [3.6253 GiB/s 3.6519 GiB/s 3.6716 GiB/s] calculate_signature/librsync::whole::signature/4194304                         time:   [5.8013 ms 5.8521 ms 5.9235 ms]                         thrpt:  [675.28 MiB/s 683.51 MiB/s 689.50 MiB/s]
>
> — [github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9…](https://github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9589b1145/README.md)

> The benchmark processor has AVX2 and sees a 6X speedup. Processors with only SSE2 (or with less fully-featured AVX) see a smaller speedup, about 3-4X.
>
> — [github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9…](https://github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9589b1145/README.md)

> diff (64KB edit)/fast_rsync::diff/4194304                         time:   [6.8681 ms 7.0596 ms 7.1953 ms] diff (64KB edit)/librsync::whole::delta/4194304                         time:   [7.4044 ms 7.4649 ms 7.5222 ms]
>
> — [github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9…](https://github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9589b1145/README.md)

> When comparing similar files, `fast_rsync` is mostly bound by the speed of single-block MD4 hashing, so it is not much faster than `librsync`.
>
> — [github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9…](https://github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9589b1145/README.md)

> diff (random)/fast_rsync::diff/4194304                         time:   [37.779 ms 38.317 ms 38.607 ms] diff (random)/librsync::whole::delta/4194304                         time:   [41.983 ms 42.758 ms 43.259 ms]
>
> — [github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9…](https://github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9589b1145/README.md)

> diff (pathological)/fast_rsync::diff/16384                         time:   [6.0792 ms 6.2550 ms 6.3666 ms] diff (pathological)/librsync::whole::delta/16384                         time:   [50.082 ms 50.185 ms 50.376 ms]
>
> — [github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9…](https://github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9589b1145/README.md)

> apply/fast_rsync::apply/4194304                         time:   [276.17 us 284.20 us 293.37 us] apply/librsync::whole::patch/4194304                         time:   [394.21 us 400.30 us 408.79 us]
>
> — [github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9…](https://github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9589b1145/README.md)

> Note that only the legacy MD4 format is supported, not BLAKE2.
>
> — [github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9…](https://github.com/dropbox/fast_rsync/blob/458a59007080852fcc6f6f8a50eecfe9589b1145/README.md)

</details>
