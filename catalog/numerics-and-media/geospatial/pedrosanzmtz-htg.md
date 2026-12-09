# htg (Rust SRTM elevation library and service with Python bindings, PyPI: srtm-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Geospatial formats and algorithms](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3), plus an HTTP service and CLI` · `MIT` · 🟢 active

> A Rust SRTM elevation reader with Python bindings; 3.5x faster than pure-Python srtm.py on repeated warm lookups, with the 241,000x figure coming from srtm4's subprocess-per-query design.

| | |
|---|---|
| **Beats** | srtm.py (pure Python) and srtm4 (Python + C++ subprocess) |
| **Claimed result** | Warm single-point query: 0.41 μs vs srtm.py 1.43 μs (3.5x); vs srtm4 99,630 μs (241,017x, one subprocess per query) |
| **Workload** | 1,000 elevation queries at one location from local .hgt files, from Python |
| **Metric** | mean time per query after one warm-up query |
| **Hardware** | Apple Silicon Mac (model not stated) |
| **OS** | macOS |
| **Toolchain** | Python 3.12.12 |
| **Measured** | 2025-12-23 |
| **Last commit** | 2026-12-04 |
| **Platforms** | CPython 3.12+ wheels |
| **Install** | pip install srtm-rs |
| **Links** | [repository](https://github.com/pedrosanzmtz/htg) · [documentation](https://pypi.org/project/srtm-rs/) · [benchmark](https://github.com/pedrosanzmtz/htg/blob/5decd6be2837fb9f9d9152c62bd94455a05aa855/BENCHMARKS.md) |

## Verdict

The executive summary leads with '241,000x faster than srtm4', which the same document explains as srtm4 launching a C++ subprocess for every query (99,630 μs per query). The comparison it calls fair, against srtm.py, is 0.41 μs vs 1.43 μs per query (3.5x). That figure comes from 1,000 lookups of a single point (Mount Fuji) after a warm-up, on unspecified Apple Silicon, dated 2025-12-23, so it covers only the cached warm path. The '7GB → <100MB' memory claim refers to an unpublished Python/Flask service. The Rust-level numbers (about 150 ns warm, 2.2 µs/pt cold batches) compare htg versions with each other, not with a default.

**Why tier C:** First-party; scripts are committed but the hardware is only 'macOS (Apple Silicon)' and the fair comparison uses one repeated point.

## Use it when

- You serve many elevation lookups from local SRTM tiles
- You want compressed region packs (~12x smaller than .hgt)

## Skip it when

- You need evidence for cold or scattered queries against srtm.py (not measured)

## How it is fast

Tiles are memory-mapped or decoded from compressed packs into a lock-free cache, so a warm lookup is a few array reads.

## What it costs

- Separate pack format for compression

## Problems with the evidence

- Fair comparison repeats one point 1,000 times
- srtm4 comparison reflects its subprocess architecture
- Hardware not specified

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | **htg-python** | Rust + PyO3 | **0.41 μs** | **2,419,110 q/s** | 1.0x (baseline) | | **srtm.py** | Pure Python | 1.43 μs | 697,654 q/s | **3.5x slower** | | **srtm4** | Python + C++ (subprocess) | 99,630 μs | 10 q/s | **241,017x slower** |
>
> — [github.com/pedrosanzmtz/htg/blob/5decd6be2837fb9f9d9152c62bd94455a0…](https://github.com/pedrosanzmtz/htg/blob/5decd6be2837fb9f9d9152c62bd94455a05aa855/BENCHMARKS.md)

> - srtm4 shells out to C++ subprocess for EVERY query
>
> — [github.com/pedrosanzmtz/htg/blob/5decd6be2837fb9f9d9152c62bd94455a0…](https://github.com/pedrosanzmtz/htg/blob/5decd6be2837fb9f9d9152c62bd94455a05aa855/BENCHMARKS.md)

> - **Platform:** macOS (Apple Silicon) - **Python:** 3.12.12 - **Test:** 1,000 queries on LOCAL .hgt files (no download) - **Location:** Mount Fuji (35.3606°N, 138.7274°E) - **Test Date:** 2025-12-23
>
> — [github.com/pedrosanzmtz/htg/blob/5decd6be2837fb9f9d9152c62bd94455a0…](https://github.com/pedrosanzmtz/htg/blob/5decd6be2837fb9f9d9152c62bd94455a05aa855/BENCHMARKS.md)

> - **70x lower memory**: 7GB → <100MB with 100 cached tiles
>
> — [github.com/pedrosanzmtz/htg/blob/5decd6be2837fb9f9d9152c62bd94455a0…](https://github.com/pedrosanzmtz/htg/blob/5decd6be2837fb9f9d9152c62bd94455a05aa855/BENCHMARKS.md)

>         for _ in range(n_queries):             _ = elevation_data.get_elevation(35.3606, 138.7274)
>
> — [github.com/pedrosanzmtz/htg/blob/5decd6be2837fb9f9d9152c62bd94455a0…](https://github.com/pedrosanzmtz/htg/blob/5decd6be2837fb9f9d9152c62bd94455a05aa855/benchmarks/benchmark_all_libraries.py)

</details>
