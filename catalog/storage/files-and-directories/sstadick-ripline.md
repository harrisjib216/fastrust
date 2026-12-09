# ripline (line reader extracted from ripgrep)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Unlicense OR MIT` · 🔴 abandoned

> ripgrep's line buffer as a standalone crate: 8% faster than BufRead::read_until and about 1.9x faster than lines(), with an mmap mode that is faster still.

| | |
|---|---|
| **Beats** | std's BufRead::read_until, read_line and lines() over a BufReader |
| **Claimed result** | ripline_line_buffer 2.64 s vs read_until 2.86 s, read_line 4.16 s, lines() 5.05 s; ripline_mmap 2.16 s; LR::next_line 2.65 s; bstr_for_line 2.47 s. Buffered ripline is 1.08x, 1.58x and 1.91x faster than read_until, read_line and lines() (derived from page data). |
| **Workload** | Counting the lines of all_train.csv concatenated five times (~25 GB), file in the page cache |
| **Metric** | wall-clock time per pass, lines/s and MB/s |
| **Hardware** | AMD Ryzen 9 3950X, 64 GB DDR4, 1 TB NVMe |
| **OS** | Ubuntu 20 |
| **Measured** | 2021-07 |
| **Last commit** | 2021-07-02 |
| **Platforms** | Any Rust target (mmap mode needs memmap2 support) |
| **Install** | cargo add ripline |
| **Links** | [repository](https://github.com/sstadick/ripline) · [documentation](https://docs.rs/ripline) · [benchmark](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/README.md) |

## Verdict

On a ~25 GB cached file ripline's buffered reader took 2.64 s against 2.86 s for std's read_until, an 8% gain; the bigger 1.6x and 1.9x margins are over read_line and lines(), which also validate UTF-8 and allocate a String per line. The memory-mapped mode (2.16 s) is the fastest line splitter, but linereader's next_line (2.65 s) and bstr's for_byte_line (2.47 s) are level with or ahead of the buffered reader. The author labels these numbers crude, and the crate has not changed since July 2021.

**Why tier C:** Benchmark program in the repository and the machine stated, but a single run per method, no rustc version, and the author calls the results untrustworthy.

## Use it when

- grep-like tools that process bytes per line and want ripgrep's buffering without the grep crates

## Skip it when

- You already use bstr or linereader, which benchmark level with it
- You need String lines; the comparison with lines() is mostly UTF-8 checking and allocation

## How it is fast

Reads large blocks into a reusable buffer and finds terminators with memchr, yielding borrowed byte slices for every complete line in the buffer instead of copying each line out; the mmap mode splits the mapped file directly.

## What it costs

- Lines are byte slices, not &str
- The mmap mode is unsafe if the file changes underneath

## Problems with the evidence

- One run per method on a page-cached file; the author calls the benchmark crude and untrustworthy
- MB/s is computed with 1024x1024
- Unmaintained since 2021

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> The input used was [all_train.csv](https://archive.ics.uci.edu/ml/machine-learning-databases/00347/all_train.csv.gz), unzipped can catted together five times createing a ~25G file.
>
> — [github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca581…](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/README.md)

> | LR::next_line()       | 2.65s | 13196734/s |  9310.37 MB/s |
>
> — [github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca581…](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/README.md)

> | ripline_line_buffer() | 2.64s | 13277194/s |  9367.14 MB/s |
>
> — [github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca581…](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/README.md)

> | ripline_mmap()        | 2.16s | 16183503/s | 11417.55 MB/s |
>
> — [github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca581…](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/README.md)

> | bstr_for_line()       | 2.47s | 14174502/s | 10000.19 MB/s |
>
> — [github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca581…](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/README.md)

> | read_until()          | 2.86s | 12230594/s |  8628.75 MB/s |
>
> — [github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca581…](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/README.md)

> | read_line()           | 4.16s |  8417415/s |  5938.53 MB/s |
>
> — [github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca581…](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/README.md)

> | lines()               | 5.05s |  6930901/s |  4889.79 MB/s |
>
> — [github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca581…](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/README.md)

> Hardware: Ubuntu 20 AMD Ryzen 9 3950X 16-Core Processor w/ 64 GB DDR4 memory and 1TB NVMe Drive
>
> — [github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca581…](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/README.md)

> ## Crude and untrustworthy benchmarks
>
> — [github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca581…](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/README.md)

> (self.bytes as f64) / elapsed) / (1024.0 * 1024.0)
>
> — [github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca581…](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/examples/ripline_benchmark.rs)

</details>
