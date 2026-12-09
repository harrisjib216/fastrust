# mappy-rs (multithreaded minimap2 for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3) over minimap2 C through minimap2-sys` · `MIT OR Apache-2.0` · 🔴 abandoned

> PyO3 binding to minimap2 through minimap2-rs with a multithreaded batch mapping API; 2.84x faster than mappy with 5 threads on a 4-core laptop, and no faster on one thread.

| | |
|---|---|
| **Beats** | mappy, minimap2's official Python binding (Cython over C), mapping reads one at a time from Python |
| **Claimed result** | Mean of 5 rounds: mappy 79.6177 s (2.84 relative); mappy-rs map_batch with 5 threads 28.0622 s (1.0), 4 threads 32.3371 s, 2 threads 53.8572 s, 1 thread 86.7404 s (3.09); mappy-rs mapping one read at a time 85.4424 s (3.04). |
| **Workload** | Mapping a set of reads (not published) to an hg38 minimap2 index from Python, either one sequence at a time with Aligner.map or with mappy-rs's threaded map_batch; pytest-benchmark. |
| **Metric** | time |
| **Hardware** | 2018 MacBook Pro (MacBookPro15,2), quad-core Intel Core i7 2.7 GHz with Hyper-Threading, 16 GB |
| **OS** | macOS |
| **Measured** | 2023-03-08 |
| **Last commit** | 2023-08-29 |
| **Platforms** | Python wheels on PyPI; builds from source with maturin |
| **Install** | pip install mappy-rs |
| **Links** | [repository](https://github.com/Adoni5/mappy-rs) · [benchmark](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md) |

## Verdict

In the README's run, mappy-rs's batched multithreaded mapping took 28.06 s with 5 threads against mappy's 79.62 s (2.84x) on a 4-core laptop. All of the gain is from threads: mapped one read at a time, or with one thread, mappy-rs was slightly slower than mappy (85.44 s and 86.74 s).

**Why tier C:** First-party pytest-benchmark run; the test code is in the repository and the laptop is described, but the reads and index are not public, versions are not given and there are 5 rounds of one configuration.

## Use it when

- A Python pipeline (such as readfish) maps many reads with minimap2 and is bound to one core with mappy
- You want streaming batch mapping without shelling out to the minimap2 binary

## Skip it when

- You map from a single thread: mappy was slightly faster
- You can run the minimap2 command line, which is multithreaded already
- You need a maintained package tracking current minimap2 releases

## How it is fast

It is the same minimap2 C code underneath. map_batch puts reads on a work queue that a set of Rust worker threads drain, each calling minimap2 through minimap2-rs, and results return to Python through a result queue, so mapping runs on several cores on plain Rust threads rather than under the GIL.

## What it costs

- Uses more cores for the same total work
- Smaller API than mappy, built for readfish's needs

## Problems with the evidence

- Reads and index are not published, so the run cannot be reproduced
- Baseline is single-threaded mappy; the README does not test mappy driven from several Python threads
- Five threads on a four-core, eight-thread laptop
- Old: measured in 2023, the pinned commit binds minimap2 2.26, and the project has had no commits since August 2023

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> A multi-threaded minimap2 aligner for python.
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

> A simple benchmark against classic mappy, and mappy_rs with incrementing numbers of threads, run on a 2018 Macbook.
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

> | Model Identifier             | MacBookPro15,2             |
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

> | Processor Name               | Quad-Core Intel Core i7    |
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

> | Processor Speed              | 2.7 GHz                    |
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

> | Memory                       | 16 GB                      |
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

> test_benchmark_multi[5]       | 26.8900 (1.0) | 30.0969 (1.0)  | 28.0622 (1.0) |
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

> test_benchmark_multi[4]       | 28.5573 (1.06)| 43.4543 (1.44) | 32.3371 (1.15)|
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

> test_benchmark_multi[2]       | 43.2616 (1.61)| 86.3859 (2.87) | 53.8572 (1.92)|
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

> test_classic_mappy[mappy_al]  | 78.5566 (2.92)| 82.8876 (2.75) | 79.6177 (2.84)|
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

> test_classic_mappy[mappy_al_rs]| 83.7239 (3.11)| 87.9675 (2.92) | 85.4424 (3.04)|
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

> test_benchmark_multi[1]       | 84.8418 (3.16)| 94.0907 (3.13) | 86.7404 (3.09)|
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

> | 0.0356 (1.0)  | 5             | 1
>
> — [github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be6…](https://github.com/Adoni5/mappy-rs/blob/2a04c47bfa9029344c6ea1314b6b9058be69bec9/README.md)

</details>
