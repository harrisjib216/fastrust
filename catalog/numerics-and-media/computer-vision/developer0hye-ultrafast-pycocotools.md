# ultrafast-pycocotools (bit-exact Rust replacement for pycocotools' COCO evaluation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Computer vision and OCR](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3, Rayon)` · `BSD-2-Clause` · 🟢 active

> A drop-in COCO/COCOeval replacement whose Rust core reproduces pycocotools' metric arrays bit for bit, 25-91x faster on COCO val2017 with far less memory.

| | |
|---|---|
| **Beats** | pycocotools 2.0.11 (COCOeval, Python with C mask routines) |
| **Claimed result** | COCO val2017 bbox: 46.54 s vs 0.51 s; segm 50.88 s vs 1.66 s; keypoints 10.05 s vs 0.41 s (pycocotools 2.0.11 vs ultrafast 0.1.12, 2-thread pool); peak RSS 1,926 MB vs 262 MB on bbox. README summary: 25–91× lower wall-clock time than pycocotools; faster-coco-eval 7.40 s and hotcoco 1.0.1 2.26 s on bbox |
| **Workload** | Full COCO-style AP/AR evaluation on COCO val2017 (5,000 images) with cached YOLO26n, YOLO26n-seg and YOLO26n-pose detections: JSON parsing, ground-truth indexing, matching, accumulation and summarization, inference excluded |
| **Metric** | median wall-clock time of 6 fresh-process runs; peak RSS |
| **Hardware** | Intel Core i5-10400 (6 cores / 12 threads) |
| **OS** | Linux x86_64, glibc 2.39 |
| **Toolchain** | CPython 3.12.4, NumPy 2.4.4; RAYON_NUM_THREADS=2 |
| **Measured** | 2026-09-30 |
| **Last commit** | 2026-12-03 |
| **Platforms** | CPython 3.8-3.15 wheels for Linux, macOS and Windows |
| **Install** | pip install ultrafast-pycocotools |
| **Links** | [repository](https://github.com/developer0hye/ultrafast-pycocotools) · [documentation](https://pypi.org/project/ultrafast-pycocotools/) · [benchmark](https://github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/docs/benchmarks/i5-10400-v0112.md) |

## Verdict

On all 5,000 COCO val2017 images with about 733,000 cached detections, bbox evaluation takes 0.51 s against 46.54 s for pycocotools (91x) and segm 1.66 s against 50.88 s, with bit-identical precision, recall and scores arrays and 59-86% lower peak memory. The comparison gives the Rust core two threads against single-threaded pycocotools, and the hotcoco comparison uses hotcoco 1.0.1; hotcoco's own later benchmark (1.5 development) reports the opposite ordering.

**Why tier A:** First-party but fully specified: CPU, OS, CPython and NumPy versions, thread settings, median of 6 fresh processes, the date, and the exact reproduction commands and raw data are committed.

## Use it when

- Evaluating detection, segmentation or keypoint models on COCO-format data repeatedly, for example every epoch
- You need results identical to pycocotools, not merely close

## Skip it when

- You need evaluators beyond COCO and LVIS (panoptic, tracking, Open Images), which hotcoco covers

## How it is fast

Ground-truth indexing, IoU/OKS matching and precision-recall accumulation run in a multithreaded Rust core over columnar arrays parsed straight from the detection JSON, instead of pycocotools' per-image Python loops and dicts of annotation objects.

## What it costs

- Alpha-status package

## Problems with the evidence

- Uses a 2-thread pool against single-threaded pycocotools
- hotcoco's benchmark of 2026-11-18 (Apple M1, hotcoco 1.5 development vs ultrafast 0.1.14) has hotcoco ahead; the two projects' numbers come from different versions and machines
- Measured with 0.1.12; later releases report further speedups in separate runs

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> **Fast.** On COCO val2017, **25–91× lower wall-clock time than pycocotools**,   10–15× lower than faster-coco-eval and 2.5–4.4× lower than hotcoco.
>
> — [github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aed…](https://github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/README.md)

> | bbox | 46.54 s · 1,926 MB | 7.40 s · 1,781 MB | 2.26 s · 2,308 MB | **0.51 s · 262 MB** | | segm | 50.88 s · 2,192 MB | 16.39 s · 2,630 MB | 5.43 s · 3,404 MB | **1.66 s · 556 MB** | | keypoints | 10.05 s · 604 MB | 4.66 s · 603 MB | 1.01 s · 643 MB | **0.41 s · 249 MB** |
>
> — [github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aed…](https://github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/README.md)

> | Task | pycocotools 2.0.11 | faster-coco-eval 1.8.0 | hotcoco 1.0.1 | **ultrafast 0.1.12** |
>
> — [github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aed…](https://github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/README.md)

> Wall-clock time · peak RSS; median of 6 runs, each in a fresh process, on an Intel Core i5-10400 with a 2-thread pool (pycocotools is single-threaded), measured 2026-09-30.
>
> — [github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aed…](https://github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/README.md)

> **59–86% lower peak RSS** than pycocotools
>
> — [github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aed…](https://github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/README.md)

> | Python | CPython 3.12.4, NumPy 2.4.4 |
>
> — [github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aed…](https://github.com/developer0hye/ultrafast-pycocotools/blob/e8b31e7f02a7aedccdb6f0911160e1c3f6c1c8d8/docs/benchmarks/i5-10400-v0112.md)

</details>
