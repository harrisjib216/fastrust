# FerrumPixel (Rust image preprocessing pipeline for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (PyO3, image crate, rayon)` · `MIT OR Apache-2.0` · 🟢 active

> A Rust image-preprocessing chain for Python that is slower than OpenCV per image (0.54x) and wins batches only by using all cores against a sequential baseline.

| | |
|---|---|
| **Beats** | The same 8-op chain in PIL, OpenCV 5.0.0 and NumPy |
| **Claimed result** | Batch full chain N=128: 1181.05 ms vs 2220.94 ms (1.88x, rayon vs sequential baseline); N=8 1.42x; resize 1.90x; single image 31.13 ms vs 16.92 ms (0.54x, slower) |
| **Workload** | 8-op preprocessing chain (resize, crop, rotate, brightness, contrast, equalize, sharpen, normalize) on a 512x512 image, single and in batches of 8 and 128 |
| **Metric** | pytest-benchmark wall time |
| **Hardware** | AMD Zen 3, 8 physical / 16 logical cores, 16.5 GB |
| **OS** | Windows 11 (10.0.26200) |
| **Toolchain** | rustc 1.94.0; Python 3.11.9; numpy 2.4.6, opencv 5.0.0, pillow 12.3.0 |
| **Last commit** | 2026-08-21 |
| **Platforms** | CPython wheels |
| **Install** | pip install ferrumpixel |
| **Links** | [repository](https://github.com/shivammalge/ferrumpixel) · [documentation](https://pypi.org/project/ferrumpixel/) · [benchmark](https://github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3d7082cfca886d/benches/reports/phase4_report.md) |

## Verdict

The project is open that it missed its own targets. A single-image full chain is slower than the baseline: 31.13 ms vs 16.92 ms (0.54x). The batch wins of 1.42x (N=8) and 1.88x (N=128) come from rayon running across the machine's 16 logical cores, while the baseline in benches/test_bench.py processes images one at a time in a Python list comprehension. At 108.4 vs 57.6 img/s on 16 threads, FerrumPixel is much slower per core. The report blames its scalar sharpen convolution and unfused passes against OpenCV's SIMD kernels. Resize alone is 1.90x. The batch benchmark repeats one 512x512 image N times.

**Why tier A:** Public pytest-benchmark and criterion harness with a parity gate, plus a committed report stating CPU, OS, rustc 1.94.0, Python 3.11.9 and library versions; first-party.

## Use it when

- You serve many concurrent preprocessing requests from Python threads and want the GIL released

## Skip it when

- You process single images: OpenCV is about twice as fast
- You can already parallelize OpenCV over a batch

## How it is fast

Batches spread images across rayon threads with the GIL released; individual ops are mostly scalar loops.

## What it costs

- Lower peak RSS in batch (0.88x)

## Problems with the evidence

- Batch wins are multi-threaded vs a sequential baseline
- Single-image chain is slower than OpenCV
- Batch repeats one image

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | N=8 | 95.58 ms | 136.17 ms | **1.42x** | 83.7 img/s | 58.8 img/s | | **N=128** | **1181.05 ms** | **2220.94 ms** | **1.88x** | **108.4 img/s** | **57.6 img/s** |
>
> — [github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3…](https://github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3d7082cfca886d/benches/reports/phase4_report.md)

> | Single image, full chain, p50 | ≥3x faster | **0.54x** (31.13 ms vs 16.92 ms) | ❌ **missed** — slower than baseline |
>
> — [github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3…](https://github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3d7082cfca886d/benches/reports/phase4_report.md)

> | CPU | AMD (Family 25 / Zen 3), 8 physical / 16 logical cores |
>
> — [github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3…](https://github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3d7082cfca886d/benches/reports/phase4_report.md)

> | Rust | rustc 1.94.0 / cargo 1.94.0 |
>
> — [github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3…](https://github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3d7082cfca886d/benches/reports/phase4_report.md)

> | `resize` alone | **1.90x faster** |
>
> — [github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3…](https://github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3d7082cfca886d/README.md)

>         return np.stack([baseline_chain(p) for p in batch_paths])
>
> — [github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3…](https://github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3d7082cfca886d/benches/test_bench.py)

>     batch_paths = [image_paths[1]] * n
>
> — [github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3…](https://github.com/shivammalge/ferrumpixel/blob/85d551e66c4239382fd022fb6a3d7082cfca886d/benches/test_bench.py)

</details>
