# orz (ROLZ compressor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Compression](../README.md) › [Zstandard, LZ4, Snappy and Brotli](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A ROLZ + Huffman compressor that matches xz -6 and zstd -19 sizes on enwik8 while encoding about 13x faster, but decodes about 7x slower than zstd.

| | |
|---|---|
| **Beats** | xz -6, zstd -19/-15/-10, bzip2 -9, brotli -7 to -9 and gzip -6 command-line tools on enwik8 |
| **Claimed result** | enwik8 (100MB), compressed bytes / encode / decode: orz -l2 26,892,825 / 3.360s / 0.578s; xz -6 26,665,156 / 44.936s / 0.812s; zstd -19 26,944,223 / 45.985s / 0.085s; orz -l1 27,217,825 / 2.503s / 0.588s; orz -l0 27,898,433 / 1.773s / 0.603s; bzip2 -9 29,008,758 / 4.279s / 1.795s; zstd -10 30,697,508 / 1.958s / 0.082s; brotli -9 29,685,672 / 9.562s / 0.131s; gzip -6 36,548,933 / 2.441s / 0.107s. Encode about 13x faster than xz -6 and zstd -19 at a similar size, decode about 7x slower than zstd (derived from page data) |
| **Workload** | Compressing and decompressing enwik8 (the first 100 MB of English Wikipedia, from the Large Text Compression Benchmark) with each tool's command line; compressed size in bytes and wall-clock encode and decode time. |
| **Metric** | compressed size and time |
| **Toolchain** | cargo build --release with lto = true, codegen-units = 1, opt-level = 3 (the CI workflow uses nightly with -C target-feature=+aes) |
| **Last commit** | 2026-03-18 |
| **Platforms** | Anywhere Rust builds; also built as a staticlib/cdylib |
| **Install** | cargo install orz --git https://github.com/richox/orz --tag v1.6.2 (the orz crate on crates.io is an unrelated project) |
| **Links** | [repository](https://github.com/richox/orz) · [benchmark](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/README.md) |

## Verdict

On the README's enwik8 table orz -l2 lands between xz -6 and zstd -19 in size while encoding about 13x faster than either (derived from page data), and orz -l0 beats bzip2 -9 on size, encode and decode time. But decoding is 0.58 to 0.60 s against zstd's 0.085 s and gzip's 0.107 s, so it is a fast-encode, slow-decode codec, and the table states no hardware, date or version.

**Why tier C:** First-party table; the CI workflow that times the same tools is in the repository, but the README table has no hardware, date or orz version, and it lists gzip -6 and brotli -7/-8 where the workflow runs gzip -9 and brotli -6/-9.

## Use it when

- Archiving text-like data where you want close to xz/zstd -19 ratios without their encode time
- Write-once data that is decompressed rarely

## Skip it when

- Decompression speed matters: zstd and gzip decode enwik8 5 to 7 times faster
- You need a standard format other tools can read; orz has its own container
- Binary or already-compressed data: only enwik8 text is published

## How it is fast

Reduced-offset Lempel-Ziv: matches are coded as an index into a small per-context table of recent positions rather than a full offset, which makes match search cheap; the symbols then go through a move-to-front symbol-ranking transform and a static Huffman coder rather than a slower context-mixing or optimal-parsing stage.

## What it costs

- Asymmetric: decoding is about as slow as encoding at -l0
- Not published on crates.io under its own name; install from git

## Problems with the evidence

- Single-file, single-corpus table (enwik8 text only) with no hardware, OS, date or orz version stated
- The README table does not match the current CI workflow's tool levels (gzip -6 vs -9, brotli -7/-8 vs -6), so it was not produced by that workflow as written
- First-party: the author picked the competitor levels

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> benchmark for 100MB of Large Text Compression Benchmark (enwik8, see http://mattmahoney.net/dc/text.html):
>
> — [github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962…](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/README.md)

> | xz -6 | 26,665,156 | 44.936s | 0.812s | |**orz -l2**| 26,892,825 | 3.360s | 0.578s | | zstd -19 | 26,944,223 | 45.985s | 0.085s | |**orz -l1**| 27,217,825 | 2.503s | 0.588s | |**orz -l0**| 27,898,433 | 1.773s | 0.603s | | bzip2 -9 | 29,008,758 | 4.279s | 1.795s |
>
> — [github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962…](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/README.md)

> | brotli -9 | 29,685,672 | 9.562s | 0.131s |
>
> — [github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962…](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/README.md)

> | zstd -10 | 30,697,508 | 1.958s | 0.082s |
>
> — [github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962…](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/README.md)

> | gzip -6 | 36,548,933 | 2.441s | 0.107s |
>
> — [github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962…](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/README.md)

> orz is an optimized ROLZ (reduced offset Lempel-Ziv) general purpose data compressor.
>
> — [github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962…](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/README.md)

> then all encoded symbols are processed with a symbol ranking (aka Move-to-Front) transformer and a static huffman coder.
>
> — [github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962…](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/README.md)

> cargo install orz --git https://github.com/richox/orz --tag v1.6.2
>
> — [github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962…](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/README.md)

> (time gzip -9 < enwik8 >enwik8.gz)
>
> — [github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962…](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/.github/workflows/enwik8-benchmark.yml)

> toolchain: nightly
>
> — [github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962…](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/.github/workflows/enwik8-benchmark.yml)

> [profile.release] codegen-units = 1
>
> — [github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962…](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/Cargo.toml)

> lto = true opt-level = 3
>
> — [github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962…](https://github.com/richox/orz/blob/29414c69566529b1d87c2347889f36280c20b962/Cargo.toml)

</details>
