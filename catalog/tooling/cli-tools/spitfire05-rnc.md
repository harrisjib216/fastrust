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

## Evidence

<details>
<summary>1 quote from the sources, checked 2026-12-08</summary>

> One of the main developement goals, was to achieve conversion times not worse that the ones of `dos2unix`. On Linux host, the performance is roughly similar (about 0.1s difference when converting ~100MB file), while on windows `rnc` is twice as fast as `dos2unix` (version downloaded from https://sourceforge.net/projects/dos2unix/).
>
> — [github.com/spitfire05/rnc/blob/a190f105f43a5963b698d24490b05deb4893…](https://github.com/spitfire05/rnc/blob/a190f105f43a5963b698d24490b05deb4893145a/README.md)

</details>
