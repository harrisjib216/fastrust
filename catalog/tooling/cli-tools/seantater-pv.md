# pv (Rust reimplementation of Pipe Viewer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust Pipe Viewer clone that counts lines about 4.9x faster than pv 1.12.0 but is slower for plain pipe and display transfers.

| | |
|---|---|
| **Beats** | Upstream pv 1.12.0 (C) |
| **Claimed result** | Medians over seven runs, 256 MiB, Rust ms vs upstream ms (upstream time / Rust time): line counting 34.33 vs 169.51 (4.938); file to null 8.63 vs 6.17 (0.715); pipe to pipe 9.67 vs 6.66 (0.689); forced display 8.49 vs 6.32 (0.745); file to file 61.77 vs 62.83 (1.017) |
| **Workload** | Pass 256 MiB through pv in nine modes: file to null, pipe to pipe, file to file, line counting (-q -l), forced progress display, numeric and custom formats, rate limiting and a slow consumer |
| **Metric** | Median wall-clock milliseconds over seven measured runs |
| **Hardware** | Intel Core i7-12700H |
| **OS** | Linux x86_64 (CachyOS, kernel 7.2.8) |
| **Toolchain** | Locked release build of pv 0.5.0 (rustc version not recorded) |
| **Measured** | 2026-09-30 |
| **Last commit** | 2026-10-26 |
| **Platforms** | Linux (splice/copy_file_range acceleration), macOS, Windows |
| **Install** | cargo install pv --locked |
| **Links** | [repository](https://github.com/SeanTater/pv) · [documentation](https://docs.rs/crate/pv/latest) · [benchmark](https://github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199f8/benchmarks/README.md) |

## Verdict

The project's own nine-case comparison against pv 1.12.0 shows one large win and several losses. Line counting with -l takes 34.33 ms against 169.51 ms (4.938x), but upstream is faster copying a file to /dev/null (8.63 against 6.17 ms), pipe to pipe (9.67 against 6.66 ms) and with forced display (8.49 against 6.32 ms). File-to-file, rate-limited and slow-consumer runs are within a few percent. The README says it does not claim to beat upstream in general; the speed case rests on line counting.

**Why tier A:** Public harness that pins the upstream binary version and hashes, verifies output, randomizes order and records raw JSON with CPU and kernel; first-party, run from a dirty checkout, and the rustc version is not recorded.

## Use it when

- You use pv -l to count lines through a pipeline on large inputs

## Skip it when

- Your pv use is plain progress display on pipes, where upstream measured faster
- You rely on upstream options the clone does not cover; check its compatibility table

## How it is fast

Line counting uses memchr's vectorized newline search instead of a byte loop. Copying uses Linux splice and copy_file_range where the descriptors allow, and progress rendering runs on an interval rather than per block.

## What it costs

- Kernel-assisted copy paths are Linux-specific

## Problems with the evidence

- One machine, warm cache, seven runs
- Results JSON records a dirty git tree and no compiler version
- Several cases are within startup and scheduling noise, as the guide itself says

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Run on Unix with Python 3.11+, Rust, and an explicit upstream pv 1.12.0 binary:
>
> — [github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199…](https://github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199f8/benchmarks/README.md)

> Linux x86_64, Intel i7-12700H, warm cache, seven measured runs.
>
> — [github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199…](https://github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199f8/benchmarks/README.md)

> | File to null | 8.63 | 6.17 | 0.715 | | Pipe to pipe | 9.67 | 6.66 | 0.689 | | File to file | 61.77 | 62.83 | 1.017 | | Line counting | 34.33 | 169.51 | 4.938 | | Forced display | 8.49 | 6.32 | 0.745 |
>
> — [github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199…](https://github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199f8/benchmarks/README.md)

> Most use 256 MiB;
>
> — [github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199…](https://github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199f8/benchmarks/README.md)

> Line counting is substantially faster here; upstream remains faster for pipes and several short transfer/display cases.
>
> — [github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199…](https://github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199f8/benchmarks/README.md)

> Performance wins are workload-specific; this project does not claim it universally beats upstream.
>
> — [github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199…](https://github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199f8/README.md)

> "git_dirty": true,
>
> — [github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199…](https://github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199f8/benchmarks/results-2026-09-30.json)

> "rust": "pv 0.5.0",
>
> — [github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199…](https://github.com/SeanTater/pv/blob/e37eaf2017eee5e0b33df2bef9e4cc7eaa7199f8/benchmarks/results-2026-09-30.json)

</details>
