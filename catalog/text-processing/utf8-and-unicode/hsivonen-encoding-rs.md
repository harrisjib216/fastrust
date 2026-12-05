# encoding_rs (WHATWG character encodings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `(Apache-2.0 OR MIT) AND BSD-3-Clause` · 🟢 active

> Firefox's WHATWG encoding library: legacy decode 3x to 48x as fast as rust-encoding in 2018, but default CJK legacy encode is up to 100x slower.

| | |
|---|---|
| **Beats** | rust-encoding 0.2.33 (the encoding crate) for legacy decode to and encode from UTF-8; std::str::from_utf8 on rustc 1.32.0-nightly for UTF-8 validation |
| **Claimed result** | Haswell, speed factors relative to rust-encoding: decode to UTF-8 47.65 for English windows-1252, 5.21 for Russian windows-1251, 6.40 for gb18030, 6.13 for Big5, 4.66 for Shift_JIS, 5.81 for EUC-KR, 2.91 for ISO-2022-JP; encode from UTF-8 58.56 for English windows-1252 and 2.04 for Russian windows-1251, but 0.72 for Arabic windows-1256, 0.56 for EUC-KR, 0.03 for Shift_JIS and 0.01 for gb18030 and Big5. UTF-8 validation against std: 1.37 (Arabic) to 2.04 (Turkish), 1.82 for English and 1.58 for all-ASCII JavaScript. Independent run on 0.8.34 without simd-accel: 20.800 vs 26.718 GiB/s for std on English HTML, 1.944 vs 1.775 on Arabic |
| **Workload** | The Mars Wikipedia article in each language as HTML, converted to each legacy encoding for decode tests; plain-text extracts of the same pages for encode tests. The independent run validates the same kind of Mars pages as UTF-8. |
| **Metric** | speed factor (encoding_rs throughput divided by the other library's); GiB/s in the independent run |
| **Hardware** | Intel Core i7-4770 @ 3.40 GHz (Haswell); independent run on an AMD EPYC 7763 GitHub Actions runner |
| **OS** | Ubuntu 18.04 for the Linux comparisons |
| **Toolchain** | rustc 1.32.0-nightly (9fefb6766 2018-11-13), opt-level 3, default x86_64 target (SSE2), simd-accel on; independent run rustc 1.81.0-nightly, fat LTO, without simd-accel |
| **Measured** | 2018-12 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Any Rust target, no_std with optional alloc; explicit SIMD with the nightly-only simd-accel feature on x86/x86_64 (SSE2, AVX2+BMI1 by runtime detection with std), aarch64 and thumbv7neon; UTF-8 validation through simdutf8 |
| **Install** | cargo add encoding_rs |
| **Links** | [repository](https://github.com/hsivonen/encoding_rs) · [documentation](https://docs.rs/encoding_rs) · [benchmark](https://hsivonen.fi/encoding_rs/) |

## Verdict

In the author's 2018 Haswell run, legacy decode was 2.91x to 47.65x as fast as rust-encoding and UTF-8 validation 1.37x to 2.04x as fast as std. Encode is another matter: by default, encoding into gb18030, Big5 or Shift_JIS ran at 0.01x to 0.03x of rust-encoding's speed, and in an independent 2024 run its pre-2026 UTF-8 validator lost to std on English HTML.

**Why tier A:** The author's write-up states the CPU, the rustc nightly and opt-level, and the benchmark harness (encoding_bench) is public. The numbers are first-party.

## Use it when

- Decoding web content or files in legacy encodings (windows-1252, Shift_JIS, gb18030, Big5, EUC-KR) to UTF-8 or UTF-16
- Replacing the unmaintained encoding crate
- Streaming conversion with WHATWG Encoding Standard error handling

## Skip it when

- Encoding large amounts of text into CJK legacy encodings with default features: enable the fast-*-encode features or use another library
- You only need UTF-8 validation: call simdutf8 or std directly

## How it is fast

Converters work on whole buffers instead of iterator adaptors, with SIMD fast paths for ASCII runs and hand-written UTF-8 and UTF-16 loops. Non-streaming decode to UTF-8 borrows the input (Cow) when it is already valid, which is a large share of the lead over rust-encoding, which always copies. Encode is deliberately slow by default: legacy CJK encoders search the decode tables instead of carrying encode tables, unless a fast-*-encode feature adds them.

## What it costs

- Default legacy CJK encode trades speed for binary size; each fast-*-encode feature adds 20 KB to 176 KB
- Explicit SIMD requires the nightly simd-accel feature
- Uses unsafe code for unchecked indexing and SIMD

## Problems with the evidence

- The comparison tables are from 2018 on a Haswell desktop and rustc 1.32.0-nightly; the README says the non-ASCII code was optimized then and 'alternative approaches might be faster today'
- The UTF-8 rows against rust-encoding (up to 61.74 for English) compare a borrowed Cow with a copy, as the author notes
- simd-accel needs nightly Rust; without it the ASCII paths are not explicitly vectorized
- ASCII handling was rewritten in 2026 and UTF-8 validation now delegates to simdutf8, so neither the 2018 nor the 2024 validation numbers describe the current release

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-05</summary>

> The numbers are encoding_rs speed factors relative to the library named in the column. 2.0 means that encoding_rs is twice as fast as the reference library named in the column header.
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> x86_64 Intel Core i7-4770 @ 3.40 GHz (Haswell, desktop)
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> The Rust version was 1.32.0-nightly (9fefb6766 2018-11-13).
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> encoding_rs uses SSE2 explicitly.
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> rust-encoding is rust-encoding 0.2.33.
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> uconv ICU kernel32 WebKit kewb stdlib rust-encoding glibc uconv ICU kernel32 WebKit rust-encoding glibc Arabic, UTF-8 2.47 2.68 1.26 1.77 0.98 1.37 4.68 5.73 0.85 0.85 0.75 1.15 4024.12 110.89
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> English, UTF-8 2.79 8.57 3.65 3.66 1.14 1.82 61.74 31.99 7.46 11.07 3.76 14.20 632.38 69.89 JavaScript, UTF-8 11.42 4.77 0.81 1.05 1.58 30.02 45.80 13.84 5.20 17.84 682.12 63.83
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> Turkish, UTF-8 2.47 2.53 1.47 1.70 0.67 2.04 8.93 9.74 1.01 1.19 0.89 1.35 10995.38 104.52
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> Arabic, windows-1256 1.62 1.12 0.82 5.15 4.03 3.27 0.37 0.05 0.72 0.86
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> English, windows-1252 9.96 6.85 5.02 47.65 43.28 96.70 20.12 5.10 58.56 55.80
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> Russian, windows-1251 1.63 1.12 0.82 5.21 4.00 4.97 1.36 0.19 2.04 1.91
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> Simplified Chinese, gb18030 3.68 3.64 5.04 6.40 4.73 0.23 0.01 0.02 0.01 0.01 Traditional Chinese, Big5 3.24 3.08 1.87 6.13 4.36 1.29 0.01 0.00 0.01 0.02
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> Japanese, ISO-2022-JP 0.94 1.80 1.07 2.91 2.10 0.61 0.06 0.06 0.03 0.15 Japanese, Shift_JIS 1.72 2.35 1.42 4.66 3.41 0.62 0.01 0.01 0.03 0.03 Korean, EUC-KR 39.64 3.47 2.24 5.81 4.08 84.85 0.31 0.20 0.56 0.53
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> This makes legacy CJK encode extremely slow by default relative to other libraries but still fast enough in for the browser use cases.
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> When converting to and from UTF-8, in the comparison with rust-encoding, rust-encoding targets String and Vec<u8> while encoding_rs uses Cow s.
>
> — [hsivonen.fi/encoding_rs/](https://hsivonen.fi/encoding_rs/)

> encoding_rs/fallback 1.944 3.499 20.800 4.824 1.848 7.851 std/fallback 1.775 2.617 26.718 4.507 1.630 5.993
>
> — [nugine.github.io/simd-benches/](https://nugine.github.io/simd-benches/)

> Various aspects of the code other than ASCII acceleration were optimized in 2018 on Haswell using then-current compiler. Alternative approaches might be faster today.
>
> — [github.com/hsivonen/encoding_rs/blob/e89b7c3371bffe0c260c76a11f32b8…](https://github.com/hsivonen/encoding_rs/blob/e89b7c3371bffe0c260c76a11f32b8a7b6adad4a/README.md)

> When applicable, UTF-8 validation delegates to the [`simdutf8`](https://crates.io/crates/simdutf8) crate.
>
> — [github.com/hsivonen/encoding_rs/blob/e89b7c3371bffe0c260c76a11f32b8…](https://github.com/hsivonen/encoding_rs/blob/e89b7c3371bffe0c260c76a11f32b8a7b6adad4a/README.md)

> making Japanese plain-text encode to legacy encodings 30 to 50 times as fast as without this option
>
> — [github.com/hsivonen/encoding_rs/blob/e89b7c3371bffe0c260c76a11f32b8…](https://github.com/hsivonen/encoding_rs/blob/e89b7c3371bffe0c260c76a11f32b8a7b6adad4a/README.md)

> If you are targeting `x86_64`, `i686`, `aarch64`, or `thumbv7neon` targets, it's worthwhile to enable the `simd-accel` Cargo feature if you can tolerate the reliance on nightly Rust features.
>
> — [github.com/hsivonen/encoding_rs/blob/e89b7c3371bffe0c260c76a11f32b8…](https://github.com/hsivonen/encoding_rs/blob/e89b7c3371bffe0c260c76a11f32b8a7b6adad4a/README.md)

</details>
