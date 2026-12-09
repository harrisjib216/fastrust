# linereader (borrowed-slice line reader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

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

**Why tier C:** First-party; the CPU, OS and input file are named, but the benchmark program, the rustc version and the build flags are not published.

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

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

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

</details>
