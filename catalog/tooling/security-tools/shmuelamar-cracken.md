# Cracken (mask wordlist generator, against hashcat maskprocessor and crunch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Mask and hybrid wordlist generator about 25% faster than hashcat's maskprocessor and 30x+ faster than crunch.

| | |
|---|---|
| **Beats** | hashcat's maskprocessor 0.73 (C) and crunch 3.6, writing to /dev/null |
| **Claimed result** | Mean seconds, Cracken vs maskprocessor: 1-8 digits 0.5566927139405851 vs 0.6872768797193255; 9 digits 4.826191873550415 vs 6.001537436530704 (crunch 184.7382996082306); upper+5 lower+digit 14.847241613599989 vs 19.144515344074794 (crunch 474.10969734191895). README: 25% increased performance over maskprocessor |
| **Workload** | Generate every candidate for masks ?d of length 1-8, 9 digits, and ?u?l?l?l?l?l?d, output to /dev/null |
| **Metric** | mean wall time over repeated runs (Python timing harness) |
| **Hardware** | Intel Core i7-9850H @ 2.60GHz |
| **OS** | Ubuntu 20.04, Linux 5.11.0-38-generic |
| **Toolchain** | rustc 1.56.1 (Cracken 0.1.8); gcc 9.3.0 for maskprocessor 0.73 and crunch 3.6 |
| **Measured** | 2021-11 |
| **Last commit** | 2021-11-22 |
| **Platforms** | Linux binaries; builds wherever Rust does |
| **Install** | cargo install cracken |
| **Links** | [repository](https://github.com/shmuelamar/cracken) · [benchmark](https://github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd28dc9260/benchmarks/README.md) |

## Verdict

Across three masks Cracken's mean time is 1.23-1.29x lower than maskprocessor's (e.g. 9 digits: 4.83 vs 6.00 s; ratios derived from page data), matching the README's '25%'. crunch is 32-38x slower. The comparison is fair (same masks, output to /dev/null, versions and compilers listed), but it is one laptop and the project has had no release since November 2021; maskprocessor hasn't changed much either, so the result likely still holds.

**Why tier A:** Runnable script (run_bench.py) and raw results JSON in the repo, with CPU, OS, kernel, rustc and gcc versions and tool versions stated; first-party.

## Use it when

- Generating large mask-based or hybrid (wordlist + mask) candidate lists for password auditing

## Skip it when

- You feed masks straight into hashcat, which generates candidates on the GPU itself

## How it is fast

A 256-entry jump table maps each character to its successor in the charset, the output buffer is pre-filled with newlines, and the main loop has no allocations.

## What it costs

- Unmaintained since 2021; Linux-only prebuilt binaries

## Problems with the evidence

- One laptop; Cracken 0.1.8 was measured, 1.0.1 is current
- First-party benchmark

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> "bench": "1-8digits", "max": 0.5793554782867432, "mean": 0.5566927139405851
>
> — [github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd…](https://github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd28dc9260/benchmarks/bench_results.json)

> "mean": 0.6872768797193255, "min": 0.6677320003509521, "std": 0.011805182628674903, "tool": "maskprocessor"
>
> — [github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd…](https://github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd28dc9260/benchmarks/bench_results.json)

> "bench": "9digits", "max": 5.045764923095703, "mean": 4.826191873550415
>
> — [github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd…](https://github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd28dc9260/benchmarks/bench_results.json)

> "bench": "9digits", "max": 184.7382996082306
>
> — [github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd…](https://github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd28dc9260/benchmarks/bench_results.json)

> "mean": 6.001537436530704, "min": 5.862338304519653, "std": 0.10106007268655405, "tool": "maskprocessor"
>
> — [github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd…](https://github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd28dc9260/benchmarks/bench_results.json)

> "mean": 14.847241613599989
>
> — [github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd…](https://github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd28dc9260/benchmarks/bench_results.json)

> "max": 474.10969734191895
>
> — [github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd…](https://github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd28dc9260/benchmarks/bench_results.json)

> "mean": 19.144515344074794
>
> — [github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd…](https://github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd28dc9260/benchmarks/bench_results.json)

> Cracken has 25% increased performance over hashcat's fast [maskprocessor][mp] (written in C).
>
> — [github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd…](https://github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd28dc9260/benchmarks/README.md)

> * Ubuntu 20.04 5.11.0-38-generic x86_64 Intel(R) Core(TM) i7-9850H CPU @ 2.60GHz * gcc 9.3.0 * rustc 1.56.1 * cracken v0.1.8 * maskprocessor 0.73 * crunch 3.6
>
> — [github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd…](https://github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd28dc9260/benchmarks/README.md)

> cmd = fn(mask, minlen, maxlen) + ' >/dev/null'
>
> — [github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd…](https://github.com/shmuelamar/cracken/blob/7a325ff799b5d542b756e2a72496c8dd28dc9260/benchmarks/run_bench.py)

</details>
