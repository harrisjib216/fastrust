# dirinventory (multithreaded directory traversal, against GNU find)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Many-thread directory walker: 15.8x faster than single-threaded GNU find on a huge cached RAID tree, 1.8x on a USB HDD.

| | |
|---|---|
| **Beats** | GNU find (single-threaded), piped to wc -l |
| **Claimed result** | 212M-entry ext4 tree on RAID6 + dm-cache: find 54:20.20; 1 thread 27:22.23; 16 threads 7:29.27; 64 threads 3:26.64. USB3 laptop HDD (655,021 entries): find 4:50.03; 64 threads 2:41.82. README: 20 times faster in the most extreme case, 1.6 times on slow spinning disks |
| **Workload** | List every entry of a directory tree after dropping kernel caches, output piped to wc -l |
| **Metric** | wall-clock time from /usr/bin/time -v |
| **Hardware** | AMD Ryzen 9 3900X, 64 GB RAM; RAID6 HDDs with dm-cache, and a USB3 laptop HDD |
| **OS** | Linux, ext4 |
| **Measured** | 2022-01 |
| **Last commit** | 2022-02-01 |
| **Platforms** | Unix (uses openat/fstatat) |
| **Install** | cargo add dirinventory |
| **Links** | [repository](https://github.com/cehteh/dirinventory) · [documentation](https://docs.rs/dirinventory) · [benchmark](https://github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617a7c7d0bf7/BENCH.md) |

## Verdict

The README's '20 times faster' is not in its own notes: the best run on the 212M-entry backup tree is 3:26.64 vs find's 54:20.20, 15.8x (derived from page data), with 64 threads; on a USB HDD the best is 2:41.82 vs 4:50.03, 1.8x. The baseline is single-threaded find, so this shows what parallel I/O submission buys, not an edge over other parallel walkers (fd, jwalk, the ignore crate), which weren't tested. Single runs, and the crate was abandoned at 0.7.0 in January 2022.

**Why tier C:** First-party notes with /usr/bin/time output, CPU, filesystem and cache-dropping method stated, but one run per setting, a live production system 'not completely idle', and the test harness is the crate's ignored unit test.

## Use it when

- Reading the code as a design reference for I/O-parallel directory scanning

## Skip it when

- New code: jwalk, the ignore crate's parallel walker or fd are maintained and also multithreaded

## How it is fast

Dozens of gatherer threads issue directory reads concurrently, so the block layer and disk can reorder I/O; names are interned and entries reference their parent to save memory.

## What it costs

- Best results need 32-64 threads and a large backlog; results come back unordered

## Problems with the evidence

- Baseline is single-threaded find; no parallel walker was compared
- One run per configuration on a live system
- Can run out of file handles with many threads on deep trees (known defect per the notes)

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> 0. find ``` Command being timed: "find" User time (seconds): 102.16 System time (seconds): 514.58 Percent of CPU this job got: 18% Elapsed (wall clock) time (h:mm:ss or m:ss): 54:20.20
>
> — [github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617…](https://github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617a7c7d0bf7/BENCH.md)

> 212493384
>
> — [github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617…](https://github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617a7c7d0bf7/BENCH.md)

> Some dirs/files (655021 objects) from the above backupset are copied onto
>
> — [github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617…](https://github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617a7c7d0bf7/BENCH.md)

> Elapsed (wall clock) time (h:mm:ss or m:ss): 27:22.23
>
> — [github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617…](https://github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617a7c7d0bf7/BENCH.md)

> Elapsed (wall clock) time (h:mm:ss or m:ss): 7:29.27
>
> — [github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617…](https://github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617a7c7d0bf7/BENCH.md)

> 7. gatherer::test::load_dir 64 threads / 524288 backlog ```
>
> — [github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617…](https://github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617a7c7d0bf7/BENCH.md)

> Elapsed (wall clock) time (h:mm:ss or m:ss): 3:26.64
>
> — [github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617…](https://github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617a7c7d0bf7/BENCH.md)

> Elapsed (wall clock) time (h:mm:ss or m:ss): 4:50.03
>
> — [github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617…](https://github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617a7c7d0bf7/BENCH.md)

> Elapsed (wall clock) time (h:mm:ss or m:ss): 2:41.82
>
> — [github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617…](https://github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617a7c7d0bf7/BENCH.md)

> Testing machine is a 'AMD Ryzen 9 3900X 12-Core Processor' with 64GB RAM, not completely idle.
>
> — [github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617…](https://github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617a7c7d0bf7/BENCH.md)

> In the most extreme case this code can perform directory traversal 20 times faster. With slow spinning disks and moderate settings (16 threads) 1.6 times faster.
>
> — [github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617…](https://github.com/cehteh/dirinventory/blob/ce50bc66f834e966d449b100e0a0617a7c7d0bf7/README.md)

</details>
