# augrs (Rust image augmentation for Python, Albumentations-style)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3, SIMD kernels)` · `MIT OR Apache-2.0` · 🟢 active

> Rust image-augmentation library for Python that runs an Albumentations-style detection pipeline about 2x faster per thread and scales across threads without worker processes.

| | |
|---|---|
| **Beats** | Albumentations 2.0.8 (OpenCV limited to one thread per worker) |
| **Claimed result** | Detection, images/s: Albumentations 1 thread 230 vs augrs 417 (per-image) / 461 (augment_batch); 4 workers: Albumentations processes 757 vs augrs 4 Python threads 1504 / augment_batch(4) 1393. Single thread about 1.8-2x; four threads about 1.7-2x |
| **Workload** | Detection and segmentation augmentation pipelines on 300 COCO val2017 images (mean 482x577) with boxes or masks |
| **Metric** | Images per second (median of 3 runs) |
| **Hardware** | Intel i9-13900H laptop (P- and E-cores) |
| **OS** | Linux under WSL2 |
| **Last commit** | 2026-10-12 |
| **Platforms** | CPython wheels on PyPI |
| **Install** | pip install augrs-py |
| **Links** | [repository](https://github.com/dat-cool-repo/augrs) · [documentation](https://pypi.org/project/augrs-py/) · [benchmark](https://github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368bc003c02dd/README.md#benchmarks) |

## Verdict

On 300 COCO images with a realistic detection pipeline (random resized crop, flip, affine, color jitter, blur, normalize) augrs does 417-461 images/s on one thread against Albumentations' 230, and 1,393-1,504 images/s on four threads against 757 for four Albumentations worker processes. Results report medians with every run listed, and the README warns that the shared laptop varied by up to ±25%. The process-pool baseline excludes returning outputs to the parent, which a real DataLoader pays, so it flatters Albumentations if anything.

**Why tier C:** First-party with the pipeline, dataset and machine stated (i9-13900H under WSL2), but on a noisy shared laptop with no Rust or Python versions.

## Use it when

- CPU-bound PyTorch data loading with Albumentations-style detection or segmentation augmentation

## Skip it when

- You rely on Albumentations transforms augrs does not implement

## How it is fast

Transforms run as AVX2 Rust kernels with the GIL released, and box/mask bookkeeping happens in Rust too, so several Python threads or augment_batch can augment in parallel without a process pool.

## What it costs

- Subset of Albumentations' transform catalogue

## Problems with the evidence

- Shared, noisy laptop with up to ±25% run-to-run variation
- Alpha release

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> augrs vs Albumentations 2.0.8 on 300 COCO val2017 images (mean 482x577, 2145 boxes)
>
> — [github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368b…](https://github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368bc003c02dd/README.md)

> | Albumentations, 1 thread | 230 [259, 230, 221] | 221 [303, 221, 213] |
>
> — [github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368b…](https://github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368bc003c02dd/README.md)

> | Albumentations, 4 processes (fork pool, no result transfer) | 757 [796, 757, 685] | 794 [891, 705, 794] |
>
> — [github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368b…](https://github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368bc003c02dd/README.md)

> | augrs, 1 thread, per-image `t(...)` calls | **417** [417, 397, 418] | **389** [389, 374, 396] | | augrs, `augment_batch(num_threads=1)` | **461** [474, 457, 461] | **407** [407, 396, 409] | | augrs, 4 Python threads calling `t(...)` | **1504** [1613, 1504, 1463] | **1310** [1293, 1310, 1325] |
>
> — [github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368b…](https://github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368bc003c02dd/README.md)

> | augrs, `augment_batch(num_threads=4)` | **1393** [1493, 1332, 1393] | **1348** [1382, 1348, 1254] |
>
> — [github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368b…](https://github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368bc003c02dd/README.md)

> Machine: Intel i9-13900H laptop (P- and E-cores) under WSL2.
>
> — [github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368b…](https://github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368bc003c02dd/README.md)

> - **Single thread:** augrs is about 1.8-2x Albumentations. - **Four threads:** about 1.7-2x Albumentations' 4 worker processes
>
> — [github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368b…](https://github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368bc003c02dd/README.md)

> single runs vary by up to ±25%
>
> — [github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368b…](https://github.com/dat-cool-repo/augrs/blob/1707c3db8a0a00907f794637373368bc003c02dd/README.md)

</details>
