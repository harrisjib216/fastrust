# RapidTag (Rust ArUco / AprilTag marker detector for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (PyO3, rayon)` · `Apache-2.0` · 🟢 active

> An OpenCV-free Rust ArUco/AprilTag detector with pixel-identical corners; about 1.6x faster than OpenCV per frame, with the larger batch figure coming from multi-core vs one-at-a-time.

| | |
|---|---|
| **Beats** | OpenCV cv2.aruco.ArucoDetector.detectMarkers (opencv-contrib-python) |
| **Claimed result** | Single camera 1.57× faster than OpenCV; multi-camera / offline batch up to ~3.4× (all cores vs OpenCV one frame at a time) |
| **Workload** | AprilTag 36h11 detection on 1280×800 monochrome frames from a dual OV9281 camera rig |
| **Metric** | mean per-frame latency (single frame) and frames per second (batch) |
| **Last commit** | 2026-10-27 |
| **Platforms** | Wheels for Linux (x86_64, aarch64), macOS and Windows |
| **Install** | pip install rapidtag |
| **Links** | [repository](https://github.com/sujithchristopher/rapidtag) · [documentation](https://pypi.org/project/rapidtag/) · [benchmark](https://github.com/sujithchristopher/rapidtag/blob/1a03f9354bf564ae1d862c5c5381c35ccb75bbe6/README.md#performance) |

## Verdict

The README gives only ratios: 1.57x for single-camera detection and up to ~3.4x for multi-camera / offline batches. There are no absolute times, CPU, or OpenCV version, and the frames that tests/bench.py reads (data/dual_cam_single_aprl_50mm_t0) are not committed. The 1.57x single-frame figure is a like-for-like detect call. The ~3.4x figure is not: the script times RapidTag's detect_markers_batch over all frames on all cores and compares it with OpenCV detecting the same frames one at a time in a Python loop. OpenCV gets no thread pool, even though cv2 releases the GIL. Corner parity with OpenCV (0.0000 px) is checked by the same script.

**Why tier D:** First-party ratios only; the harness is committed but the input data, hardware and versions are not given.

## Use it when

- You want ArUco/AprilTag detection without an OpenCV dependency, e.g. on ARM SBCs
- You need OpenCV-identical corners for pose estimation

## Skip it when

- You already parallelize OpenCV detection across frames: the batch gain was not measured against that

## How it is fast

A leaner reimplementation of OpenCV's ArUco pipeline in Rust; batches spread frames across a rayon pool pinned to the big cores on big.LITTLE CPUs.

## What it costs

- Implements a subset of OpenCV's dictionaries and refinement modes

## Problems with the evidence

- Ratios only; no hardware, absolute times or OpenCV version
- Batch figure compares all cores against sequential OpenCV calls
- Benchmark data not committed

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | Realtime, single camera | **1.57× faster** | | Multi-camera / offline batch (all cores) | **up to ~3.4× faster** |
>
> — [github.com/sujithchristopher/rapidtag/blob/1a03f9354bf564ae1d862c5c…](https://github.com/sujithchristopher/rapidtag/blob/1a03f9354bf564ae1d862c5c5381c35ccb75bbe6/README.md)

> Measured on real dual-camera data (1280×800 monochrome, AprilTag 36h11):
>
> — [github.com/sujithchristopher/rapidtag/blob/1a03f9354bf564ae1d862c5c…](https://github.com/sujithchristopher/rapidtag/blob/1a03f9354bf564ae1d862c5c5381c35ccb75bbe6/README.md)

>     rapidtag.detect_markers_batch(allf, DICT)     bt = time.perf_counter() - t     print(f"rapidtag offline batch:   {len(allf)/bt:6.1f} FPS   ({len(allf)} frames, all cores)")
>
> — [github.com/sujithchristopher/rapidtag/blob/1a03f9354bf564ae1d862c5c…](https://github.com/sujithchristopher/rapidtag/blob/1a03f9354bf564ae1d862c5c5381c35ccb75bbe6/tests/bench.py)

>     o = lat_ms(lambda im: cvd.detectMarkers(im), c0)
>
> — [github.com/sujithchristopher/rapidtag/blob/1a03f9354bf564ae1d862c5c…](https://github.com/sujithchristopher/rapidtag/blob/1a03f9354bf564ae1d862c5c5381c35ccb75bbe6/tests/bench.py)

> DATA = "data/dual_cam_single_aprl_50mm_t0"
>
> — [github.com/sujithchristopher/rapidtag/blob/1a03f9354bf564ae1d862c5c…](https://github.com/sujithchristopher/rapidtag/blob/1a03f9354bf564ae1d862c5c5381c35ccb75bbe6/tests/bench.py)

</details>
