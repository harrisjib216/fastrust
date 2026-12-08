# charset-normalizer-rs (encoding detection)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Rust port of Python's charset-normalizer encoding detector; its 2023 claim of 4x over the Python build no longer holds against the Python project's own 2026 numbers.

| | |
|---|---|
| **Beats** | charset-normalizer, the Python library it ports (the mypyc-compiled build, as of 2023); the Rust chardet 0.2.4 and chardetng 0.1.17 crates appear in the same table |
| **Claimed result** | 4 times faster than the MYPYC version of charset-normalizer, 8 times faster than the usual Python version. Mean per file: charset-normalizer-rs 1.5 ms (666 file/sec, 97.1 % accuracy) vs Python + MYPYC 8 ms (125 file/sec, 98 %), chardetng 1.6 ms (625 file/sec, 90.7 %), chardet 3 ms (333 file/sec, 82.6 %); 50th/95th/99th percentile 0.7/5/12 ms vs 3/37/94 ms (Python), 0.5/5/14 ms (chardetng) and 0.2/2/8 ms (chardet). Python charset-normalizer 3.5.3, November 2026: 0.4 ms mean, 0.2/0.9/1.9 ms at the 50th/95th/99th percentile |
| **Workload** | Detecting the encoding of each file in a set of 400+ test files with default parameters (the Rust dataset is reduced to the encodings it supports); 477 files for the Python project's 2026 table. |
| **Metric** | mean and percentile time per file; detection accuracy |
| **Hardware** | Not stated for the Rust numbers; a 13th-gen Intel mobile CPU for the Python project's 2026 table |
| **OS** | Not stated; a Debian (glibc) container for the 2026 Python table |
| **Toolchain** | Release profile opt-level 3, fat LTO; rustc version not stated. Python table: CPython 3.12 |
| **Measured** | 2023-10 |
| **Last commit** | 2025-09-20 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add charset-normalizer-rs |
| **Links** | [repository](https://github.com/nickspring/charset-normalizer-rs) · [documentation](https://docs.rs/charset-normalizer-rs) · [benchmark](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md) |

## Verdict

The README's 2023 claim is 4 times faster than the mypyc build of the Python original: 1.5 ms against 8 ms mean per file. The Python project's own November 2026 table reports 0.4 ms mean and 0.2 ms median per file, well under the Rust port's 1.5 ms and 0.7 ms, and the Rust numbers have not been refreshed since 2023. No same-machine comparison exists, but the baseline the claim beat is gone. Against the Rust detectors it is level with chardetng (1.5 vs 1.6 ms mean) and slower than chardet at the median and the tail.

**Why tier C:** First-party numbers from the crate's own performance binary, which is public and built with opt-level 3 and fat LTO, but no CPU, OS or rustc version is stated, and the Python figures were measured on a different, larger dataset.

## Use it when

- You want charset-normalizer's detection results (97.1% accuracy in its table, against 90.7% for chardetng and 82.6% for chardet) inside a Rust program without a Python runtime

## Skip it when

- Speed is the reason: chardetng was about as fast on the same files, and chardet was faster at the median
- You can call Python's charset-normalizer anyway: its current release reports lower per-file times than this port's published numbers
- You need encodings outside the WHATWG Encoding Standard, which the Rust port does not support

## How it is fast

It runs the Python library's brute-force algorithm as native code: discard encodings that cannot decode the bytes, decode chunks with each remaining candidate, score the mess and the language coherence, and keep the lowest-mess result. Hot scoring functions are memoized with the cached crate and use ahash maps.

## What it costs

- Decodes through the unmaintained encoding (rust-encoding) crate rather than encoding_rs
- Detection cost grows with the number of candidate encodings tried; the README advises against running detection on very small inputs
- Pulls in regex, serde_json, icu_normalizer, icu_properties and unicode_names2

## Problems with the evidence

- The Rust table was last edited in October 2023 and states no hardware; the Python 2026 table is from a different machine and dataset, so the comparison is indirect
- The README says the Rust dataset was reduced because it supports fewer encodings, so even the 2023 Python figure is not from the same files
- Between two README revisions a week apart, chardet's mean moved from 2.2 ms to 3 ms while its percentiles stayed the same, so small differences in this table are noise
- The mean favors charset-normalizer-rs over chardet (1.5 vs 3 ms), but chardet is faster at the median (0.2 vs 0.7 ms) and at the 95th and 99th percentiles

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> This package offer better performance than Python version (4 times faster, than MYPYC version of charset-normalizer, 8 times faster than usual Python version).
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> In comparison with `chardet` and `chardetng` packages it has approximately the same speed but more accurate.
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> | [chardet](https://crates.io/crates/chardet)                                                 |   82.6 %   |        3 ms        |    333 file/sec    |
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> | [chardetng](https://crates.io/crates/chardetng)                                             |   90.7 %   |       1.6 ms       |    625 file/sec    |
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> | charset-normalizer-rs                                                                       | **97.1 %** |     **1.5 ms**     |    666 file/sec    |
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> | [charset-normalizer](https://github.com/Ousret/charset_normalizer) (Python + MYPYC version) |  **98 %**  |      **8 ms**      |    125 file/sec    |
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> | [chardet](https://crates.io/crates/chardet)                                                 |      8 ms       |      2 ms       |     0.2 ms      |
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> | [chardetng](https://crates.io/crates/chardetng)                                             |      14 ms      |      5 ms       |     0.5 ms      |
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> | charset-normalizer-rs                                                                       |      12 ms      |      5 ms       |     0.7 ms      |
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> | [charset-normalizer](https://github.com/Ousret/charset_normalizer) (Python + MYPYC version) |      94 ms      |      37 ms      |      3 ms       |
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> | Package                                                                                     | 99th percentile | 95th percentile | 50th percentile |
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> Stats are generated using 400+ files using default parameters. These results might change at any time.
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> Rust version dataset has been reduced as number of supported encodings is lower than in Python version.
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> In Rust version only encoding from [WhatWG standard](https://encoding.spec.whatwg.org) are supported.
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> Every charset detector heavily depends on sufficient content. In common cases, do not bother run detection on very tiny content.
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/README.md)

> | [chardet](https://crates.io/crates/chardet)                                                 |   82.6 %   |       2.2 ms       |    450 file/sec    |
>
> — [github.com/nickspring/charset-normalizer-rs/blob/0edaf3990b8d33db7e…](https://github.com/nickspring/charset-normalizer-rs/blob/0edaf3990b8d33db7e0709ec1c6336e4e35b91ab/README.md)

> [profile.release] opt-level = 3 lto = "fat"
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/Cargo.toml)

> encoding = "0.2.33"
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/Cargo.toml)

> #[cached(size = 2048)]
>
> — [github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f5…](https://github.com/nickspring/charset-normalizer-rs/blob/1bcded52e1791e12f57d3cae6758bbc4718ae038/src/md.rs)

> | charset-normalizer |   98 %   |       0.4 ms       |
>
> — [github.com/jawah/charset_normalizer/blob/0b45fe26ec06006533c4b038fe…](https://github.com/jawah/charset_normalizer/blob/0b45fe26ec06006533c4b038fe239a01957e9d71/README.md)

> | charset-normalizer |     1.9 ms      |     0.9 ms      |     0.2 ms      |
>
> — [github.com/jawah/charset_normalizer/blob/0b45fe26ec06006533c4b038fe…](https://github.com/jawah/charset_normalizer/blob/0b45fe26ec06006533c4b038fe239a01957e9d71/README.md)

> _updated as of November 2026 using CPython 3.12, Charset-Normalizer 3.5.3, and Chardet 7.7 inside a (libc Debian) container. The host CPU is a 13th gen Intel mobile CPU.
>
> — [github.com/jawah/charset_normalizer/blob/0b45fe26ec06006533c4b038fe…](https://github.com/jawah/charset_normalizer/blob/0b45fe26ec06006533c4b038fe239a01957e9d71/README.md)

> Stats are generated using 477 files using default parameters.
>
> — [github.com/jawah/charset_normalizer/blob/0b45fe26ec06006533c4b038fe…](https://github.com/jawah/charset_normalizer/blob/0b45fe26ec06006533c4b038fe239a01957e9d71/README.md)

</details>
