# rebinning (area-conserving 2D rebinning and image downscaling in Rust, PyPI: rebinning)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Images](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟡 stale

> A single-threaded Rust area-rebinning library that downscales images about 2-4x faster than OpenCV's INTER_AREA in its own benchmark.

| | |
|---|---|
| **Beats** | OpenCV cv2.resize with INTER_AREA (u8) |
| **Claimed result** | rebin_image u8 0.32 / 0.66 / 1.92 ms vs cv2.INTER_AREA 0.74 / 2.32 / 8.49 ms (480×640, 1024×1024, 2000×2000 to 112×112) |
| **Workload** | Downscale random 3-channel u8 images to 112×112 |
| **Metric** | ms per call (best of 9 × 50) |
| **Hardware** | AMD Ryzen 9 7945HX |
| **Last commit** | 2026-05-19 |
| **Platforms** | CPython wheels |
| **Install** | pip install rebinning |
| **Links** | [repository](https://github.com/domidre/rebinning) · [documentation](https://pypi.org/project/rebinning/) · [benchmark](https://github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d33ce8343/benchmarks/bench_image.py) |

## Verdict

benchmarks/bench_image.py downsamples random 3-channel u8 images to 112×112. Each call is timed best of 9 × 50 after 10 warm-up calls. rebin_image u8 takes 0.32, 0.66 and 1.92 ms against cv2.INTER_AREA's 0.74, 2.32 and 8.49 ms at 480×640, 1024×1024 and 2000×2000, about 2.3x to 4.4x (derived from page data). The Rust code uses no threads. The script never calls cv2.setNumThreads, so OpenCV runs with its default thread pool even though the README calls the times single-threaded; if anything that favours OpenCV. The README says the two libraries differ in boundary arithmetic (fixed-point in OpenCV), and the benchmark does not compare outputs. No OpenCV, NumPy or Python versions are given and no raw output is committed. The input is random noise, and the timings are minimums.

**Why tier C:** First-party; public script and stated CPU (Ryzen 9 7945HX), but no library versions or raw output.

## Use it when

- You need area-conserving downscaling or rebinning of transformed grids with the same result on every platform

## Skip it when

- You already depend on OpenCV and need upscaling or other interpolation modes

## How it is fast

Precomputes 1D area-overlap weight matrices per axis and applies them separably, instead of a general per-pixel resampling loop.

## What it costs

- Upscaling falls back to nearest-neighbour

## Problems with the evidence

- OpenCV threads not pinned
- Outputs not compared
- No library versions

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Single-threaded wall times for downscaling to 112×112, measured by `benchmarks/bench_image.py` (best of 9 × 50 timed calls after warm-up, AMD Ryzen 9 7945HX):
>
> — [github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d3…](https://github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d33ce8343/README.md)

> | 480×640      |          0.32 ms |           0.27 ms |             0.74 ms |
>
> — [github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d3…](https://github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d33ce8343/README.md)

> | 1024×1024    |          0.66 ms |           0.54 ms |             2.32 ms |
>
> — [github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d3…](https://github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d33ce8343/README.md)

> | 2000×2000    |          1.92 ms |           3.05 ms |             8.49 ms |
>
> — [github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d3…](https://github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d33ce8343/README.md)

> | Boundary handling              | partial overlap → fractional weight        | same, in fixed-point                          |
>
> — [github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d3…](https://github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d33ce8343/README.md)

> img, (OUT_W, OUT_H), interpolation=cv2.INTER_AREA
>
> — [github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d3…](https://github.com/domidre/rebinning/blob/9a288681c48e6b07900be9073ecabb5d33ce8343/benchmarks/bench_image.py)

</details>
