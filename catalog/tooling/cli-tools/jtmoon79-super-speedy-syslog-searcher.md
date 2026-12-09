# s4, super_speedy_syslog_searcher (merging logs by datetime)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> CLI that merges log files from many formats in datetime order; 6x faster than grep | sort on the project's text-log test, though the musl build is only 1.4x faster.

| | |
|---|---|
| **Beats** | GNU grep 3.12 piped to GNU sort; lnav 0.13.2 and the Python logmerger 0.13.0 as other references; tracerpt.exe and Python/.NET EVTX dumpers for Windows logs |
| **Claimed result** | Ten 2.1 MB log files, datetime-filtered merge: s4 0.11.84 (glibc, system allocator) 18.9 ms vs grep+sort 112.6 ms, lnav 177.6 ms and logmerger 220.8 ms; the musl build 81.9 ms. Windows EVTX file: s4 10.25 ms vs evtx_dump.py 549.29 ms, EvtxECmd 478.86 ms and the Rust evtx_dump 6.97 ms. ETL file: s4 13.57 ms vs tracerpt.exe 120.84 ms. |
| **Workload** | Merging ten contrived log files (5,000 lines, 2,158,138 bytes each) filtered to a datetime range that prints 1,800 lines; plus single Windows EVTX, ETL and OneDrive ODL files |
| **Metric** | wall-clock mean (hyperfine), peak RSS |
| **Hardware** | AMD Ryzen 7 9700X (8 cores, 16 threads) |
| **OS** | Ubuntu 26 on WSL for text logs; Windows 11 Pro for EVTX, ETL and ODL |
| **Toolchain** | release profile, opt-level 3, x86_64-unknown-linux-gnu and -musl targets; rustc not stated |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-20 |
| **Platforms** | Linux, macOS, Windows and BSDs; reads syslog, journal, utmp, EVTX, ETL, ODL and compressed logs |
| **Install** | cargo install super_speedy_syslog_searcher |
| **Links** | [repository](https://github.com/jtmoon79/super-speedy-syslog-searcher) · [documentation](https://docs.rs/super_speedy_syslog_searcher) · [benchmark](https://github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44637e092e61a60285ba6e91e1434/README.md) |

## Verdict

The README only promises speed comparable to grep and sort; its hyperfine table has the glibc build 6x faster than grep | sort (18.9 vs 112.6 ms) while also parsing datetimes, which grep and sort don't do. The static musl build is much slower (81.9 ms), and on EVTX files the dedicated Rust evtx_dump (6.97 ms) beats s4 (10.25 ms).

**Why tier C:** First-party hyperfine runs with the comparison script in the repository and the CPU, targets and opt level listed, but no rustc version, and the text-log runs are on WSL with runs of about 20 ms.

## Use it when

- You need logs from several files or formats interleaved by timestamp, with datetime filtering
- You read Windows EVTX/ETL/ODL logs on Linux or Windows without PowerShell or Python tools

## Skip it when

- One plain-text file and grep is enough
- Speed on EVTX alone matters: evtx_dump was faster in the project's own table

## How it is fast

One thread per input file reads it in blocks, finds each line's datetime with precompiled patterns, binary-searches the file for the start of the requested datetime range instead of scanning it, and streams the per-file results into one datetime-ordered merge.

## What it costs

- Datetime-format detection can misparse unusual formats
- Static musl binaries are much slower than glibc ones

## Problems with the evidence

- The text-log test is about 20 ms per run, so process start-up is a large share
- grep | sort sorts lines as text and does not parse datetimes, so the results are not equivalent
- The musl build was more than 4x slower than the glibc build on the same test

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> - [Comparable speed as GNU `grep` and `sort`](#performance-comparison)
>
> — [github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44…](https://github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44637e092e61a60285ba6e91e1434/README.md)

> Using `hyperfine` for measurements. Run on AMD Ryzen 7 9700X 8-Core Processor with 16 cores.  #### Text log comparison<!-- omit in toc -->  A comparison of merging [ten large contrived log files](https://github.com/jtmoon79/super-speedy-syslog-searcher/tree/0.11.84/tools/compare-log-mergers). The ten log files have 5000 single-line log messages, 2158138 bytes (≈2.1 MB) each, with high-plane unicod…
>
> — [github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44…](https://github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44637e092e61a60285ba6e91e1434/README.md)

> |`s4`       |0.11.84|release             |system   |x86_64-unknown-linux-gnu |default   |fxsr,sse,sse2                                                                                                                                                |3        | 18.9 ±  2.5     |13.6    |23.6    |22004.4        |567.259         |26.614          |1.339           |1.168            |
>
> — [github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44…](https://github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44637e092e61a60285ba6e91e1434/README.md)

> |`s4`       |0.11.84|release             |system   |x86_64-unknown-linux-musl|default   |fxsr,sse,sse2                                                                                                                                                |3        | 81.9 ± 12.8     |51.4    |97.5    |20255.9        |891.347         |46.071          |5.577           |2.855            |
>
> — [github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44…](https://github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44637e092e61a60285ba6e91e1434/README.md)

> |`grep+sort`|3.12   |                    |         |x86_64                   |          |                                                                                                                                                             |         |112.6 ±  2.9     |110.7   |126.7   |24111.5        |609.479         |3.512           |0.293           |0.439            | |`lnav`     |0.13.2 |…
>
> — [github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44…](https://github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44637e092e61a60285ba6e91e1434/README.md)

> Run on Ubuntu 26 on WSL.
>
> — [github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44…](https://github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44637e092e61a60285ba6e91e1434/README.md)

> | Program         | Version         | Allocator | Platform               | CPU Features                  | Opt Level | Wall Clock (ms) | | --------------- | --------------- | --------- | ---------------------- | ----------------------------- | --------- | --------------: | | s4              | 0.11.84         | system    | x86_64-pc-windows-msvc | cmpxchg16b,fxsr,<br/>sse,sse2,sse3 | 3         |   …
>
> — [github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44…](https://github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44637e092e61a60285ba6e91e1434/README.md)

> | [tracerpt.exe]  | 10.0.26100.1    |           | Windows                |                               |           |  120.84 ± 25.55 |
>
> — [github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44…](https://github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44637e092e61a60285ba6e91e1434/README.md)

> | Program                   | Version   | Allocator | Platform               | CPU Features                  | Opt Level | Wall Clock (ms)  | | ------------------------- | --------- | --------- | ---------------------- | ----------------------------- | --------- | ---------------: | | s4                        | 0.11.84   | system    | x86_64-pc-windows-msvc | cmpxchg16b,fxsr,<br/>sse,sse2,sse3 | …
>
> — [github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44…](https://github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44637e092e61a60285ba6e91e1434/README.md)

> | [evtx_dump.py]            | 0.7.4     |           | Python 3.13.14         |                               | 2         |   549.29 ± 28.78 | | [evtx_dump]               | 0.15.1    |           | x86_64-pc-windows-msvc |                               |           |     6.97 ±  0.48 | | [EvtxECmd]                | 2026.10.2 |           | .NET                   |                               |      …
>
> — [github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44…](https://github.com/jtmoon79/super-speedy-syslog-searcher/blob/573ebc5e1ef44637e092e61a60285ba6e91e1434/README.md)

</details>
