# norfair-rs (Rust port of the norfair object tracker, with Python bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3 bindings optional)` · `BSD-3-Clause` · 🟢 active

> A Rust port of the norfair multi-object tracker whose Python binding tracks detections 20-100x faster than norfair with the same API.

| | |
|---|---|
| **Beats** | norfair 2.3.0 (Tryolabs), the pure-Python multi-object tracker |
| **Claimed result** | Frames per second, norfair vs norfair-rs Python binding vs native Rust: small (100 frames, 446 detections) 4,700 vs 107,000 vs 296,000; medium (500 frames) 540 vs 27,000 vs 89,000; large (1,000 frames) 101 vs 11,000 vs 41,000; stress (179,789 detections) norfair not run, 5,200 vs 18,500. README summary: binding 20-50x, native 60-180x. Large scenario through the binding about 109x (derived from page data) |
| **Workload** | Tracking pre-generated detection streams with IoU distance and the optimized Kalman filter, four scenario sizes; tracker only, no detector |
| **Metric** | frames per second |
| **Hardware** | Apple M3 Pro |
| **OS** | macOS |
| **Toolchain** | Release builds (LTO in Cargo.toml) via maturin develop --release and cargo run --release; norfair 2.3.0 |
| **Last commit** | 2026-09-27 |
| **Platforms** | Rust crate; CPython 3.12+ wheels |
| **Install** | pip install norfair-rs (or cargo add norfair-rs) |
| **Links** | [repository](https://github.com/nmichlo/norfair-rs) · [documentation](https://pypi.org/project/norfair-rs/) · [benchmark](https://github.com/nmichlo/norfair-rs/blob/8be398ccc1b7e6ff41403c673c8b9d52277ef25d/README.md) |

## Verdict

On generated detection streams the Python binding processes 107,000 vs 4,700 frames per second (about 23x) on the small scenario and 11,000 vs 101 (about 109x) on the large one, and the native Rust API is faster again; the scripts for all four implementations are in the repository.

**Why tier A:** First-party, but the benchmark scripts and data generator for norfair, norfair-go, the Python binding and native Rust are committed, the CPU (Apple M3 Pro) is stated and norfair is pinned to 2.3.0 in pyproject.toml.

## Use it when

- Multi-object tracking on many streams or high detection counts, where norfair itself shows up in profiles
- Offline processing of detection logs

## Skip it when

- A single real-time video stream where the detector, not the tracker, sets the frame rate
- You rely on norfair features the port does not cover

## How it is fast

Kalman prediction and update, distance matrices and track matching run in Rust over contiguous arrays instead of per-object Python and NumPy calls, so the per-frame interpreter overhead that dominates norfair disappears.

## What it costs

- A compiled wheel requiring Python 3.12+
- Custom Python distance functions call back into Python and lose much of the gain

## Problems with the evidence

- The tracker is measured alone on synthetic detections; in a video pipeline the object detector usually dominates
- The README summary (20-50x for the binding) understates its own large-scenario row

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> Cross-language performance comparison (IoU distance, OptimizedKalmanFilter):  | Scenario | Frames | Detections | norfair | norfair-go | norfair-rs (python) | norfair-rs (rust) | |----------|--------|------------|---------|------------|---------------------|-------------------| | Small | 100 | 446 | 4,700 fps | 243,000 fps | 107,000 fps | **296,000 fps** | | Medium | 500 | 9,015 | 540 fps | 31,000 …
>
> — [github.com/nmichlo/norfair-rs/blob/8be398ccc1b7e6ff41403c673c8b9d52…](https://github.com/nmichlo/norfair-rs/blob/8be398ccc1b7e6ff41403c673c8b9d52277ef25d/README.md)

> **Speedup norfair-rs (rust) vs norfair:** 60-180x depending on scenario complexity **Speedup norfair-rs (python) vs norfair:** 20-50x (drop-in replacement)  Benchmarks run on Apple M3 Pro. See `examples/benchmark/` for reproduction scripts.
>
> — [github.com/nmichlo/norfair-rs/blob/8be398ccc1b7e6ff41403c673c8b9d52…](https://github.com/nmichlo/norfair-rs/blob/8be398ccc1b7e6ff41403c673c8b9d52277ef25d/README.md)

>     "norfair==2.3.0",
>
> — [github.com/nmichlo/norfair-rs/blob/8be398ccc1b7e6ff41403c673c8b9d52…](https://github.com/nmichlo/norfair-rs/blob/8be398ccc1b7e6ff41403c673c8b9d52277ef25d/pyproject.toml)

</details>
