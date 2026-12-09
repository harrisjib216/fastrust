# mwa_hyperbeam (MWA primary beam model)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Domain scientific simulators (ecology, neuroscience, particle transport)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Rust (with Python, C and CUDA interfaces) implementation of the MWA FEE primary beam; about 7-10x faster than the Python mwa_pb and far lighter on memory in its authors' table.

| | |
|---|---|
| **Beats** | mwa_pb, the MWA's Python FEE beam code (and the mwa-reduce C++ implementation) |
| **Claimed result** | Serial, 500 directions: 10.0 ms vs mwa_pb 98.8 ms and mwa-reduce 115.2 ms; 100000 directions 1.82 s vs 13.4 s; 1000000 directions 18.1 s vs 139.8 s (25.0 MiB vs 51.6 GiB peak memory); parallel 1.55 s; about 7.4x and 7.7x over mwa_pb at the larger sizes (derived from page data) |
| **Workload** | Compute the MWA FEE beam response for N unique azimuth/zenith directions, serial unless marked parallel |
| **Metric** | Wall time and peak memory (time -v) |
| **Hardware** | AMD Ryzen 9 3900X (12 cores, 24 threads); NVIDIA GeForce RTX 2070 for CUDA |
| **Last commit** | 2026-11-24 |
| **Platforms** | Linux and macOS; Python bindings and optional CUDA/HIP |
| **Install** | cargo add mwa_hyperbeam, or pip install mwa_hyperbeam |
| **Links** | [repository](https://github.com/MWATelescope/mwa_hyperbeam) · [documentation](https://docs.rs/mwa_hyperbeam) · [benchmark](https://github.com/MWATelescope/mwa_hyperbeam/blob/1200cbfb7bf27b48ebc23948727cca023c783db9/README.md) |

## Verdict

On one Ryzen 9 3900X, serial hyperbeam computes 500 directions in 10.0 ms against 98.8 ms for mwa_pb and 115.2 ms for mwa-reduce, and 100,000 and 1,000,000 directions about 7x faster than mwa_pb (1.82 s vs 13.4 s, 18.1 s vs 139.8 s) while using megabytes of memory where mwa_pb needs gigabytes. A parallel run and a CUDA build go further. The numbers are the authors' own and undated, and they say they may be calling the C++ code wrongly.

**Why tier C:** First-party table with the CPU and GPU named; how each code was timed is described, but no scripts or versions.

## Use it when

- Calibrating or simulating MWA observations over many directions
- You hit memory limits with mwa_pb at 10^5+ directions

## Skip it when

- You need a different telescope's beam
- You need Everybeam's broader instrument support (no comparison published)

## How it is fast

Caches the per-frequency, per-delay spherical-harmonic coefficients, evaluates directions in compiled loops without Python array temporaries, and parallelises across directions with rayon or on the GPU.

## What it costs

- Needs the MWA FEE HDF5 coefficient file
- HDF5 is a native dependency unless built with hdf5-static

## Problems with the evidence

- First-party, undated numbers on one machine
- The authors suspect they may be calling the C++ mwa-reduce code wrongly

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> on the same system. The CPU is a Ryzen 9 3900X, which has 12 cores and SMT (24 threads). The CUDA benchmarks uses an NVIDIA GeForce RTX 2070.
>
> — [github.com/MWATelescope/mwa_hyperbeam/blob/1200cbfb7bf27b48ebc23948…](https://github.com/MWATelescope/mwa_hyperbeam/blob/1200cbfb7bf27b48ebc23948727cca023c783db9/README.md)

> | [mwa_pb](https://github.com/MWATelescope/mwa_pb) | 500     | 98.8 ms  | 134.6 MiB | |                                                  | 100000  | 13.4 s   | 5.29 GiB  | |                                                  | 1000000 | 139.8 s  | 51.6 GiB  | | mwa-reduce (C++)                                 | 500     | 115.2 ms | 48.9 MiB  |
>
> — [github.com/MWATelescope/mwa_hyperbeam/blob/1200cbfb7bf27b48ebc23948…](https://github.com/MWATelescope/mwa_hyperbeam/blob/1200cbfb7bf27b48ebc23948727cca023c783db9/README.md)

> | mwa_hyperbeam                                    | 500     | 10.0 ms  | 9.75 MiB  | |                                                  | 100000  | 1.82 s   | 11.3 MiB  | |                                                  | 1000000 | 18.1 s   | 25.0 MiB  | | mwa_hyperbeam (parallel)                         | 1000000 | 1.55 s   | 88.8 MiB  |
>
> — [github.com/MWATelescope/mwa_hyperbeam/blob/1200cbfb7bf27b48ebc23948…](https://github.com/MWATelescope/mwa_hyperbeam/blob/1200cbfb7bf27b48ebc23948727cca023c783db9/README.md)

> Not sure what's up with the C++ code. Maybe I'm calling `CalcJonesArray` wrong,
>
> — [github.com/MWATelescope/mwa_hyperbeam/blob/1200cbfb7bf27b48ebc23948…](https://github.com/MWATelescope/mwa_hyperbeam/blob/1200cbfb7bf27b48ebc23948727cca023c783db9/README.md)

</details>
