# serde-numpy (JSON/MessagePack and PNG/JPEG straight into NumPy arrays)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3, serde_json, rmp-serde, zune-png, zune-jpeg)` · `MIT` · 🔴 abandoned

> PyO3 extension that parses JSON/MessagePack into typed NumPy arrays and decodes PNG/JPEG straight into arrays, charted 1.5-6x faster than orjson + np.array and 2.6x faster than Pillow.

| | |
|---|---|
| **Beats** | orjson.loads + np.array for JSON; Pillow Image.open + np.array (or torchvision's PNG decoder) for images |
| **Claimed result** | JSON 'Speed ups are 1.5x - 8x times faster' than orjson + numpy (charts only); PNG data loading 760.66 it/s vs 294.49 it/s for Pillow + np.asarray (about 2.6x, derived from page data) and 467.31 it/s for torchvision ('nearly twice the speed') |
| **Workload** | Deserializing 2-D numeric arrays and row-wise records from JSON into typed NumPy arrays; decoding square PNG/JPEG images and loading an ImageFolder through a PyTorch DataLoader (batch 128, 4 workers) |
| **Metric** | speedup ratio (charts); iterations per second (DataLoader example) |
| **Hardware** | AMD Ryzen 9 3950X |
| **OS** | Linux |
| **Toolchain** | Python 3.8.12, numpy 1.23.2, orjson 3.6.4 |
| **Measured** | 2022 |
| **Last commit** | 2023-06-15 |
| **Platforms** | Linux, Python 3.7+ |
| **Install** | pip install serde-numpy |
| **Links** | [repository](https://github.com/wnorcbrown/serde-numpy) · [benchmark](https://github.com/wnorcbrown/serde-numpy/blob/5dd49963b32beeeaa2520e1960380745f5586b3b/README.md) |

## Verdict

The PNG loader example is text output: 760.66 it/s vs 294.49 it/s for Pillow plus NumPy (2.6x, derived) and 467.31 it/s for torchvision. The JSON claim of '1.5x - 8x' rests on charts, which show about 0.9-1.1x for single-row arrays and topping out near 6.5x, not 8x, for very long ones. The numbers are from 2022 (Python 3.8, numpy 1.23, orjson 3.6), wheels are Linux-only, and the project has had no commits since June 2023.

**Why tier D:** First-party; CPU and library versions are stated and the profiling scripts are in the repository, but the JSON and per-format image results exist only as chart images and no rustc version is given.

## Use it when

- Large JSON or MessagePack payloads whose arrays you immediately convert to NumPy
- Image-loading bottlenecks in training data pipelines on Linux

## Skip it when

- Small payloads or single-row arrays, where the charts show no gain
- Non-Linux platforms, or anything needing a maintained dependency

## How it is fast

Deserializes with serde straight into preallocated NumPy buffers of the requested dtype, skipping the intermediate Python lists that orjson.loads + np.array builds; images are decoded by zune-png/zune-jpeg into the output array with no intermediate PIL Image.

## What it costs

- You must declare the structure and dtypes of the fields you want up front
- Only a subset of JSON shapes and NumPy dtypes is supported

## Problems with the evidence

- JSON and per-format image results are chart images only; the '8x' upper bound is not visible in the published charts
- Measured against orjson 3.6 and numpy 1.23 in 2022
- Unmaintained since June 2023, pinned to PyO3 0.17

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Speed ups are 1.5x - 8x times faster, depending on array sizes (and CPU), when compared to orjson + numpy.
>
> — [github.com/wnorcbrown/serde-numpy/blob/5dd49963b32beeeaa2520e196038…](https://github.com/wnorcbrown/serde-numpy/blob/5dd49963b32beeeaa2520e1960380745f5586b3b/README.md)

> serde_numpy.read_png: 100%|████████████████████████████████| 3906/3906 [00:05<00:00, 760.66it/s] torch_read_png: 100%|██████████████████████████████████████| 3906/3906 [00:08<00:00, 467.31it/s] torchvision.io.read_image: 100%|███████████████████████████| 3906/3906 [00:08<00:00, 463.77it/s] pillow_plus_npasarray: 100%|███████████████████████████████| 3906/3906 [00:13<00:00, 294.49it/s]
>
> — [github.com/wnorcbrown/serde-numpy/blob/5dd49963b32beeeaa2520e196038…](https://github.com/wnorcbrown/serde-numpy/blob/5dd49963b32beeeaa2520e1960380745f5586b3b/README.md)

> # serde_numpy is nearly twice the speed
>
> — [github.com/wnorcbrown/serde-numpy/blob/5dd49963b32beeeaa2520e196038…](https://github.com/wnorcbrown/serde-numpy/blob/5dd49963b32beeeaa2520e1960380745f5586b3b/README.md)

> All benchmarks were performed on an AMD Ryzen 9 3950X (Python 3.8.12, numpy 1.23.2, orjson 3.6.4).
>
> — [github.com/wnorcbrown/serde-numpy/blob/5dd49963b32beeeaa2520e196038…](https://github.com/wnorcbrown/serde-numpy/blob/5dd49963b32beeeaa2520e1960380745f5586b3b/README.md)

> Currently only available for linux, python >= 3.7
>
> — [github.com/wnorcbrown/serde-numpy/blob/5dd49963b32beeeaa2520e196038…](https://github.com/wnorcbrown/serde-numpy/blob/5dd49963b32beeeaa2520e1960380745f5586b3b/README.md)

</details>
