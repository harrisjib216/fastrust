# Xvc (data versioning and pipelines on top of Git)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Rust DVC alternative: 1.7-8.8x faster than DVC 3.30.3 on file tracking and init, 51x on a 100-step pipeline run in parallel; the 1000-step comparison is invalid.

| | |
|---|---|
| **Beats** | DVC 3.30.3 (Python), installed via Homebrew |
| **Claimed result** | Init 48.6 ms vs 425.3 ms; tracking 15,000 small files 3.655 s vs 13.027 s; checkout 2.378 s vs 4.102 s; 10-step pipeline first run 229.8 ms vs 766.8 ms; 100-step pipeline first run 201.9 ms vs 10.383 s (DVC sequential in around 9.3 seconds, Xvc parallel in 0.2 seconds); 1000-step: DVC 469.534 s vs Xvc 460.0 ms, but Xvc's step list shows 10 steps. Ratios 8.8x, 3.6x, 1.7x, 3.3x and 51x (derived from page data) |
| **Workload** | Init a repository; track and re-check-out 15,000 Chinese-MNIST images; add 1 GB random files; run pipelines of 10, 100 and 1000 trivial steps (sha1sum or ls), first run and re-run without changes. |
| **Metric** | wall time (hyperfine, mostly single runs) |
| **Toolchain** | xvc v0.6.4-alpha (git build), DVC 3.30.3 |
| **Measured** | 2024-01 |
| **Last commit** | 2026-10-26 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install xvc |
| **Links** | [repository](https://github.com/iesahin/xvc) · [documentation](https://docs.xvc.dev) · [benchmark](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html) |

## Verdict

The author's reproducible how-to times Xvc against DVC 3.30.3 with mostly single hyperfine runs: repository init 48.6 ms vs 425.3 ms (DVC's figure includes a git commit), tracking 15,000 small files 3.655 s vs 13.027 s, checkout 2.378 s vs 4.102 s, and a first 100-step pipeline run 201.9 ms vs 10.383 s because DVC runs stages sequentially and Xvc in parallel. The headline 1000-step result (469.534 s vs 460.0 ms) is not a like-for-like run: the Xvc step list printed right before it counts 10 steps, not 1000. The document is from Xvc 0.6.4 at the turn of 2024, states no hardware, and the author calls it unscientific.

**Why tier C:** First-party; every command and its hyperfine output are published and tool versions are stated, but there is no hardware, most timings are single runs, and one comparison is invalid.

## Use it when

- Versioning many small data files alongside Git, where DVC's per-command overhead adds up
- Pipelines with many independent, short steps that can run in parallel

## Skip it when

- You depend on DVC's ecosystem (remotes, DVC Studio, experiment tracking) or its file formats
- Large single files, where the two were within about 1.4-2x

## How it is fast

A native binary with no Python start-up, parallel hashing and file operations, and a pipeline runner that executes independent steps concurrently where DVC repro runs stages one after another.

## What it costs

- Smaller user base and ecosystem than DVC

## Problems with the evidence

- The 1000-step comparison ran Xvc on a pipeline whose step list shows 10 steps
- Mostly single runs on unstated hardware, against DVC 3.30.3 from late 2023
- Some DVC timings include git add/commit, which Xvc does automatically

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-09</summary>

> This is mostly to satisfy my personal curiosity. I don't claim these are scientific experiments that describe the performance in all conditions.
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Checking in small files: We'll unzip 15,000 images from the Chinese-MNIST dataset and measure the time for dvc add and xvc file track
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> This document uses the most recent versions of Xvc and DVC. DVC is installed via Homebrew. $ dvc --version 3.30.3 $ xvc --version xvc v0.6.4-alpha.0-300-g08c034a-modified
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Benchmark 1: xvc init   Time (abs ≡):         48.6 ms
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> git commit -m "Init DVC"   Time (abs ≡):        425.3 ms
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Benchmark 1: xvc file track xvc-data/   Time (abs ≡):         3.655 s
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Time (abs ≡):        13.027 s
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Benchmark 1: xvc file recheck xvc-data/   Time (abs ≡):         2.378 s
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Benchmark 1: dvc checkout dvc-data.dvc A       dvc-data/   Time (abs ≡):         4.102 s
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Benchmark 1: dvc repro   Time (abs ≡):        766.8 ms
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Benchmark 1: xvc pipeline run   Time (abs ≡):        229.8 ms
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Benchmark 1: dvc repro   Time (abs ≡):        10.383 s
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Benchmark 1: xvc pipeline -p p100 run   Time (abs ≡):        201.9 ms
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Note that the first run of the commands is drastically different. DVC runs all stages sequentially, in around 9.3 seconds while Xvc runs them in parallel in 0.2 seconds.
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Benchmark 1: dvc repro   Time (abs ≡):        469.534 s
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> $ zsh -cl 'xvc pipeline step list --names-only | wc -l' Auto packing the repository in background for optimum performance. See "git help gc" for manual housekeeping.       10
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> Benchmark 1: xvc pipeline -p p1000 run   Time (abs ≡):        460.0 ms
>
> — [docs.xvc.dev/how-to/benchmark-versus-dvc.html](https://docs.xvc.dev/how-to/benchmark-versus-dvc.html)

> ## 0.6.5 (2024-01-01)
>
> — [github.com/iesahin/xvc/blob/095722e221d02eecd4b1ec9c74e4c2592b82d19…](https://github.com/iesahin/xvc/blob/095722e221d02eecd4b1ec9c74e4c2592b82d19e/CHANGELOG.md)

> - Add benchmarks between Xvc and DVC
>
> — [github.com/iesahin/xvc/blob/095722e221d02eecd4b1ec9c74e4c2592b82d19…](https://github.com/iesahin/xvc/blob/095722e221d02eecd4b1ec9c74e4c2592b82d19e/CHANGELOG.md)

</details>
