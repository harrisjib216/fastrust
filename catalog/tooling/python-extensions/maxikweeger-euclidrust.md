# EuclidRust (FITS image statistics and cutouts for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust with PyO3 bindings (optional CUDA kernels through NVRTC)` · `MIT` · 🟢 active

> Rust FITS reader for Python that computes image statistics 3.6-10x faster and cuts out stamps 12-15x faster than astropy on Euclid survey tiles, with identical results.

| | |
|---|---|
| **Beats** | astropy 8.0.2 (astropy.io.fits with numpy 2.5.4, and astropy.wcs for cutouts), the standard Python FITS stack |
| **Claimed result** | Raw 1.47 GB tile, min / max / mean (ms): astropy 478 vs 132 on an i7-8559U, 1,187 vs 119 on an i9-10850K. 50×50 cutout: 2.70 vs 0.22 (i7), 3.33 vs 0.23 (i9). Rice-compressed 0.31 GB tile: 3,603 vs 1,211 (i7), 3,849 vs 384 (i9), 67 on an RTX 4070 Ti. Batch on real frames: 48 NISP HDUs 484 ms vs 102 ms (loop) / 72 ms (batch); 1000 cutouts 108 ms (astropy, WCS built once) vs 216 ms (loop) / 39 ms (batch). |
| **Workload** | Statistics and RA/Dec cutouts on Euclid Q1 data: the NISP Y-band MER mosaic (1.47 GB raw, 0.31 GB Rice-compressed copy), NISP and VIS calibrated frames with 48 and 144 image HDUs, and 40 small files; data in the OS page cache, medians of several runs. |
| **Metric** | time per operation (ms, median) |
| **Hardware** | Intel Core i7-8559U (4 cores/8 threads, 31 GiB, Linux) and Intel Core i9-10850K (10 cores/20 threads, 64 GiB, Windows 11) with an RTX 4070 Ti |
| **OS** | Debian 13 (Linux 6.12) and Windows 11 |
| **Toolchain** | Rust 1.100, release profile lto = "fat", codegen-units = 1, opt-level = 3; Python 3.13.5 and 3.12.10 |
| **Measured** | 2026 |
| **Last commit** | 2026-11-14 |
| **Platforms** | Tested on Linux x86_64; Windows used for the i9 benchmark; macOS untested |
| **Install** | git clone the repository and pip install it (builds with maturin and a Rust toolchain) |
| **Links** | [repository](https://github.com/maxikweeger/euclidrust) · [benchmark](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/benchmarks/COMPARISON.md) |

## Verdict

On a real 1.47 GB Euclid tile EuclidRust computed min/max/mean 3.6x faster than astropy on a 4-core i7 and 10x faster on a 10-core i9, and cut out 50x50 stamps 12-15x faster, with identical results. The README itself says the gain combines using every core with avoiding numpy's big-endian byte swap, and its batch table shows astropy ahead (108 ms vs 216 ms) for 1000 cutouts when astropy builds the WCS once and EuclidRust is called in a loop.

**Why tier A:** Public benchmark script and per-machine results, the CPUs, OS and library versions named, Rust 1.100 and the release profile (fat LTO, one codegen unit) stated; first-party.

## Use it when

- You compute statistics or many RA/Dec cutouts over large FITS images, especially tile-compressed ones, from Python
- You batch many small cutouts or many HDUs into one call

## Skip it when

- You need astropy's broader FITS feature set (tables, writing, the full WCS distortion zoo) or its maturity
- You do repeated cutouts from one open file in a Python loop: astropy with the WCS built once was faster (108 ms vs 216 ms per 1000) unless you use EuclidRust's batch call

## How it is fast

FITS stores numbers big-endian; numpy has to byte-swap every value before computing and astropy runs on one core. EuclidRust reads and decodes (including Rice tile decompression) in parallel across all cores in Rust and folds the byte swap into the reduction, releasing the GIL while it works; an optional GPU path helps compressed files and images already in GPU memory.

## What it costs

- Narrow scope: statistics, cutouts and Parquet export for image HDUs, not a general FITS library
- Built from source with a Rust toolchain; not on PyPI

## Problems with the evidence

- Part of the gain is parallelism on a multi-core CPU and part is avoiding numpy's big-endian path, which the README measured as unusually slow on its Windows machine
- Written by an AI coding agent under the author's direction, and labelled experimental by the author
- Measured on real Euclid data but only on the file types listed in the README; no compressed Euclid file was available, so compressed support was tested on recompressed copies

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> | min / max / mean of the whole image | 478 | 1,187 | 132 | 119 | 194 |
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/benchmarks/COMPARISON.md)

> | 50×50 cutout by RA/Dec | 2.70 | 3.33 | 0.22 | 0.23 | (runs on the CPU) |
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/benchmarks/COMPARISON.md)

> | min / max / mean of the whole image | 3,603 | 3,849 | 1,211 | 384 | 67.3 |
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/benchmarks/COMPARISON.md)

> | i7 (NUC) | Intel(R) Core(TM) i7-8559U CPU @ 2.70GHz | 8 | 31.2 GiB | Linux 6.12.115+deb13.1-amd64 (Python 3.13.5) | none used |
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/benchmarks/COMPARISON.md)

> | i9 (PC) | Intel(R) Core(TM) i9-10850K CPU @ 3.60GHz | 20 | 63.8 GiB | Windows 11 (Python 3.12.10) | RTX 4070 Ti |
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/benchmarks/COMPARISON.md)

> | Rice-compressed tile 0.31 GB: min / max / mean | 3,603 | 3,849 | 1,211 | 384 | **67** |
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/README.md)

> | Raw tile 1.47 GB: min / max / mean | 478 | 1,187 | 132 | 119 | 194 |
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/README.md)

> | Stats of the 48 image HDUs of a NISP frame (799 MB) | 484 ms | 102 ms | 72 ms |
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/README.md)

> | 1000 cutouts 50×50 from the 1.47 GB mosaic | 108 ms (WCS built once) / 2835 ms (WCS and file reopened each time) | 216 ms | 39 ms |
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/README.md)

> (numpy 2.5.4, astropy 8.0.2)
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/README.md)

> Tested on Debian 13 (x86_64) with Python 3.13 and Rust 1.100, on an Intel Core
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/README.md)

> The speed-ups over astropy are real for the user, who runs astropy as it is, but they combine two things: using every core, and not byte-swapping.
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/README.md)

> Every result is identical to astropy's and to the single calls'.
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/README.md)

> **About this project.** The code, benchmarks and documentation here were
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/README.md)

> lto = "fat"
>
> — [github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b12…](https://github.com/maxikweeger/euclidrust/blob/8de6ad5f7d234e77cdcadec36b126fde9c530610/euclidrust/Cargo.toml)

</details>
