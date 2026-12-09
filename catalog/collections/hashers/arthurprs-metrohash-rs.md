# metrohash (MetroHash64/128 Hasher)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Hashers for maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> MetroHash64/128 as a Hasher with MetroHashMap aliases; 2.3x to 5.7x faster than SipHash-2-4 in 2017 benchmarks, not measured against std's SipHash-1-3.

| | |
|---|---|
| **Beats** | std::hash::SipHasher, the deprecated SipHash-2-4 (std's default RandomState uses the faster SipHash-1-3) |
| **Claimed result** | hash_u64: 7 ns vs 16 ns for SipHasher; 4 bytes: 7 vs 12 ns; 32 bytes: 11 vs 27 ns; 1 KiB: 88 ns (11636 MB/s) vs 500 ns (2048 MB/s). In the same run xxh took 11 ns on u64 and 98 ns on 1 KiB, and fnv 3 ns on u64. That is 2.3x faster than SipHash-2-4 on u64 keys and 5.7x on 1 KiB keys (derived from page data). |
| **Workload** | Hashing a u64 and byte strings of 4 to 1,024 bytes with each Hasher (MetroHash64, FNV, std SipHasher, xxHash) |
| **Metric** | time per hash (ns/iter) and throughput (MB/s) |
| **Toolchain** | nightly libtest #[bench] (rustc version not stated) |
| **Measured** | 2017-10 |
| **Last commit** | 2024-11-16 |
| **Platforms** | Any Rust target |
| **Install** | cargo add metrohash |
| **Links** | [repository](https://github.com/arthurprs/metrohash-rs) · [documentation](https://docs.rs/metrohash) · [benchmark](https://github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71e1165d506326/README.md) |

## Verdict

MetroHash beat SipHash at every key size in the README (2.3x on u64 keys, 5.7x at 1 KiB), but the baseline is the deprecated SipHash-2-4 rather than the SipHash-1-3 that HashMap actually uses, the numbers are 2017 nightly #[bench] runs on unstated hardware, and FNV beat MetroHash on keys of 16 bytes or less in the same table.

**Why tier C:** First-party libtest #[bench] output from benches/bench.rs in the repository; no CPU, OS or rustc version given.

## Use it when

- You hash trusted, medium-to-long keys in a HashMap and want a fast non-cryptographic hasher that passes SMHasher
- You need MetroHash128 output specifically, for compatibility with other MetroHash users

## Skip it when

- Keys may be attacker-controlled: MetroHash has no HashDoS resistance
- Keys are short integers: FNV was faster in this very table, and modern hashers such as foldhash or rustc-hash are the usual choice today

## How it is fast

MetroHash processes 32-byte blocks in four independent 64-bit lanes of multiply-rotate-add, which keeps the CPU's pipelines busy and needs far fewer rounds per byte than SipHash's ARX rounds.

## What it costs

- Not DoS-resistant: use only with trusted keys
- Little maintenance since 2017 apart from minor updates

## Problems with the evidence

- std::hash::SipHasher is SipHash-2-4; HashMap's default since Rust 1.13 is SipHash-1-3, which does fewer rounds, so the real gap to the default is smaller
- 2017 numbers from nightly #[bench] with no hardware stated; ±36 ns noise on the 1 KiB MetroHash row
- The xxh row is an older xxHash64 crate; XXH3 and newer hashers are not compared

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> It hashes small keys in the single digit nanoseconds and surpasses 10+ GB/s in medium to long length keys.
>
> — [github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71…](https://github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71e1165d506326/README.md)

> test metro64::hash_u64          ... bench:           7 ns/iter (+/- 0) = 1142 MB/s test metro64::hash_004_bytes    ... bench:           7 ns/iter (+/- 0) = 571 MB/s
>
> — [github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71…](https://github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71e1165d506326/README.md)

> test metro64::hash_032_bytes    ... bench:          11 ns/iter (+/- 0) = 2909 MB/s
>
> — [github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71…](https://github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71e1165d506326/README.md)

> test metro64::hash_1_kilo_bytes ... bench:          88 ns/iter (+/- 36) = 11636 MB/s
>
> — [github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71…](https://github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71e1165d506326/README.md)

> test fnvh::hash_u64             ... bench:           3 ns/iter (+/- 2) = 2666 MB/s
>
> — [github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71…](https://github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71e1165d506326/README.md)

> test std_sip::hash_u64          ... bench:          16 ns/iter (+/- 0) = 500 MB/s test std_sip::hash_004_bytes    ... bench:          12 ns/iter (+/- 3) = 333 MB/s
>
> — [github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71…](https://github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71e1165d506326/README.md)

> test std_sip::hash_032_bytes    ... bench:          27 ns/iter (+/- 2) = 1185 MB/s
>
> — [github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71…](https://github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71e1165d506326/README.md)

> test std_sip::hash_1_kilo_bytes ... bench:         500 ns/iter (+/- 55) = 2048 MB/s test xxh::hash_u64              ... bench:          11 ns/iter (+/- 0) = 727 MB/s
>
> — [github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71…](https://github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71e1165d506326/README.md)

> test xxh::hash_1_kilo_bytes     ... bench:          98 ns/iter (+/- 7) = 10448 MB/s
>
> — [github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71…](https://github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71e1165d506326/README.md)

> pub use std::hash::SipHasher;
>
> — [github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71…](https://github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71e1165d506326/benches/bench.rs)

> impl_bench!(std_sip, SipHasher);
>
> — [github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71…](https://github.com/arthurprs/metrohash-rs/blob/8a051334c0011d5c33b2238a4e71e1165d506326/benches/bench.rs)

</details>
