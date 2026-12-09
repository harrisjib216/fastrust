# digitopo (Rust digital-topology library for Python: simple points, skeletons, topological watershed)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3, rayon)` · `CECILL-2.1` · 🟢 active

> A Rust port of the Pink digital-topology library with identical results; point classification is about 25x faster single-threaded and up to 156x on 11 cores.

| | |
|---|---|
| **Beats** | pink26 0.1.1, the same author's C11 + Python rewrite of the Pink library (single-threaded) |
| **Claimed result** | 11 threads vs pink26: simple_points 3D 128^3 1.09 s vs 0.007 s (156x), point_types 73x, curvilinear_skeleton 6.5x, homotopic_thinning 7.8x, ultimate_skeleton 2D 1.1x; 1 thread: simple_points 0.044 s, 2D parallel_skeleton 2.44 s vs 1.88 s (slower) |
| **Workload** | Digital-topology operators on 2D 1024 x 1024 and 3D 64^3 / 128^3 binary and grey-level images, connectivity 8 (2D) and 26 (3D) |
| **Metric** | best of 5 runs (3 for grey-level operators), seconds |
| **Hardware** | Apple M3 Pro laptop, 11 cores |
| **OS** | macOS |
| **Toolchain** | digitopo 0.1.0, pink26 0.1.1 |
| **Last commit** | 2026-12-03 |
| **Platforms** | CPython 3.11+ |
| **Install** | pip install digitopo |
| **Links** | [repository](https://github.com/alainlebret/digitopo) · [documentation](https://pypi.org/project/digitopo/) · [benchmark](https://github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae24e1d971d8e/README.md) |

## Verdict

The README separates the gain from algorithms from the gain from cores. pink26 runs on one core, and the table gives digitopo both on 1 thread and on 11 (default), with results identical point by point. Headline gains such as 156x (simple_points 3D 128^3) use 11 threads; on 1 thread that row is 1.09 s vs 0.044 s, about 25x (derived from page data), from Bertrand's topological numbers with early exits. Sequential skeletons gain 1.1x-6.5x, and on 1 thread the 2D parallel_skeleton is slower than pink26 (2.44 s vs 1.88 s). The README says the gains 'come from the algorithms and from the cores, not from Rust itself'. The baseline is by the same author.

**Why tier C:** First-party. The script is committed, the hardware (Apple M3 Pro, 11 cores) and package versions are stated, and best-of-N timing is used, but the Rust and Python versions are not given.

## Use it when

- You compute simple points, topological skeletons or topological watersheds on 2D/3D images from Python
- You want pink26/Pink results with multi-core speed

## Skip it when

- Your work is mostly sequential skeletons in 2D, where the gain is 1.1x-2.2x

## How it is fast

Topological numbers with early exits in place of the cube test, and rayon across pixels for the point-by-point functions; sequential skeletons keep Pink's visiting order.

## What it costs

- CeCILL-2.1 license

## Problems with the evidence

- Headline gains use 11 threads against single-core pink26
- Baseline is the same author's package
- 2D parallel_skeleton is slower than pink26 on one thread

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | 3D 128^3 | `simple_points` | 1.09 s | 0.044 s | 0.007 s | 156x | | 3D 128^3 | `point_types` | 1.10 s | 0.12 s | 0.015 s | 73x | | 2D 1024 x 1024 | `ultimate_skeleton` | 0.18 s | 0.18 s | 0.17 s | 1.1x |
>
> — [github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae2…](https://github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae24e1d971d8e/README.md)

> | 3D 128^3 | `curvilinear_skeleton` | 12.3 s | 2.04 s | 1.89 s | 6.5x | | 2D 1024 x 1024 | `parallel_skeleton` (ultimate, symmetric) | 1.88 s | 2.44 s | 0.38 s | 5.0x |
>
> — [github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae2…](https://github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae24e1d971d8e/README.md)

> | 3D 64^3 | `homotopic_thinning` | 16.2 s | 2.09 s | 2.09 s | 7.8x |
>
> — [github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae2…](https://github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae24e1d971d8e/README.md)

> Measured with `benches/compare_pink26.py` on a laptop with 11 cores (Apple M3 Pro), digitopo 0.1.0 against pink26 0.1.1: best of 5 runs (3 for the grey-level operators), connectivity 8 in 2D and 26 in 3D.
>
> — [github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae2…](https://github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae24e1d971d8e/README.md)

> pink26 runs on one core: the *1 thread* column (`RAYON_NUM_THREADS=1`) separates what comes from the algorithms from what comes from the cores.
>
> — [github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae2…](https://github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae24e1d971d8e/README.md)

> The gains come from the algorithms and from the cores, not from Rust itself: compare the *1 thread* column with pink26.
>
> — [github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae2…](https://github.com/alainlebret/digitopo/blob/b10c072d849ecbedd6c53f94349ae24e1d971d8e/README.md)

> Digital topology for teaching: a C11 + Python rewrite of Pink
>
> — [github.com/alainlebret/pink26/blob/3060405f2388c747908d6e115d9588de…](https://github.com/alainlebret/pink26/blob/3060405f2388c747908d6e115d9588def18961e5/README.md)

</details>
