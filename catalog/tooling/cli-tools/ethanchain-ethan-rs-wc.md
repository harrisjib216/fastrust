# erwc / ethan-rs-wc (word count, against wc)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> wc clone that ties wc on a 1.2 GB file and is slower on small ones; it only wins clearly by counting several files in parallel.

| | |
|---|---|
| **Beats** | The system wc on macOS (BSD wc), run on the same files |
| **Claimed result** | largefile.txt (1244571298 bytes) 5.901 total vs 5.872 total; splitfile.txt (1000000015 bytes) 5.210 total vs 6.060 total; four files 6.166 total (156% cpu) vs 9.694 total; test.txt 0.006 total vs 0.004 total |
| **Workload** | Counting lines, words, characters and bytes of files from 46 bytes to 1.2 GB of generated base64 text, singly and four at once |
| **Metric** | wall time (shell time, single run) |
| **Hardware** | Intel Core i7-8559U @ 2.70GHz, 4 cores, 16 GB |
| **OS** | macOS |
| **Last commit** | 2024-10-20 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install ethan-rs-wc |
| **Links** | [repository](https://github.com/ethanchain/ethan-rs-wc) · [documentation](https://docs.rs/ethan-rs-wc) · [benchmark](https://github.com/ethanchain/ethan-rs-wc/blob/7b9529efef1b4130a0aad739e6550407b13bf57d/README.md) |

## Verdict

The README's own single-run timings do not support 'faster' as a general claim. On the largest file (1.2 GB) erwc and wc take the same time (5.901 s vs 5.872 s total), on the 1 GB file erwc is about 1.16x faster (5.210 vs 6.060 s), and on small files wc finishes first (0.004 vs 0.006 s). The clear win is the four-file run (6.166 vs 9.694 s), where erwc counts files in parallel (156% CPU) and wc reads them one after another. Each figure is one shell `time` reading, with nothing between runs to equalise caching, and the project has not changed since October 2024.

**Why tier C:** First-party; the CPU is named and the commands are shown, but each timing is a single `time` run on macOS with no repetition.

## Use it when

- Counting many large files at once on a multi-core machine

## Skip it when

- Single files, where wc was as fast or faster in the author's own table

## How it is fast

Reads files with buffered I/O and processes multiple input files on separate threads.

## What it costs

- Counting rules differ from wc's (the README argues erwc is 'more accurate')

## Problems with the evidence

- Single-run timings
- Baseline is BSD wc on macOS, not GNU coreutils
- Multi-file gain comes from threads

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Like wc command but not just wc command, more accurate and faster.
>
> — [github.com/ethanchain/ethan-rs-wc/blob/7b9529efef1b4130a0aad739e655…](https://github.com/ethanchain/ethan-rs-wc/blob/7b9529efef1b4130a0aad739e6550407b13bf57d/README.md)

> Timings were collected on a system with Intel(R) Core(TM) i7-8559U CPU @ 2.70GHz 4 core 16G.
>
> — [github.com/ethanchain/ethan-rs-wc/blob/7b9529efef1b4130a0aad739e655…](https://github.com/ethanchain/ethan-rs-wc/blob/7b9529efef1b4130a0aad739e6550407b13bf57d/README.md)

> | `erwc tests/data/test.txt`      | tests/data/test.txt      | 0.00s user 0.00s system 93% cpu 0.006 total  | 46         | | `wc tests/data/test.txt`        | tests/data/test.txt      | 0.00s user 0.00s system 76% cpu 0.004 total  | 46         |
>
> — [github.com/ethanchain/ethan-rs-wc/blob/7b9529efef1b4130a0aad739e655…](https://github.com/ethanchain/ethan-rs-wc/blob/7b9529efef1b4130a0aad739e6550407b13bf57d/README.md)

> | `erwc tests/data/splitfile.txt` | tests/data/splitfile.txt | 3.60s user 0.91s system 86% cpu 5.210 total  | 1000000015 | | `wc tests/data/splitfile.txt`   | tests/data/splitfile.txt | 5.86s user 0.18s system 99% cpu 6.060 total  | 1000000015 | | `erwc tests/data/largefile.txt` | tests/data/largefile.txt | 5.53s user 0.35s system 99% cpu 5.901 total  | 1244571298 | | `wc tests/data/largefile.txt`…
>
> — [github.com/ethanchain/ethan-rs-wc/blob/7b9529efef1b4130a0aad739e655…](https://github.com/ethanchain/ethan-rs-wc/blob/7b9529efef1b4130a0aad739e6550407b13bf57d/README.md)

> | `erwc tests/data/largefile.txt tests/data/splitfile.txt tests/data/sherlock.txt tests/data/test.txt` | 9.04s user 0.60s system 156% cpu 6.166 total | | `wc tests/data/largefile.txt tests/data/splitfile.txt tests/data/sherlock.txt tests/data/test.txt`   | 9.34s user 0.33s system 99% cpu 9.694 total  |
>
> — [github.com/ethanchain/ethan-rs-wc/blob/7b9529efef1b4130a0aad739e655…](https://github.com/ethanchain/ethan-rs-wc/blob/7b9529efef1b4130a0aad739e6550407b13bf57d/README.md)

</details>
