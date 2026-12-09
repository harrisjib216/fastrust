# backr (regex-filtered backup copier)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `BSD-3-Clause` · 🔴 abandoned

> Backup copier that selects files by regex and copies with several threads; one loosely controlled 2018 run copied 41 GB about 1.5x faster than cp -r or rsync single-threaded and 2x with 7 threads.

| | |
|---|---|
| **Beats** | cp -r and rsync -r |
| **Claimed result** | 41GB remote-to-remote copy: cp -r 33:50 (~1.21 GB/min), rsync -r 32:15 (~1.27), backr 0.2.2 22:58 (~1.78), backr -apt 3 20:26 (~2), backr -apt 7 16:36 (~2.49) |
| **Workload** | Copying 41 GB of user data from a remote location to a remote destination |
| **Metric** | wall time and GB/min |
| **Hardware** | Intel Core i7-4770 @ 3.9GHz |
| **OS** | Fedora 28 (kernel 4.16.14-300.fc28.x86_64) |
| **Toolchain** | rustc 1.26.2 (594fb253c 2018-06-01) |
| **Measured** | 2018-06 |
| **Last commit** | 2018-11-16 |
| **Platforms** | Linux (tested on Fedora) |
| **Install** | cargo install backr |
| **Links** | [repository](https://github.com/martinak1/backr) · [benchmark](https://static.crates.io/readmes/backr/backr-0.5.0.html) |

## Verdict

Copying 41 GB between two remote locations, single-threaded backr 0.2.2 took 22:58 against 33:50 for cp -r and 32:15 for rsync -r, and 16:36 with 7 threads. The author calls the setup very loosely controlled; it is one network-bound run from 2018, and the threaded figures compare parallel copying with single-stream cp and rsync.

**Why tier C:** First-party, one run timed with time, with CPU, OS and rustc stated but no published harness; the author asks readers to take it with a grain of salt.

## Use it when

- A one-off multi-threaded copy of regex-selected files where you will verify the result yourself

## Skip it when

- You need incremental sync, checksums or permission handling: rsync does these, backr listed them as to-do
- Production backups: unmaintained since 2018

## How it is fast

Walks the source and copies matching files with a configurable number of worker threads, keeping more transfers in flight than a single cp or rsync stream.

## What it costs

- No incremental updates or hash checking at the time of the benchmark

## Problems with the evidence

- Single run between remote locations, so network conditions dominate
- Threaded backr is compared with single-stream cp and rsync rather than with parallel rsync or similar

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> `cp -r`             33:50       ~1.21
>
> — [static.crates.io/readmes/backr/backr-0.5.0.html](https://static.crates.io/readmes/backr/backr-0.5.0.html)

> `rsync -r`          32:15       ~1.27
>
> — [static.crates.io/readmes/backr/backr-0.5.0.html](https://static.crates.io/readmes/backr/backr-0.5.0.html)

> `backr (0.2.2)      22:58       ~1.78
>
> — [static.crates.io/readmes/backr/backr-0.5.0.html](https://static.crates.io/readmes/backr/backr-0.5.0.html)

> `backr -apt 3`      20:26       ~2
>
> — [static.crates.io/readmes/backr/backr-0.5.0.html](https://static.crates.io/readmes/backr/backr-0.5.0.html)

> `backr -apt 7`      16:36       ~2.49
>
> — [static.crates.io/readmes/backr/backr-0.5.0.html](https://static.crates.io/readmes/backr/backr-0.5.0.html)

> This test was conducted by using the `time` command to measure the run time of each program as it copied 41GB of data from a remote location to a remote destination. Take the results with a grain of salt as the test is very simple and was performed in a very loosely controlled environment.
>
> — [static.crates.io/readmes/backr/backr-0.5.0.html](https://static.crates.io/readmes/backr/backr-0.5.0.html)

> Cpu: i7-4770 @ 3.9GHz
>
> — [static.crates.io/readmes/backr/backr-0.5.0.html](https://static.crates.io/readmes/backr/backr-0.5.0.html)

> OS: Fedora 28 4.16.14-300.fc28.x86_64
>
> — [static.crates.io/readmes/backr/backr-0.5.0.html](https://static.crates.io/readmes/backr/backr-0.5.0.html)

> Rust ver: rustc 1.26.2 (594fb253c 2018-06-01)
>
> — [static.crates.io/readmes/backr/backr-0.5.0.html](https://static.crates.io/readmes/backr/backr-0.5.0.html)

</details>
