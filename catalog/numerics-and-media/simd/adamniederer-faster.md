# faster (SIMD iterators)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [SIMD](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MPL-2.0` · 🔴 abandoned

> A 2018 nightly-only SIMD iterator library that showed up to about 8x over scalar loops in its own microbenchmarks but no longer builds on current Rust.

| | |
|---|---|
| **Beats** | The same loops written with scalar iterators and left to LLVM |
| **Claimed result** | ns/iter, SIMD vs scalar, target-cpu=ivybridge (AVX): map 879 vs 6,963; reduce 839 vs 6,905; base100_enc 332 vs 1,307; determinant2 215 vs 486; zip_nop 231 vs 824; zip 1,128 vs 901 (SIMD slower). target-cpu=x86-64 (SSE2): map 1,879 vs 7,237; reduce 1,801 vs 7,021; base100_enc 492 vs 760. Forum headline: up to 600% speedups for popular crates |
| **Workload** | cargo bench microbenchmarks in the crate's tests: mapping and reducing f32 slices, zipping two slices, 2x2 and 3x3 determinants, base100 encoding, and empty loops, compiled for AVX, SSE2 and (polyfill-only) pentium targets. |
| **Metric** | time (ns/iter) |
| **Hardware** | Intel Ivy Bridge host (model not stated) |
| **Toolchain** | nightly Rust (the crate enables #![feature(stdsimd)]); RUSTFLAGS="-C target-cpu=ivybridge", "-C target-cpu=x86-64" or "-C target-cpu=pentium" |
| **Measured** | 2018 |
| **Last commit** | 2021-03-24 |
| **Platforms** | Hardware acceleration only on x86 vector extensions; scalar polyfills elsewhere; nightly only |
| **Install** | faster 0.5.2 on crates.io (2021); does not build on current nightlies |
| **Links** | [repository](https://github.com/AdamNiederer/faster) · [documentation](https://docs.rs/faster) · [benchmark](https://github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e7682509ec/README.org) |

## Verdict

The README's 2018 microbenchmarks do show big wins on an Ivy Bridge with AVX, such as map 879 vs 6,963 ns and reduce 839 vs 6,905 ns (about 8x, derived from page data), but zip was slower than scalar (1,128 vs 901 ns) and the pentium polyfills lose on several rows. More importantly the crate has been unmaintained since 2021 and enables the nightly stdsimd feature gate and depends on packed_simd, both gone from current nightlies, so it no longer builds; std::simd, wide or pulp cover this ground today.

**Why tier C:** First-party cargo bench output in the README with RUSTFLAGS target-cpu given and the host CPU named only as 'ivybridge'; the author calls them 'extremely unscientific'.

## Use it when

- Reading how an iterator-style SIMD API was designed before std::simd existed

## Skip it when

- Any new code: it requires removed nightly features; use std::simd (nightly), wide, pulp or macerator
- Your loop already auto-vectorizes: the README's zip benchmark was slower with SIMD than scalar

## How it is fast

simd_iter() walks a slice in vector-width chunks and hands closures packed vector types (f32s, u8s and so on, from packed_simd) whose width is fixed at compile time by target features, so map, reduce and zip bodies become explicit SIMD instructions with a scalar tail for uneven lengths.

## What it costs

- Vector width is fixed at compile time, so a binary built for SSE2 never uses AVX
- Nightly-only even when maintained

## Problems with the evidence

- Self-described 'extremely unscientific' benchmarks on an unnamed Ivy Bridge CPU, from 2018
- Microbenchmarks of tiny kernels; the '600% speedups for popular crates' headline is from a progress report, not this table
- Last commit March 2021; it depends on packed_simd and the stdsimd feature gate, neither available on current compilers

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Here are some extremely unscientific benchmarks which, at least, prove that this isn't any worse than scalar iterators.
>
> — [github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e…](https://github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e7682509ec/README.org)

> $ RUSTFLAGS="-C target-cpu=ivybridge" cargo bench # host is ivybridge; target has AVX   test tests::base100_enc_scalar    ... bench:       1,307 ns/iter (+/- 45)   test tests::base100_enc_simd      ... bench:         332 ns/iter (+/- 10)   test tests::determinant2_scalar   ... bench:         486 ns/iter (+/- 8)   test tests::determinant2_simd     ... bench:         215 ns/iter (+/- 3)
>
> — [github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e…](https://github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e7682509ec/README.org)

> test tests::map_scalar            ... bench:       6,963 ns/iter (+/- 117)   test tests::map_simd              ... bench:         879 ns/iter (+/- 18)
>
> — [github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e…](https://github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e7682509ec/README.org)

> test tests::reduce_scalar         ... bench:       6,905 ns/iter (+/- 107)   test tests::reduce_simd           ... bench:         839 ns/iter (+/- 13)
>
> — [github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e…](https://github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e7682509ec/README.org)

> test tests::zip_nop_scalar        ... bench:         824 ns/iter (+/- 18)   test tests::zip_nop_simd          ... bench:         231 ns/iter (+/- 5)   test tests::zip_scalar            ... bench:         901 ns/iter (+/- 29)   test tests::zip_simd              ... bench:       1,128 ns/iter (+/- 12)
>
> — [github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e…](https://github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e7682509ec/README.org)

> RUSTFLAGS="-C target-cpu=x86-64" cargo bench # host is ivybridge; target has SSE2   test tests::base100_enc_scalar    ... bench:         760 ns/iter (+/- 11)   test tests::base100_enc_simd      ... bench:         492 ns/iter (+/- 2)
>
> — [github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e…](https://github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e7682509ec/README.org)

> test tests::map_scalar            ... bench:       7,237 ns/iter (+/- 51)   test tests::map_simd              ... bench:       1,879 ns/iter (+/- 12)
>
> — [github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e…](https://github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e7682509ec/README.org)

> test tests::reduce_scalar         ... bench:       7,021 ns/iter (+/- 39)   test tests::reduce_simd           ... bench:       1,801 ns/iter (+/- 8)
>
> — [github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e…](https://github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e7682509ec/README.org)

> test tests::bench_determinant3_scalar ... bench:         354 ns/iter (+/- 1)   test tests::bench_determinant3_simd   ... bench:         593 ns/iter (+/- 1)
>
> — [github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e…](https://github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e7682509ec/README.org)

> #![feature(stdsimd)]
>
> — [github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e…](https://github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e7682509ec/src/lib.rs)

> packed_simd = {version = "0.3.4", package = "packed_simd_2"}
>
> — [github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e…](https://github.com/AdamNiederer/faster/blob/0795fa67ec1e94ae18264cc6bd1006e7682509ec/Cargo.toml)

> Faster Progress Report 2: Up to 600% speedups for popular crates, and our biggest release ever
>
> — [users.rust-lang.org/t/faster-progress-report-2-up-to-600-speedups-f…](https://users.rust-lang.org/t/faster-progress-report-2-up-to-600-speedups-for-popular-crates-and-our-biggest-release-ever/15310)

</details>
