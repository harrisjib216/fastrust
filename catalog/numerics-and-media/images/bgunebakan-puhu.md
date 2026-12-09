# Puhu (Pillow-compatible image library for Python, in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Pillow-like image API on Rust's image crate that opens and saves about 1.5-2x faster than Pillow but resizes and thumbnails slower.

| | |
|---|---|
| **Beats** | Pillow 12.0.0 |
| **Claimed result** | 4000x3000 JPEG: open_save 192.1 vs 105.1 ms (1.83× faster); crop 141.0 vs 89.9 ms (1.57×); resize 198.4 vs 226.6 ms (0.88×, Pillow faster); thumbnail 91.7 vs 192.9 ms (0.48×, Pillow faster); pipeline 198.5 vs 222.0 ms (0.89×) |
| **Workload** | Twelve single-image operations on a 4000x3000 JPEG (open, crop, resize, rotate, thumbnail, paste and so on, then save as PNG), each timed by hyperfine over 30 runs after 3 warmups |
| **Metric** | hyperfine mean ± σ |
| **Hardware** | MacBook Air M3 (2024), 16 GB RAM |
| **OS** | macOS 15.7.1 |
| **Toolchain** | Puhu 0.3.0, Pillow 12.0.0 |
| **Last commit** | 2026-05-25 |
| **Platforms** | CPython 3.8+ wheels |
| **Install** | pip install puhu |
| **Links** | [repository](https://github.com/bgunebakan/puhu) · [documentation](https://puhu.readthedocs.io/en/latest/) · [benchmark](https://github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95d40f6/BENCHMARKS.md) |

## Verdict

The README promises 'significantly better performance for common image operations', but its own hyperfine table is mixed: open-and-save and simple edits are 1.5-2.0x faster, while LANCZOS resize (0.88x), thumbnail (0.48x) and a resize-crop-rotate pipeline (0.89x) are slower than Pillow. Each case is a whole JPEG decode plus PNG encode, so the codecs dominate.

**Why tier C:** First-party; library versions, machine and hyperfine settings are stated, but the benchmark scripts are not in the repository and no Python version or date is given.

## Use it when

- Simple open, crop, rotate, paste and save scripts where a 1.5-2x gain over Pillow helps

## Skip it when

- Resize- or thumbnail-heavy pipelines, which were slower than Pillow
- Code relying on Pillow features outside the subset Puhu implements

## How it is fast

Decoding, encoding and simple pixel operations run in the Rust image crate; where Pillow's tuned C resampling is in play (LANCZOS resize and thumbnail), Pillow stays ahead.

## What it costs

- Alpha status and a partial Pillow API

## Problems with the evidence

- Measured with Puhu 0.3.0; the current release is 0.4.1
- Not clear whether hyperfine timed whole Python processes, which would include interpreter start and import
- The rotate row has a ±188.5 ms spread on Pillow's side

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Puhu provides a Pillow-compatible API while delivering significantly better performance for common image operations.
>
> — [github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95…](https://github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95d40f6/README.md)

> - Puhu: 0.3.0   - Pillow: 12.0.0
>
> — [github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95…](https://github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95d40f6/BENCHMARKS.md)

> Same Macbook Air M3, 2024, 16GB RAM, macOS 15.7.1
>
> — [github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95…](https://github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95d40f6/BENCHMARKS.md)

> | `open_save`   | Open JPEG and save as PNG (disk I/O)                          |          192.1 ± 3.7 |        105.1 ± 4.9 |          **1.83 ± 0.09× faster** | | `resize`      | Open, resize to 800×600 (LANCZOS), save PNG                   |          198.4 ± 3.9 |       226.6 ± 10.3 | **0.88 ± 0.04×** (Pillow faster) | | `crop`        | Open, crop a sub-rectangle, save PNG                        …
>
> — [github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95…](https://github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95d40f6/BENCHMARKS.md)

> | `thumbnail`   | Open, generate 128 px thumbnail (LANCZOS), save PNG           |           91.7 ± 4.2 |        192.9 ± 8.7 | **0.48 ± 0.03×** (Pillow faster) |
>
> — [github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95…](https://github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95d40f6/BENCHMARKS.md)

> | `pipeline`    | Open → resize → crop → 180° rotate → save PNG                 |          198.5 ± 4.1 |       222.0 ± 13.4 | **0.89 ± 0.06×** (Pillow faster) |
>
> — [github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95…](https://github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95d40f6/BENCHMARKS.md)

> Single large (4000x3000) JPEG input image.
>
> — [github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95…](https://github.com/bgunebakan/puhu/blob/5d7a73ec5433dd7e0a31e9016de2bfcea95d40f6/BENCHMARKS.md)

</details>
