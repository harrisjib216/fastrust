# base64 0.23 (Simd engine)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> The base64 crate's own SIMD engine (0.23+): 3.7x faster encode and up to 7.1x faster decode than its scalar engine, if you opt in.

| | |
|---|---|
| **Beats** | base64's scalar GeneralPurpose engine (general_purpose::STANDARD, the only engine through 0.22 and still the prelude default in 0.23) |
| **Claimed result** | encode_slice 3 KiB: 1.73 us -> 468 ns (3.7x); 3 MiB: 1.74 ms -> 456 us (3.8x). decode_slice 3 KiB: 1.49 us -> 230 ns (6.5x); 3 MiB: 1.54 ms -> 216 us (7.1x). Instructions 22,245 -> 4,741 (4.7x) up to 28,705,264 -> 4,063,989 (7.1x). |
| **Workload** | encode_slice and decode_slice into existing buffers, 3 KiB and 3 MiB inputs, STANDARD alphabet. |
| **Metric** | time |
| **Hardware** | x86-64-v3 machine with AVX2 (model not stated) |
| **Measured** | 2026-07-19 |
| **Adoption** | 740 stars |
| **Last commit** | 2026-08-18 |
| **Platforms** | x86_64 AVX2 and aarch64 NEON; runtime detection (Simd) needs std; Avx2/Neon engines work in no_std; scalar fallback elsewhere |
| **Install** | cargo add base64 (0.23 or later), then use base64::engine::Simd |
| **Links** | [repository](https://github.com/marshallpierce/rust-base64) · [documentation](https://docs.rs/base64) · [benchmark](https://github.com/marshallpierce/rust-base64/pull/299) |

## Verdict

The default base64 crate gained SIMD engines in 0.23.0 (2026-07-23). Its PR measured 3.7x-3.8x faster encoding and 6.5x-7.1x faster decoding than the scalar engine on AVX2, with instruction counts down 4.7x-7.1x. The speedup is opt-in: STANDARD and the prelude constants are still scalar, so callers must construct engine::Simd.

**Why tier B:** The PR's numbers are first-party from public criterion and Callgrind benchmarks on an unnamed AVX2 machine; an independent benchmark in a competing crate's repository (yolow64, November 2026, CPU, rustc version and method stated) measured the same Simd-versus-scalar comparison and found 3.7x-4.0x encode and 5.1x-5.8x decode gains on large inputs.

## Use it when

- You already depend on base64 and encode or decode more than a few hundred bytes at a time
- x86_64 with AVX2 or any aarch64 target
- You want SIMD speed without adding base64-simd as another dependency

## Skip it when

- Custom alphabets: only STANDARD and URL_SAFE are accelerated
- Crates that must stay #![forbid(unsafe_code)]: disable the default simd-unsafe feature
- Secret material: the crate documents its GeneralPurpose engine as not constant-time and offers no constant-time SIMD engine

## How it is fast

Implements Wojciech Muła's vectorized base64 algorithms: AVX2 uses a multiply-based bit interleave, NEON a shift/mask variant, both with shared lookup tables. The Simd engine detects AVX2 or NEON at runtime and falls back to the scalar kernels for tails and unsupported CPUs.

## What it costs

- The simd-unsafe feature (on by default) is the crate's only use of unsafe
- MSRV rose to 1.71 in 0.23.0
- Opt-in API: existing code using STANDARD sees no change

## Problems with the evidence

- First-party speedup numbers on an unnamed machine
- Only 3 KiB and 3 MiB inputs were measured; short inputs may gain less
- Wall-clock and instruction counts are from the PR description, not a published report
- A third-party run in the base64-turbo README (criterion, one core of AWS c8a/c7i/c8g.large, about 2026-12-01) measured the Simd engine of base64 0.23 at 64 KiB at 13.5 / 27.6 GiB/s encode / decode on Zen 5, 9.2 / 14.1 on Sapphire Rapids and 5.5 / 5.2 on Graviton4, level with or ahead of base64-simd 0.8; it did not time the scalar engine.
- An independent run in the benchmarks README of yolow64, a competing base64 crate (snapshot of 2026-11-27, Intel Core i7-10700, Rust 1.99, one pinned core, base64 0.23.1, medians of three processes), did time both engines: the Simd engine encoded 4.0x faster than the scalar GeneralPurpose engine at 4 KiB and 64 KiB and 3.7x at 1 MiB (9.9, 10.0 and 9.2 vs 2.5 GB/s), close to the PR's 3.7x-3.8x, and decoded 5.3x, 5.8x and 5.1x faster (11.2, 12.2 and 10.7 vs 2.1 GB/s), short of the PR's 6.5x-7.1x; encoding 8 to 96 bytes it was slightly slower than the scalar engine, e.g. 35.44 vs 33.63 ns for 64 bytes (ratios derived from page data).

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-10</summary>

> | encode_slice | 3 KiB | 22,245 -> 4,741        (4.7x)  | 1.73 us -> 468 ns   (3.7x)  |
>
> — [api.github.com/repos/marshallpierce/rust-base64/pulls/299](https://api.github.com/repos/marshallpierce/rust-base64/pulls/299)

> | encode_slice | 3 MiB | 22,282,621 -> 3,802,013 (5.9x) | 1.74 ms -> 456 us   (3.8x)  |
>
> — [api.github.com/repos/marshallpierce/rust-base64/pulls/299](https://api.github.com/repos/marshallpierce/rust-base64/pulls/299)

> | decode_slice | 3 KiB | 28,620 -> 4,817        (5.9x)  | 1.49 us -> 230 ns   (6.5x)  |
>
> — [api.github.com/repos/marshallpierce/rust-base64/pulls/299](https://api.github.com/repos/marshallpierce/rust-base64/pulls/299)

> | decode_slice | 3 MiB | 28,705,264 -> 4,063,989 (7.1x) | 1.54 ms -> 216 us   (7.1x)  |
>
> — [api.github.com/repos/marshallpierce/rust-base64/pulls/299](https://api.github.com/repos/marshallpierce/rust-base64/pulls/299)

> times with the criterion benchmarks (AVX2, x86-64-v3, this machine):
>
> — [api.github.com/repos/marshallpierce/rust-base64/pulls/299](https://api.github.com/repos/marshallpierce/rust-base64/pulls/299)

> Added SIMD-accelerated engines behind the default-on `simd-unsafe` feature
>
> — [github.com/marshallpierce/rust-base64/blob/master/RELEASE-NOTES.md](https://github.com/marshallpierce/rust-base64/blob/master/RELEASE-NOTES.md)

> pub use crate::engine::general_purpose::STANDARD as BASE64_STANDARD;
>
> — [github.com/marshallpierce/rust-base64/blob/master/src/prelude.rs](https://github.com/marshallpierce/rust-base64/blob/master/src/prelude.rs)

> the same core. Encode / decode at **64 KiB**, in GiB/s:
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> | [base64](https://crates.io/crates/base64) | Rust | MIRI + Fuzz | 13.5 / 27.6 | 9.2 / 14.1 | 5.5 / 5.2 |
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> | [base64-simd](https://crates.io/crates/base64-simd) | Rust | none published | 14.6 / 14.5 | 9.5 / 9.3 | 5.6 / 4.7 |
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> `c8a.large`: AMD EPYC 9R45 (Zen 5). `c7i.large`: Intel Xeon Platinum 8488C (Sapphire Rapids). `c8g.large`: AWS Graviton4 (Neoverse V2), NEON.
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> let std_engine = Simd::standard(GeneralPurposeConfig::new());
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/benches/encoding_bench.rs)

> | base64-scalar | [`base64`](https://crates.io/crates/base64) 0.23.1 | `GeneralPurpose` (default features disabled for this engine) | | base64-simd-engine | `base64` 0.23.1 | `Simd` engine, runtime AVX2 |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> - Intel Core i7-10700 (Comet Lake), Linux x86-64, AVX2/BMI2, no AVX-512. - Rust 1.99.0, release profile, fat LTO, one codegen unit.
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> the full 8-library tables below remain at the v0.4.0 snapshot (2026-11-27)
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> ### Large input throughput, GB/s (higher is better)  Encode:  | Input | yolow64 | base64-scalar | base64-simd-engine | base64-simd | base64-turbo | encodify | simdutf | Turbo-Base64 (default) | |---:|---:|---:|---:|---:|---:|---:|---:|---:| | 8192 | 23.0 | 2.5 | 10.1 | 10.8 | 21.0 | 21.4 | 19.4 | **23.8** | | 65536 | 23.3 | 2.5 | 10.0 | 10.7 | 21.1 | 21.3 | 19.2 | **23.5** | | 1048576 | **22.6** |…
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> Decode:  | Input | yolow64 | base64-scalar | base64-simd-engine | base64-simd | base64-turbo | encodify | simdutf | Turbo-Base64 (full) | |---:|---:|---:|---:|---:|---:|---:|---:|---:| | 8192 | **21.7** | 2.1 | 12.4 | 8.1 | 18.9 | 19.7 | 16.1 | 19.4 | | 65536 | **21.5** | 2.1 | 12.2 | 7.9 | 17.8 | 18.0 | 14.3 | 19.5 | | 1048576 | **21.5** | 2.1 | 10.7 | 7.7 | 15.9 | 16.2 | 12.8 | 16.2 |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | 4096 | **23.4** | 2.5 | 9.9 | 10.7 | 20.3 | 21.2 | 18.7 | 23.2 |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | 4096 | 19.3 | 2.1 | 11.2 | 7.6 | 17.0 | 17.6 | 14.3 | **26.1** |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | 64 | **8.66** | 33.63 | 35.44 | 15.12 | 19.30 | 13.46 | 19.37 | 12.27 |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

</details>
