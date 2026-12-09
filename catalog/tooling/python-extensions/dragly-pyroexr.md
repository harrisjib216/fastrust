# pyroexr (Python wrapper around the Rust exr crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · No open-source license · `Rust (exr crate via PyO3 and rust-numpy)` · 🔴 abandoned

> Minimal PyO3 wrapper that loads OpenEXR images through the Rust exr crate, reported to turn minute-long loads with the OpenEXR Python package into a few seconds.

| | |
|---|---|
| **Beats** | The OpenEXR Python package (bindings to the C++ OpenEXR library) |
| **Claimed result** | Directional: a file 'took over a minute to load in OpenEXR' and 'takes only a few seconds to load using this crate' (no exact figures) |
| **Workload** | Opening large multi-channel OpenEXR image files from Python into NumPy arrays |
| **Metric** | file load time |
| **Measured** | 2022-08 |
| **Last commit** | 2022-09-02 |
| **Platforms** | Python 3.10+ (abi3 wheels), Linux and Windows |
| **Install** | pip install pyroexr |
| **Links** | [repository](https://github.com/dragly/pyroexr) · [benchmark](https://dragly.org/2022/08/27/speeding-up-loading-openexr-in-python/) |

## Verdict

The author reports that large production EXR files that took 'more than a minute' to open with the OpenEXR Python package load in 'a few seconds' through the exr crate, attributing it to exr's multithreaded decoding. That is a single anecdote with no file sizes, compression types, timings or hardware, and the wrapper supports only single-layer files loaded whole; it has not been updated since September 2022.

**Why tier D:** Directional first-party anecdote in a blog post; no measured numbers, files or benchmark code.

## Use it when

- Reading large single-layer EXR files into NumPy where the OpenEXR package is the bottleneck

## Skip it when

- Multi-layer files, partial or streamed reads, or writing EXR: the wrapper only loads whole single-layer images
- You need a licensed, maintained dependency: the repository has no license file and no commits since 2022

## How it is fast

Delegates decoding to the exr crate, which decompresses blocks on multiple threads, and hands channels to Python as NumPy arrays.

## What it costs

- Loads the entire image into memory
- Only the functionality the author needed is exposed

## Problems with the evidence

- No timings, file sizes, compression methods or hardware are given
- The repository has no license, so it can only be studied, not reused
- Unmaintained since September 2022

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Unfortunately, the Python package OpenEXR loads these files quite slowly. A single one of our files can easily take more than a minute to open.
>
> — [dragly.org/2022/08/27/speeding-up-loading-openexr-in-python/](https://dragly.org/2022/08/27/speeding-up-loading-openexr-in-python/)

> A file that took over a minute to load in OpenEXR takes only a few seconds to load using this crate. The speed seems to be due to exr using multithreading to load the files
>
> — [dragly.org/2022/08/27/speeding-up-loading-openexr-in-python/](https://dragly.org/2022/08/27/speeding-up-loading-openexr-in-python/)

> For instance, the package assumes you want to load the entire file into memory and that there is only one layer in the file.
>
> — [github.com/dragly/pyroexr/blob/b5dbe783f15810646b11ab1d4b5fc2ea54bb…](https://github.com/dragly/pyroexr/blob/b5dbe783f15810646b11ab1d4b5fc2ea54bb5154/README.md)

</details>
