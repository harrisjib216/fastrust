# yore (OEM code page decoding and encoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Single-byte OEM code page (CP437, CP850, CP874 and others) decoder and encoder; its 2021 report decodes non-ASCII text about 8x faster than encoding_rs but pure ASCII about 2x slower.

| | |
|---|---|
| **Beats** | encoding_rs 0.8.28 (Firefox's encoding library, the default for legacy encodings) with SIMD enabled; oem_cp 1.1.0 also measured |
| **Claimed result** | 4096-byte CP874 input, decode with error checking: extended text yore 2.3978 us vs encoding_rs 19.875 us and oem_cp 22.931 us; mostly ASCII 1.5729 us vs 3.6154 us; pure ASCII 130.56 ns vs 66.471 ns (encoding_rs faster). Encode extended 14.145 us vs 16.854 us. About 8.3x, 2.3x, 0.5x and 1.2x (derived from page data) |
| **Workload** | Decode and encode 4096 bytes in code page 874 (Thai) with error checking: all-ASCII, mostly-ASCII and extended-character inputs |
| **Metric** | Time per operation (Criterion slope estimate) |
| **Toolchain** | nightly Rust with RUSTFLAGS="-C target-cpu=native" (RUSTC_BOOTSTRAP to enable encoding_rs SIMD) |
| **Measured** | 2021 |
| **Last commit** | 2026-07-17 |
| **Platforms** | Any Rust target; no_std with or without an allocator |
| **Install** | cargo add yore |
| **Links** | [repository](https://github.com/bonega/yore) · [documentation](https://docs.rs/yore) · [benchmark](https://bonega.github.io/yore-criterion/report/index.html) |

## Verdict

The README's 'Fast performance' link goes to a 2021 Criterion report for yore 0.3.0 on CP874: decoding 4 KiB of extended (non-ASCII) text took 2.3978 us against 19.875 us for encoding_rs (about 8.3x faster) and mostly-ASCII text 1.5729 us vs 3.6154 us (about 2.3x), but pure ASCII took 130.56 ns against 66.471 ns (encoding_rs about 2x faster), and encoding gained only about 1.2x. The report predates yore 1.0 and 2.x and has not been regenerated.

**Why tier C:** First-party Criterion report with the benchmark flags described (nightly, target-cpu=native so encoding_rs can use SIMD), but no hardware or rustc version, and for a version several majors old.

## Use it when

- Decoding DOS/OEM code pages (CP437, CP850, CP866 and many others) that encoding_rs does not support at all
- Inputs with many non-ASCII bytes in a single-byte code page

## Skip it when

- Text is almost entirely ASCII and the encoding is one encoding_rs supports
- You need streaming decoding, BOM sniffing or multi-byte encodings, which yore does not provide

## How it is fast

Each code page is generated into lookup tables at build time, so decoding a byte is a table load, and results are returned as Cow so all-ASCII input need not be copied; encoding_rs's SIMD fast path wins on pure ASCII but its general single-byte decoder is slower on non-ASCII text.

## What it costs

- Single-byte code pages only
- Slower than encoding_rs's SIMD path on pure ASCII input

## Problems with the evidence

- Measured on yore 0.3.0 and encoding_rs 0.8.28 in 2021; yore is now 2.x and the report has not been rerun
- Only one code page (CP874) is benchmarked, and no hardware is stated
- encoding_rs needs nightly and RUSTC_BOOTSTRAP to enable its SIMD path, which typical builds do not have

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> * [Fast performance](https://bonega.github.io/yore-criterion/report/index.html)
>
> — [github.com/bonega/yore/blob/ffba41eba10cd54aae343ef984e6f01ec78c996…](https://github.com/bonega/yore/blob/ffba41eba10cd54aae343ef984e6f01ec78c9966/README.md)

> `encoding_rs` supports only a few of the encodings that `oem_cp` and `yore` support.
>
> — [github.com/bonega/yore/blob/ffba41eba10cd54aae343ef984e6f01ec78c996…](https://github.com/bonega/yore/blob/ffba41eba10cd54aae343ef984e6f01ec78c9966/README.md)

> RUSTC_BOOTSTRAP=encoding_rs RUSTFLAGS="-C target-cpu=native" cargo +nightly bench
>
> — [github.com/bonega/yore/blob/28198ff8d4e487a8f7e6a477fe7cbc19313618c…](https://github.com/bonega/yore/blob/28198ff8d4e487a8f7e6a477fe7cbc19313618c0/benchmark/README.md)

> Codepage cp874 is used for all benchmarks.
>
> — [github.com/bonega/yore/blob/28198ff8d4e487a8f7e6a477fe7cbc19313618c…](https://github.com/bonega/yore/blob/28198ff8d4e487a8f7e6a477fe7cbc19313618c0/benchmark/README.md)

> decode_checked/extended/yore 0.3.0/4096
>
> — [bonega.github.io/yore-criterion/decode_checked_extended/yore%200.3.…](https://bonega.github.io/yore-criterion/decode_checked_extended/yore%200.3.0/4096/report/index.html)

> Slope 2.3943 us 2.3978 us 2.4018 us
>
> — [bonega.github.io/yore-criterion/decode_checked_extended/yore%200.3.…](https://bonega.github.io/yore-criterion/decode_checked_extended/yore%200.3.0/4096/report/index.html)

> Slope 19.810 us 19.875 us 19.938 us
>
> — [bonega.github.io/yore-criterion/decode_checked_extended/encoding_rs…](https://bonega.github.io/yore-criterion/decode_checked_extended/encoding_rs_%200.8.28/4096/report/index.html)

> Slope 22.884 us 22.931 us 22.979 us
>
> — [bonega.github.io/yore-criterion/decode_checked_extended/oem_cp%201.…](https://bonega.github.io/yore-criterion/decode_checked_extended/oem_cp%201.1.0/4096/report/index.html)

> Slope 1.5607 us 1.5729 us 1.5849 us
>
> — [bonega.github.io/yore-criterion/decode_checked_mostly_ascii/yore%20…](https://bonega.github.io/yore-criterion/decode_checked_mostly_ascii/yore%200.3.0/4096/report/index.html)

> Slope 3.5765 us 3.6154 us 3.6532 us
>
> — [bonega.github.io/yore-criterion/decode_checked_mostly_ascii/encodin…](https://bonega.github.io/yore-criterion/decode_checked_mostly_ascii/encoding_rs_%200.8.28/4096/report/index.html)

> Slope 130.46 ns 130.56 ns 130.68 ns
>
> — [bonega.github.io/yore-criterion/decode_checked_ascii/yore%200.3.0/4…](https://bonega.github.io/yore-criterion/decode_checked_ascii/yore%200.3.0/4096/report/index.html)

> Slope 66.423 ns 66.471 ns 66.522 ns
>
> — [bonega.github.io/yore-criterion/decode_checked_ascii/encoding_rs_%2…](https://bonega.github.io/yore-criterion/decode_checked_ascii/encoding_rs_%200.8.28/4096/report/index.html)

> Slope 14.131 us 14.145 us 14.159 us
>
> — [bonega.github.io/yore-criterion/encode_checked_extended/yore%200.3.…](https://bonega.github.io/yore-criterion/encode_checked_extended/yore%200.3.0/4096/report/index.html)

> Slope 16.843 us 16.854 us 16.867 us
>
> — [bonega.github.io/yore-criterion/encode_checked_extended/encoding_rs…](https://bonega.github.io/yore-criterion/encode_checked_extended/encoding_rs_%200.8.28/4096/report/index.html)

</details>
