# csv-split (pranavmk98)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Small multithreaded CSV splitter from a 2020 Show HN that split a 125 MB file in 0.43 s against 0.67 s for xsv.

| | |
|---|---|
| **Beats** | xsv split (Rust, csv crate) and PerformanceHorizonGroup's csv-split (C) |
| **Claimed result** | 0.428 s total vs 0.666 s for xsv and 1.150 s for the C csv-split on a 125MB, 2.7 million row CSV; about 1.6x faster than xsv (derived from page data) |
| **Workload** | Split worldcitiespop.csv (about 125 MB, 2.7 million rows) into files of at most N rows |
| **Metric** | Wall-clock time (shell time) |
| **Hardware** | Intel i5-8250U (4 cores, 8 threads), 8 GB RAM |
| **Measured** | 2020-05 |
| **Last commit** | 2020-05-25 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo install --git https://github.com/pranavmk98/csv-split (not on crates.io; the csv-split crate there is a different project) |
| **Links** | [repository](https://github.com/pranavmk98/csv-split) · [benchmark](https://github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591517964e897/README.md) |

## Verdict

The README times one split of the 125 MB worldcitiespop.csv: 0.428 s total for csv-split against 0.666 s for xsv and 1.150 s for the C splitter. It is a single `time` run on a laptop, the tool reads the whole file into memory first, and it was never published or updated after its 2020 Show HN.

**Why tier C:** First-party, one run per tool with the CPU and dataset named; no toolchain, no repeated measurements and no benchmark script.

## Use it when

- You need to split a CSV that fits in RAM into fixed-row chunks once and want to try a tiny tool

## Skip it when

- The file is larger than memory
- You want a maintained tool: xsv's successor qsv has a parallel split

## How it is fast

It loads the CSV into memory and writes output chunks from several threads at once, using more than one core (170% CPU in the timing) where xsv split ran on one.

## What it costs

- Memory use grows with the input size

## Problems with the evidence

- One run per tool with `time`; the gap is about 0.24 s
- Whole file is loaded into memory (the README lists streaming as future work)
- Not published to crates.io

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> is about 125MB and contains approximately 2.7 million rows.
>
> — [github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591…](https://github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591517964e897/README.md)

> These benchmarks ran on my admittedly underpowered machine with an Intel i5-8250U (4 Cores, 8 Threads) and 8GB of memory.
>
> — [github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591…](https://github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591517964e897/README.md)

> | `csv-split` | `0.36s user 0.36s system 170% cpu 0.428 total` |
>
> — [github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591…](https://github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591517964e897/README.md)

> | `xsv` | `0.58s user 0.09s system 99% cpu 0.666 total` |
>
> — [github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591…](https://github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591517964e897/README.md)

> | `csv-split` (in C) | `1.16s user 0.07s system 107% cpu 1.150 total` |
>
> — [github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591…](https://github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591517964e897/README.md)

> Ideally, the entire CSV would not be loaded into memory at once.
>
> — [github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591…](https://github.com/pranavmk98/csv-split/blob/3741b8f279d5220246147b2e16f591517964e897/README.md)

</details>
