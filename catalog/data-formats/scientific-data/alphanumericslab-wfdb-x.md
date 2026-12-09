# WFDB-x Rust implementation (wfdbx, PhysioNet WFDB reader/writer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Scientific data formats (HDF5, NetCDF)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (one of seven native implementations: Python, C++, Rust, Julia, R, MATLAB/Octave, Kotlin)` · `LGPL-2.1-or-later AND GPL-3.0-or-later AND BSD-3-Clause` · 🟢 active

> Rust WFDB library from WFDB-x reads ECG records 2.0-6.9x faster than PhysioNet's C library thanks to block reading, but is slower than C at writing records and reading annotations.

| | |
|---|---|
| **Beats** | The original WFDB Software Package 10.7.0 C library and tools (rdsamp, rdann) from PhysioNet |
| **Claimed result** | Speed relative to the C library (Rust column): read long 6.9 (3.8 ms vs 26.0 ms), read long in physical units 2.0, read mimic 3.5, read wide 3.1, write long 0.85, read 4,500 annotations 0.31 (0.24 ms vs 0.07 ms), write 4,500 annotations 0.82; rdsamp 51.4 ms vs 210 ms |
| **Workload** | High-level read/write of three synthetic records (one-hour two-channel format-212 ECG at 360 Hz with 4,500 annotations, a 12-segment MIMIC-like record, a 10-minute 12-lead ECG) and the rdsamp/rdann/wfdbdesc tools; best of 7 calls, files in OS cache. |
| **Metric** | time (ms per call) |
| **Hardware** | x86-64 Linux virtual machine with 4 cores of an Intel Xeon at 2.1 GHz |
| **OS** | Linux |
| **Toolchain** | WFDB Software Package 10.7.0 (built with -g -O), WFDB-x 1.1.0, wfdb-python 4.3.1 |
| **Measured** | 2026-10 |
| **Last commit** | 2026-11-16 |
| **Platforms** | Linux (tested); others untested |
| **Install** | Add the wfdbx crate from the repository's rust/ directory |
| **Links** | [repository](https://github.com/alphanumericslab/wfdb-x) · [benchmark](https://arxiv.org/html/2611.01358v1) |

## Verdict

WFDB-x reimplements WFDB in seven languages, including Rust, with byte-identical output to the C library. Its Rust version reads an hour-long two-channel ECG in 3.8 ms against 26.0 ms for C (6.9x), and other records 2.0-3.5x faster. The paper says the gain comes from WFDB-x's block reader rather than the language: read frame by frame with getvec, its C++ library and the C library take the same time. Rust is slower than C for writing records (0.85x) and reading annotations (0.24 vs 0.07 ms, 0.31x), and is slightly slower at writing annotations (0.82x, which the paper calls the same time). The Rust rdsamp prints the record 4.1x faster than C's (51.4 vs 210 ms). Faster for bulk record reads, but not across the board.

**Why tier A:** Same-machine benchmark of all implementations against the unmodified C package (configure defaults, also checked at -O2), best-of-7 calls in two runs, outputs verified identical, scripts in the repository; first-party authors; run in a 4-core VM.

## Use it when

- Bulk-loading WFDB records (MIT-BIH, MIMIC-style) into Rust programs with identical results to the C library

## Skip it when

- Annotation-heavy workloads, where the C library's getann was about 3x faster
- Write-heavy pipelines, where Rust was 0.85x of C

## How it is fast

Reads samples in blocks and decodes whole signal arrays at once instead of the C library's frame-by-frame getvec calls; the paper shows frame-by-frame reading is as fast in C as in WFDB-x, so the gain is the access pattern, not the language.

## What it costs

- Mixed LGPL/GPL/BSD licensing

## Problems with the evidence

- Gain comes from block reading, which a C caller could also adopt
- First-party benchmark in a 4-core VM on synthetic records
- AI-assisted reimplementation; conformance-tested but young

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> C++, Rust and Julia read records 1.5 to 6.9 times faster than the C library: the hour of ECG takes 3.8 to 6.0 ms, against 26.0 ms in C.
>
> — [arxiv.org/html/2611.01358v1](https://arxiv.org/html/2611.01358v1)

> The difference in reading speed comes from WFDB-x’s block reader (Section 4 ), not from the language
>
> — [arxiv.org/html/2611.01358v1](https://arxiv.org/html/2611.01358v1)

> The C library reads annotation files fastest, in 0.07 ms for 4,500 annotations against 0.24 to 0.58 ms in Rust, C++ and Julia
>
> — [arxiv.org/html/2611.01358v1](https://arxiv.org/html/2611.01358v1)

> Read long 4.3 6.9 4.5 2.1 0.90 0.39 0.57 Read long (physical units) 2.3 2.0 2.5 1.8 0.81 0.30 0.42 Read mimic 2.3 3.5 2.7 1.3 0.59 0.23 0.16 Read wide 2.0 3.1 1.5 1.7 2.4 0.21 0.35 Write long 1.0 0.85 2.6 1.0 0.70 0.15 0.38 Read 4,500 annotations 0.25 0.31 0.13 0.06 0.01 0.01 0.01 Write 4,500 annotations 1.0 0.82 0.41 0.13 0.16 0.04 0.02
>
> — [arxiv.org/html/2611.01358v1](https://arxiv.org/html/2611.01358v1)

> The C++ and Rust rdsamp print the hour of ECG 4.1 to 5.3 times faster than the C rdsamp (40.1 and 51.4 ms against 210 ms)
>
> — [arxiv.org/html/2611.01358v1](https://arxiv.org/html/2611.01358v1)

> on a single machine: an x86-64 Linux virtual machine with 4 cores of an Intel Xeon at 2.1 GHz. The C library and tools were the unmodified WFDB Software Package 10.7.0, built by its own configure script with its own compiler options ( -g -O )
>
> — [arxiv.org/html/2611.01358v1](https://arxiv.org/html/2611.01358v1)

</details>
