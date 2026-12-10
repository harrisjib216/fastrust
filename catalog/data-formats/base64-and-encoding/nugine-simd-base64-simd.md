# base64-simd

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> SIMD base64 encoder/decoder; 6x-8.5x faster than the base64 crate in 2023, a gap base64 0.23's own SIMD engine has mostly closed.

| | |
|---|---|
| **Beats** | the base64 crate's scalar engine (version not stated in the dashboard) |
| **Claimed result** | decode 11.010 vs 1.289 GiB/s at 87384 bytes (8.5x), 1.097 vs 0.524 GiB/s at 24 bytes (2.1x); encode 9.216 vs 1.538 GiB/s at 65536 bytes (6.0x), 1.347 vs 0.491 GiB/s at 16 bytes (2.7x) (ratios derived from page data) |
| **Workload** | Encode and decode of byte buffers from 16 bytes to 87 KB, runtime-detected SIMD ('dynamic' section) vs base64's scalar engine. |
| **Metric** | throughput |
| **Measured** | 2023-04-02 |
| **Adoption** | 269 stars |
| **Last commit** | 2026-08-30 |
| **Platforms** | runtime dispatch among AVX2, SSSE3/SSE2, NEON and wasm simd128 kernels; scalar fallback |
| **Install** | cargo add base64-simd |
| **Links** | [repository](https://github.com/Nugine/simd) · [documentation](https://docs.rs/base64-simd) · [benchmark](https://github.com/Nugine/simd/issues/25#issuecomment-1330770545) |

## Verdict

Its 2023 dashboard showed 6.0x faster encoding and 8.5x faster decoding than the base64 crate on large inputs. base64 0.23 (2026-07) added its own AVX2/NEON engine measured at 3.8x encode and 7.1x decode over its scalar path, so most of that gap is gone for callers who opt in. An independent December 2026 head-to-head (base64-turbo's README) bears this out: at 64 KiB base64-simd 0.8 encoded at most 8% faster than base64 0.23's Simd engine and decoded 1.1x to 1.9x slower on all three CPUs. base64-simd has had no release since 0.8.0 (2022-12).

**Why tier B:** Independent: the yolow64 README measures base64-simd 0.8.0 against the base64 crate's scalar engine, the dashboard's baseline, with CPU, compiler and method stated, and finds smaller large-input gains (about 4x) than the 2023 first-party dashboard, which states no CPU or toolchain.

## Use it when

- Projects pinned to base64 0.22 or older that need SIMD now
- Forgiving (whitespace-tolerant) decoding at SIMD speed, which base64-simd offers and the dashboard measured

## Skip it when

- You can use base64 0.23+ and construct its Simd engine
- You want an actively released crate: the last base64-simd release is 0.8.0 from 2022-12-28

## How it is fast

Uses the vectorized base64 algorithms of Wojciech Muła and aqrit cited in the README, compiled for AVX2, SSSE3, NEON and wasm simd128 and chosen at runtime, with a scalar fallback.

## What it costs

- The README says the project relies heavily on unsafe code

## Problems with the evidence

- First-party numbers from 2023-04 with no hardware stated
- The base64 version compared is not named; it predates base64's SIMD engine
- The dashboard issue was closed and moved to Nugine/simd-benches, whose text tables now live at nugine.github.io/simd-benches; this entry still cites the older issue dashboard
- An independent head-to-head in the base64-turbo README (criterion, one core of AWS c8a/c7i/c8g.large, run about 2026-12-01, base64-simd 0.8 against base64 0.23 with its Simd engine) found base64-simd no faster than base64 at 64 KiB: encode 14.6 vs 13.5 GiB/s on Zen 5, 9.5 vs 9.2 on Sapphire Rapids and 5.6 vs 5.5 on Graviton4, and decode slower everywhere, 14.5 vs 27.6, 9.3 vs 14.1 and 4.7 vs 5.2 GiB/s.
- An independent run in the README of yolow64, a competing crate (v0.4.0 snapshot of 2026-11-27, Intel Core i7-10700, Rust 1.99.0 with fat LTO, one pinned core), measured base64-simd 0.8.0 against base64 0.23.1's scalar GeneralPurpose engine at 10.7 vs 2.5 GB/s encoding and 7.9 vs 2.1 GB/s decoding 64 KiB (about 4.3x and 3.8x), and 7.41 vs 14.70 ns encoding 16 bytes and 14.89 vs 27.77 ns decoding 24 bytes (about 2.0x and 1.9x); against base64's Simd engine in the same run it was level on encoding (10.7 vs 10.0 GB/s) and slower on decoding (7.9 vs 12.2 GB/s) (ratios derived from page data).

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-10</summary>

> #### base64-decode (GiB/s)
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> | | 24 | 44 | 88 | 344 | 1368 | 5464 | 87384 |
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> | base64-simd/auto       | **1.097** | **2.643** | **3.148** | **6.648** | **9.515** | **10.477** | **11.010** |
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> | base64/fallback        | 0.524     | 0.822     | 0.919     | 1.170     | 1.258     | 1.279      | 1.289      |
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> | | 16 | 32 | 64 | 256 | 1024 | 4096 | 65536 |
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> | base64-simd/auto       | **1.347** | 1.312     | **2.748** | **6.174** | **7.686** | **9.316** | **9.216** |
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> | base64/fallback        | 0.491     | 0.787     | 0.974     | 1.352     | 1.496     | 1.531     | 1.538     |
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> 2023-04-02 01:53:54+00:00
>
> — [api.github.com/repos/Nugine/simd/issues/comments/1330770545](https://api.github.com/repos/Nugine/simd/issues/comments/1330770545)

> | decode_slice | 3 MiB | 28,705,264 -> 4,063,989 (7.1x) | 1.54 ms -> 216 us   (7.1x)  |
>
> — [api.github.com/repos/marshallpierce/rust-base64/pulls/299](https://api.github.com/repos/marshallpierce/rust-base64/pulls/299)

> | encode_slice | 3 MiB | 22,282,621 -> 3,802,013 (5.9x) | 1.74 ms -> 456 us   (3.8x)  |
>
> — [api.github.com/repos/marshallpierce/rust-base64/pulls/299](https://api.github.com/repos/marshallpierce/rust-base64/pulls/299)

> This project relies heavily on unsafe code.
>
> — [github.com/Nugine/simd](https://github.com/Nugine/simd)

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

> benches/imgs/c8a-large-2026-12-01.png
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/README.md)

> let std_engine = Simd::standard(GeneralPurposeConfig::new());
>
> — [tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9…](https://tee-git.com/hacer-bark/base64-turbo/raw/commit/d16f89a16ff26d34aaa9cae69151b223b4761ab3/benches/encoding_bench.rs)

> | base64-scalar | [`base64`](https://crates.io/crates/base64) 0.23.1 | `GeneralPurpose` (default features disabled for this engine) | | base64-simd-engine | `base64` 0.23.1 | `Simd` engine, runtime AVX2 | | base64-simd | [`base64-simd`](https://crates.io/crates/base64-simd) 0.8.0 | `STANDARD` |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> - Intel Core i7-10700 (Comet Lake), Linux x86-64, AVX2/BMI2, no AVX-512. - Rust 1.99.0, release profile, fat LTO, one codegen unit.
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | 65536 | 23.3 | 2.5 | 10.0 | 10.7 | 21.1 | 21.3 | 19.2 | **23.5** |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | 65536 | **21.5** | 2.1 | 12.2 | 7.9 | 17.8 | 18.0 | 14.3 | 19.5 |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | 16 | **6.72** | 14.70 | 16.00 | 7.41 | 9.91 | 12.89 | 16.02 | 8.78 |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

> | 24 | **4.38** | 27.77 | 28.59 | 14.89 | 14.46 | 12.68 | 31.97 | 10.60 |
>
> — [raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12…](https://raw.githubusercontent.com/yolow92/yolow64/59e2ece089f86b1e4af9a7b12b6ccfa54f7b8689/benchmarks/README.md)

</details>
