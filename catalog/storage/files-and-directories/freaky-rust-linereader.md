# linereader (borrowed-slice line reader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Buffered reader that hands out lines as borrowed byte slices; 1.3x BufRead::read_until and 2.1x lines() in a 2019 benchmark.

| | |
|---|---|
| **Beats** | std's BufRead::read_until, read_line and lines() over a BufReader |
| **Claimed result** | 976 MB, 10.3 million line file: read() 0.25s (3907.62 MB/s), LR::next_batch() 0.27s (3608.55 MB/s), LR::next_line() 1.51s (648.35 MB/s), read_until() 1.94s (502.47 MB/s), read_line() 2.54s (384.97 MB/s), lines() 3.23s (301.77 MB/s). next_line is 1.29x read_until and 2.1x lines() (derived from page data). |
| **Workload** | Reading 'Dickens_Charles_Pickwick_Papers.xml' concatenated 480 times (976 MB, 10.3 million lines) line by line |
| **Metric** | throughput |
| **Hardware** | Westmere Xeon 2.1GHz |
| **OS** | FreeBSD (ZFS) |
| **Measured** | 2019-01 |
| **Last commit** | 2019-09-13 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add linereader |
| **Links** | [repository](https://github.com/freaky/rust-linereader) · [documentation](https://docs.rs/linereader) · [benchmark](https://github.com/freaky/rust-linereader/blob/0f76ccab356e6e616fbfd88de27413f12d654c97/README.md) |

## Verdict

On the author's 976 MB file, next_line() read 648.35 MB/s against 502.47 MB/s for read_until (1.29x) and 301.77 MB/s for lines() (2.1x), and next_batch() ran near raw read() speed. The margin over read_until is modest and the numbers date from 2019 on FreeBSD.

**Why tier B:** The headline table is first-party, with CPU, OS and input named but no published benchmark program or rustc version; two third parties that publish competing line readers (ripline on a stated Ryzen 9 3950X, simple_lines with criterion on a stated MacBook Pro) independently measured next_line() ahead of std's read_until, read_line and lines().

## Use it when

- Byte-oriented line processing over large files where read_until's copy shows up in a profile
- You can work with &[u8] and do not need lines longer than the buffer

## Skip it when

- You need String lines or UTF-8 validation anyway
- Lines may exceed the buffer: they are split silently with no incomplete-line signal
- You already depend on bstr: the README says its for_byte_line performs similarly without the line-length limit

## How it is fast

It searches its own 64 KiB buffer with memchr and returns slices into it, so there is no copy into a caller's Vec as with read_until and, unlike lines(), no UTF-8 validation or String allocation per line; next_batch() returns every complete line in the buffer at once.

## What it costs

- Line length is limited to the buffer size; longer lines come back in pieces
- Lines borrow the reader, so one must be dropped before reading the next

## Problems with the evidence

- 2019 numbers on FreeBSD with a Westmere Xeon; the benchmark program and rustc version are not given
- One input file with fairly short lines
- Two independent runs by authors of competing line readers agree on the direction: ripline's README (2021, Ryzen 9 3950X, ~25 GB CSV, harness adapted from linereader's) has next_line() at 2.65 s against 2.86 s for read_until, 4.16 s for read_line and 5.05 s for lines() (1.08x, 1.57x and 1.91x), and simple_lines' README (January 2021, 2019 MacBook Pro i7, 34.4 MB XML, criterion) has it at 43.48 ms against 127.73 ms for BufReader::lines() (2.94x) (ratios derived from page data).

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> concatinated to itself 480 times.  The resulting file is 976 MB and 10.3 million lines long.
>
> — [github.com/freaky/rust-linereader/blob/0f76ccab356e6e616fbfd88de274…](https://github.com/freaky/rust-linereader/blob/0f76ccab356e6e616fbfd88de27413f12d654c97/README.md)

> ### Westmere Xeon 2.1GHz, FreeBSD/ZFS.
>
> — [github.com/freaky/rust-linereader/blob/0f76ccab356e6e616fbfd88de274…](https://github.com/freaky/rust-linereader/blob/0f76ccab356e6e616fbfd88de27413f12d654c97/README.md)

> | read()           |   0.25s |  41429738/s |  3907.62 MB/s | | LR::next_batch() |   0.27s |  38258946/s |  3608.55 MB/s | | LR::next_line()  |   1.51s |   6874006/s |   648.35 MB/s | | read_until()     |   1.94s |   5327387/s |   502.47 MB/s | | read_line()      |   2.54s |   4081562/s |   384.97 MB/s | | lines()          |   3.23s |   3199491/s |   301.77 MB/s |
>
> — [github.com/freaky/rust-linereader/blob/0f76ccab356e6e616fbfd88de274…](https://github.com/freaky/rust-linereader/blob/0f76ccab356e6e616fbfd88de27413f12d654c97/README.md)

> [bstr](https://crates.io/crates/bstr): as of 0.2.8 the `for_byte_line` and `for_byte_line_with_terminator` `BufRead` extension trait functions should perform similarly, without `LineReader`'s line length limitations.
>
> — [github.com/freaky/rust-linereader/blob/0f76ccab356e6e616fbfd88de274…](https://github.com/freaky/rust-linereader/blob/0f76ccab356e6e616fbfd88de27413f12d654c97/README.md)

> There is no incomplete line detection, and as documented, lines that extend beyond the configured buffer can be spread across multiple "lines"
>
> — [github.com/freaky/rust-linereader/blob/0f76ccab356e6e616fbfd88de274…](https://github.com/freaky/rust-linereader/blob/0f76ccab356e6e616fbfd88de27413f12d654c97/README.md)

> Initial benchmark script take from [rust-linereader](https://github.com/Freaky/rust-linereader), which is also included in the benchmarks as `LR:*`.
>
> — [github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca581…](https://github.com/sstadick/ripline/blob/bfd4deb1ce76c35990aa46f69d065ca5816198a3/README.md)

> | LR::next_line()       | 2.65s | 13196734/s |  9310.37 MB/s |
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

> which is 34.4 MB big and 845k lines long.
>
> — [github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95…](https://github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95dd17df9e391d/README.md)

> ### Bacbook Pro 2019 2.6 GHz 6-Core Intel Core i7
>
> — [github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95…](https://github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95dd17df9e391d/README.md)

> linereader::LineReader().next_line()  time:   [43.261 ms **43.480 ms** 43.714 ms]
>
> — [github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95…](https://github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95dd17df9e391d/README.md)

> std::BufReader::lines()  time:   [125.78 ms **127.73** ms 129.82 ms]
>
> — [github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95…](https://github.com/mineichen/simple_lines/blob/0287284de7585fc3b61554586e95dd17df9e391d/README.md)

</details>
