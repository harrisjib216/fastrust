# hotcoco (Rust drop-in replacement for pycocotools, with LVIS, panoptic and tracking metrics)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A Rust COCO evaluator with pycocotools' API and bit-identical metric arrays, 58-133x faster than pycocotools on COCO val2017, plus LVIS, Open Images, panoptic, semantic and tracking metrics.

| | |
|---|---|
| **Beats** | pycocotools 2.0.11 |
| **Claimed result** | COCO val2017, 1x detections: bbox 4.85s vs 0.04s (133.5×), segm 5.68s vs 0.05s (113.7×), keypoints 2.28s vs 0.04s (57.7×); peak memory bbox 741 vs 124 MB. 10x detections: bbox 21.34s vs 0.11s (194.3×), keypoints 9.20s vs 0.24s (38.8×) |
| **Workload** | COCO-style evaluation of bbox, segm and keypoints on COCO val2017 (5,000 images) with 36,781 synthetic detections and a 10x scaled set (~368,000), each in a fresh process, every threaded library given all 8 cores |
| **Metric** | median wall-clock time of 3 fresh-process runs; peak RSS |
| **Hardware** | Apple M1 MacBook Air (4 performance + 4 efficiency cores, 8 GB RAM) |
| **OS** | macOS |
| **Toolchain** | pycocotools 2.0.11, faster-coco-eval 1.8.0, ultrafast-pycocotools 0.1.14, vernier 0.6.0, hotcoco main (1.5 development); release profile lto = "fat", codegen-units = 1 |
| **Measured** | 2026-11-18 |
| **Last commit** | 2026-12-06 |
| **Platforms** | CPython 3.10+ wheels; also a Rust crate and a coco-eval CLI |
| **Install** | pip install hotcoco |
| **Links** | [repository](https://github.com/derekallman/hotcoco) · [documentation](https://derekallman.github.io/hotcoco/) · [benchmark](https://github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043aeca50dd7ba/docs/benchmarks.md#speed-benchmarks) |

## Verdict

On COCO val2017 with 36,781 synthetic detections, bbox evaluation takes 0.04 s against 4.85 s for pycocotools (133.5x), segm 113.7x and keypoints 57.7x, at about a sixth of the memory; at 10x the detections the lead is 38.8-194.3x. The 'up to 133×' headline matches the table. The same page has ultrafast-pycocotools 0.1.14 close behind, while ultrafast's own benchmark against hotcoco 1.0.1 put ultrafast ahead, so the ordering between the Rust engines depends on version and machine.

**Why tier B:** Beyond the fully specified first-party run (machine, dataset, library versions, run counts, date and a committed script), the author of a competing evaluator measured hotcoco 1.0.1 against pycocotools 2.0.11 on the same COCO val2017 task with a public driver and stated machine and Python version, finding a 9-21x lead with two threads and real detections.

## Use it when

- Repeated COCO evaluation during training or sweeps
- You also need LVIS, Open Images, panoptic, semantic segmentation or MOT tracking metrics from one library

## Skip it when

- A one-off evaluation where pycocotools' few seconds do not matter

## How it is fast

Matching, IoU and accumulation run in compiled Rust across all cores, reading a compact row of the numbers the matcher needs per detection and sharing datasets rather than copying them, instead of pycocotools' Python loops over per-image dicts.

## What it costs

- A larger dependency than a pure metric library: it bundles dataset tools, plotting and a dataset browser

## Problems with the evidence

- Uses all 8 cores against single-threaded pycocotools
- Synthetic detections; ultrafast-pycocotools' benchmark with real YOLO26 detections on an i5-10400 had ultrafast 0.1.12 ahead of hotcoco 1.0.1
- No Python version stated; absolute times on the M1 drift between captures, per the page
- An independent run by the author of the competing ultrafast-pycocotools (2026-09-30, Intel Core i5-10400, CPython 3.12.4, 2-thread pool, medians of 6 fresh processes, real YOLO26n predictions on all 5,000 val2017 images with about 733,000 boxes) timed hotcoco 1.0.1 at 2.258 s against 46.540 s for pycocotools 2.0.11 on bbox, 5.430 vs 50.879 s on segm and 1.005 vs 10.054 s on keypoints, so about 20.6x, 9.4x and 10.0x (derived from page data): a large lead, but well below the 58-133x of hotcoco's own 8-core run, and hotcoco's peak memory was higher than pycocotools' on all three tasks.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-10</summary>

> **A drop-in replacement for [pycocotools](https://github.com/ppwwyyxx/cocoapi), written in Rust.** Same numbers, bit for bit. Up to 133× faster.
>
> — [github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043ae…](https://github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043aeca50dd7ba/README.md)

> **Hardware:** Apple M1 MacBook Air — 8 cores (4 performance + 4 efficiency), 8 GB RAM **Dataset:** COCO val2017 — 5,000 images **Detections:** 36,781 synthetic
>
> — [github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043ae…](https://github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043aeca50dd7ba/docs/benchmarks.md)

> per-cell median of 3 runs, each in a fresh process, at both 1× and 10×, captured back to back in one session (2026-11-18).
>
> — [github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043ae…](https://github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043aeca50dd7ba/docs/benchmarks.md)

> | bbox      | 4.85s | 0.88s (5.5×) | 0.06s (75.0×) | 0.07s (71.3×) | **0.04s (133.5×)** | | segm      | 5.68s | 2.50s (2.3×) | 0.09s (61.7×) | 0.13s (44.7×) | **0.05s (113.7×)** | | keypoints | 2.28s | 0.92s (2.5×) | 0.07s (34.2×) | 0.06s (35.8×) | **0.04s (57.7×)** |
>
> — [github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043ae…](https://github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043aeca50dd7ba/docs/benchmarks.md)

> | bbox      | 741 | 634 | 100 | 142 | 124 |
>
> — [github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043ae…](https://github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043aeca50dd7ba/docs/benchmarks.md)

> | bbox      | 21.34s | 3.18s (6.7×) | 0.13s (164.0×) | 0.14s (154.8×) | **0.11s (194.3×)** |
>
> — [github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043ae…](https://github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043aeca50dd7ba/docs/benchmarks.md)

> | keypoints | 9.20s | 5.90s (1.6×) | 0.31s (30.0×) | 0.31s (30.1×) | **0.24s (38.8×)** |
>
> — [github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043ae…](https://github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043aeca50dd7ba/docs/benchmarks.md)

> Scaling detections by 10x (~368,000) to test behavior under higher load
>
> — [github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043ae…](https://github.com/derekallman/hotcoco/blob/9a230266a715aa3e7f426c2d08043aeca50dd7ba/docs/benchmarks.md)

> Medians of 6 timed fresh processes per backend and task, at pool size 2, with prediction files passed to `loadRes`.
>
> — [raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31…](https://raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/docs/benchmarks/i5-10400-v0112.md)

> | bbox | pycocotools 2.0.11 | 46.540 | 46.535 | 1,925.9 |
>
> — [raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31…](https://raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/docs/benchmarks/i5-10400-v0112.md)

> | bbox | hotcoco 1.0.1 | 2.258 | 2.940 | 2,307.6 |
>
> — [raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31…](https://raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/docs/benchmarks/i5-10400-v0112.md)

> | segm | pycocotools 2.0.11 | 50.879 | 50.868 | 2,191.7 |
>
> — [raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31…](https://raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/docs/benchmarks/i5-10400-v0112.md)

> | segm | hotcoco 1.0.1 | 5.430 | 8.120 | 3,404.1 |
>
> — [raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31…](https://raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/docs/benchmarks/i5-10400-v0112.md)

> | keypoints | pycocotools 2.0.11 | 10.054 | 10.053 | 603.8 |
>
> — [raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31…](https://raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/docs/benchmarks/i5-10400-v0112.md)

> | keypoints | hotcoco 1.0.1 | 1.005 | 1.117 | 643.2 |
>
> — [raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31…](https://raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/docs/benchmarks/i5-10400-v0112.md)

> 733,070 bbox, 724,953 segmentation and 134,663 pose detections.
>
> — [raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31…](https://raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/docs/benchmarks/i5-10400-v0112.md)

> | Python | CPython 3.12.4, NumPy 2.4.4 |
>
> — [raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31…](https://raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/docs/benchmarks/i5-10400-v0112.md)

> Wall-clock time · peak RSS; median of 6 runs, each in a fresh process, on an Intel Core i5-10400 with a 2-thread pool (pycocotools is single-threaded), measured 2026-09-30.
>
> — [raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31…](https://raw.githubusercontent.com/developer0hye/ultrafast-pycocotools/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/README.md)

</details>
