# argon2rs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Password hashing and tokens](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Early pure-Rust Argon2 that matched the C reference single-threaded in 2016 but trailed it threaded; unmaintained since 2017.

| | |
|---|---|
| **Beats** | The Argon2 C reference implementation (phc-winner-argon2); today's Rust default is RustCrypto's argon2 crate |
| **Claimed result** | Argon2i with default parameters vs the C reference: single-threaded 9,547,031 vs 10,013,015 ns/iter, threaded 4,584,163 vs 3,753,022 ns/iter. That is 5% faster single-threaded and 22% slower threaded (derived from page data) |
| **Workload** | Argon2i hash with default parameters, single-threaded and multi-threaded |
| **Metric** | ns per hash (cargo bench) |
| **Toolchain** | rustc 1.11.0-dev (2016-06-08 nightly), RUSTFLAGS='-C target-feature=+avx', features simd and bench_ref |
| **Measured** | 2016-06 |
| **Last commit** | 2017-12-04 |
| **Platforms** | portable; SIMD only on x86 (NEON listed as TODO) |
| **Install** | cargo add argon2rs |
| **Links** | [repository](https://github.com/bryant/argon2rs) · [documentation](https://docs.rs/argon2rs) · [benchmark](https://github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16531e6/README.md) |

## Verdict

Its only benchmark, from a 2016 nightly rustc, has it 5% faster than the C reference single-threaded but 22% slower in the threaded run that is its default configuration. The crate has had no commit since December 2017, and its SIMD path relies on an old nightly-only feature.

**Why tier C:** First-party cargo bench output with the rustc version and RUSTFLAGS shown, but no hardware, from 2016.

## Skip it when

- Any new code: use RustCrypto's argon2 crate, which is maintained
- You need Argon2id: the README describes only Argon2i and Argon2d

## How it is fast

Blake2b compression with optional SIMD assembly through blake2-rfc's simd_asm, and lanes filled in parallel on a scoped thread pool.

## What it costs

- The simd feature needs blake2-rfc's simd_asm, which requires a nightly compiler

## Problems with the evidence

- Numbers from a June 2016 nightly compiler and never updated; no hardware stated
- The repository has had no commit since 2017-12-04

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Our primary benchmarks are single- and multi-threaded runs of Argon2i with default parameters against the [reference implementation][2].
>
> — [github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16…](https://github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16531e6/README.md)

> rustc 1.11.0-dev (4b240fe96 2016-06-08)
>
> — [github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16…](https://github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16531e6/README.md)

> $ export RUSTFLAGS='-C target-feature=+avx'
>
> — [github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16…](https://github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16531e6/README.md)

> test bench_argon2rs_i        ... bench:   9,547,031 ns/iter (+/- 15,964) test bench_argon2rs_threaded ... bench:   4,584,163 ns/iter (+/- 398,803) test bench_cargon_i          ... bench:  10,013,015 ns/iter (+/- 177,482) test bench_cargon_threaded   ... bench:   3,753,022 ns/iter (+/- 48,688)
>
> — [github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16…](https://github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16531e6/README.md)

> This is a purely Rust-based library that provides both variants of the state-of-the-art Argon2 hashing algorithm
>
> — [github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16…](https://github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16531e6/README.md)

> - [ ] Support NEON and SIMD on other arches.
>
> — [github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16…](https://github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16531e6/README.md)

> There are two variants of Argon2 that differ in the manner by which reference indices are computed during block-filling rounds.
>
> — [github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16…](https://github.com/bryant/argon2rs/blob/b57ff2e7c9679521e50ae78acb1b3835e16531e6/README.md)

</details>
