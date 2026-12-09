# EventCV (event-camera processing library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust core with Python bindings` · `Apache-2.0` · 🟢 active

> Rust-backed Python library for event cameras; builds frame representations 2.8-3.7x faster than Tonic or evlib and decodes files 1.1-3.2x faster than the best reader per format.

| | |
|---|---|
| **Beats** | Tonic 1.6.0 (Python, the common event-camera dataset and transform library), evlib 0.13.2, dv-processing 2.0.4 and expelliarmus 1.1.7, each on the formats and representations it supports |
| **Claimed result** | Representation building, ms (EventCV / Tonic / evlib): polarity frame 23.78 / 136.36 / 67.22 (2.8x), voxel grid 26.50 / 124.44 / 97.23 (3.7x), time surface 21.33 / 59.16 / 80.76 (2.8x); geometric mean 4.2x faster than Tonic and 3.4x faster than evlib. Single-threaded decode, Mev/s: EVT3 53.8 vs expelliarmus 33.5 (1.6x), AEDAT 4.0 85.4 vs dv-processing 77.0 (1.1x), HDF5 16.3 vs evlib 5.1 (3.2x) |
| **Workload** | Build polarity-frame, voxel-grid and time-surface representations from a 1.22M-event slice of a 1280x720 EVT3 recording, and decode EVT3 (116.3 M events), AEDAT 4.0 and HDF5 (183.9 M events) files single-threaded, from Python. |
| **Metric** | time |
| **Hardware** | NVIDIA Jetson Orin AGX (CPU timings) |
| **OS** | Linux (Jetson) |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Linux (x86-64 and Jetson/ARM64), macOS, Windows via PyPI wheels |
| **Install** | pip install eventcv |
| **Links** | [repository](https://github.com/eventlab-team/eventcv) · [documentation](https://docs.rs/eventcv-core) · [benchmark](https://arxiv.org/html/2609.21330v1) |

## Verdict

On a Jetson Orin AGX, building frame representations from a 1.22M-event slice is 2.8-3.7x faster than the next-fastest library: 4.2x Tonic and 3.4x evlib (another Rust-backed library) in geometric mean. Single-threaded decoding beats the best reader per format by 1.1x (AEDAT 4.0, vs iniVation's C++ dv-processing), 1.6x (EVT3, vs expelliarmus) and 3.2x (HDF5, vs evlib). The margin over the vendor C++ decoder is small; the large gains are over Python and over evlib.

**Why tier C:** First-party; the platform, baseline versions and timing protocol (median of nine runs after two warm-ups, file in page cache) are stated and the code is public, but there is no published benchmark harness or Rust toolchain detail.

## Use it when

- You convert event streams into frames, voxel grids or time surfaces for learning or robotics pipelines
- You read several event-camera container formats from one Python API

## Skip it when

- You only decode AEDAT 4.0 and already use dv-processing: the gain is 1.1x
- You need GPU-side event processing: EventCV's GPU path only hands tensors to PyTorch or ONNX Runtime

## How it is fast

Events are decoded into columnar arrays through one lazy reader in Rust, and representations are accumulated in native loops rather than NumPy/Python passes; AEDAT 4.0 decoding can additionally fan out across cores (631.6 Mev/s on twelve cores).

## What it costs

- Feature-learning and motion-estimation modules are re-implementations not validated against their references

## Problems with the evidence

- First-party benchmark on an embedded ARM platform
- Each baseline is only compared on the operations it implements
- evlib is itself Rust-backed, so the margin over it is about implementation, not language

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Over the representations more than one library provides, EventCV is 3.4 × \times faster than evlib in geometric mean and 4.2 × \times faster than Tonic, with per-representation speed-ups against the next-fastest library ranging from 2.8 × \times to 3.7 × \times .
>
> — [arxiv.org/html/2609.21330v1](https://arxiv.org/html/2609.21330v1)

> representation eventcv tonic [ 17 ] evlib [ 12 ] speed-up polarity frame (2 ch.) 23.78 136.36 67.22 2.8 × \times voxel grid (5 bins) 26.50 124.44 97.23 3.7 × \times time surface 21.33 59.16 80.76 2.8 × \times
>
> — [arxiv.org/html/2609.21330v1](https://arxiv.org/html/2609.21330v1)

> library evt3 raw aedat 4.0 hdf5 116.3 mev 10.0 mev 183.9 mev eventcv 53.8 (1.6 × \times ) 85.4 (1.1 × \times ) 16.3 (3.2 × \times ) expelliarmus [ 14 ] 33.5 - - dv-processing [ 8 ] - 77.0 - evlib [ 12 ] 5.4 - 5.1
>
> — [arxiv.org/html/2609.21330v1](https://arxiv.org/html/2609.21330v1)

> All measurements were run on a Jetson Orin AGX, an embedded platform representative of robotics deployments.
>
> — [arxiv.org/html/2609.21330v1](https://arxiv.org/html/2609.21330v1)

> Times are the median of nine runs after two warm-ups, with the file in the page cache. Baselines are Tonic 1.6.0 [ 17 ] , event_utils [ 13 ] , dv-processing 2.0.4 [ 8 ] , evlib 0.13.2 [ 12 ] , and expelliarmus 1.1.7 [ 14 ]
>
> — [arxiv.org/html/2609.21330v1](https://arxiv.org/html/2609.21330v1)

> EventCV has the capacity to scale across cores for AEDAT 4.0 decoding, reaching 631.6 Mev/s processing on twelve cores. evlib [ 12 ] , whose core is also Rust, decodes EVT3 an order of magnitude slower
>
> — [arxiv.org/html/2609.21330v1](https://arxiv.org/html/2609.21330v1)

</details>
