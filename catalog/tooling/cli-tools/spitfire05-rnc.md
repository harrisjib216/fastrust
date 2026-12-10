# rnc / newline-converter (line-ending converter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> dos2unix-like line-ending converter in Rust that its author reports as level with dos2unix on Linux and twice as fast on Windows, without published timings.

| | |
|---|---|
| **Beats** | dos2unix (the C tool; the SourceForge build on Windows) |
| **Claimed result** | Linux: roughly similar to dos2unix, about 0.1s difference converting a ~100MB file; Windows: twice as fast as dos2unix. |
| **Workload** | Converting line endings in a file of about 100 MB |
| **Metric** | wall-clock time |
| **OS** | Linux and Windows |
| **Measured** | 2020-05 |
| **Last commit** | 2023-03-23 |
| **Platforms** | Linux, Windows, macOS, Android shell (written for platforms where dos2unix is missing or broken) |
| **Install** | cargo install rust-newline-converter-cli (binary rnc); cargo add newline-converter for the library |
| **Links** | [repository](https://github.com/spitfire05/rnc) · [documentation](https://docs.rs/newline-converter) · [benchmark](https://github.com/spitfire05/rnc/blob/a190f105f43a5963b698d24490b05deb4893145a/README.md) |

## Verdict

The README's own goal is parity, and that is what it reports on Linux: roughly the same speed as dos2unix, about 0.1 s apart on a ~100MB file. The 'twice as fast' on Windows is a single sentence with no timings, file or machine.

**Why tier D:** First-party prose only: no timings, hardware, versions or benchmark command for the dos2unix comparison.

## Use it when

- dos2unix is missing or broken on the platform (the stated motivation)
- You want line-ending conversion as a library call (newline-converter)

## Skip it when

- dos2unix is available and speed is the reason: no measured advantage on Linux

## How it is fast

The library converts whole buffers in one pass over the bytes, handling only valid newline sequences (\r\n and \n), and the CLI streams files through it.

## What it costs

- A lone \r is not treated as a newline, unlike some dos2unix modes

## Problems with the evidence

- No published timings at all, only a sentence
- The CLI flags are not compatible with dos2unix
- An independent Criterion run in the README of the competing newline_normalizer crate (2025, AMD Ryzen 9 9900X, rustc 1.86.0) measured the library half, newline-converter 0.3.0 (still the latest release), converting a 608 KB CRLF text to LF in 680.12 µs, slower than a plain regex replace_all at 289.84 µs and 7.6x slower than newline_normalizer's 89.150 µs, and to CRLF in 345.27 µs against 138.26 µs; it does not test the CLI against dos2unix.

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-10</summary>

> One of the main developement goals, was to achieve conversion times not worse that the ones of `dos2unix`. On Linux host, the performance is roughly similar (about 0.1s difference when converting ~100MB file), while on windows `rnc` is twice as fast as `dos2unix` (version downloaded from https://sourceforge.net/projects/dos2unix/).
>
> — [github.com/spitfire05/rnc/blob/a190f105f43a5963b698d24490b05deb4893…](https://github.com/spitfire05/rnc/blob/a190f105f43a5963b698d24490b05deb4893145a/README.md)

> | Case | `newline-converter` | `regex` replace all | This crate (`newline_normalizer`) |
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/README.md)

> The Adventures of Sherlock Holmes (608kb) | ~680.12 µs | ~289.84 µs | ~89.150 µs 🚀
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/README.md)

> The Adventures of Sherlock Holmes (608kb) | ~345.27 µs | ~138.26 µs 🚀
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/README.md)

> Hardware: AMD Ryzen 9 9900X 12-Core Processor with 64 GB RAM. Rust version: rustc 1.86.0 (05f9846f8 2025-03-31)
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/README.md)

> newline-converter = "0.3.0"
>
> — [github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7ca…](https://github.com/digitalcortex/newline_normalizer/blob/61f6106a9507d2e7caca3b6c8f69368d5d0e7aaf/Cargo.toml)

</details>
