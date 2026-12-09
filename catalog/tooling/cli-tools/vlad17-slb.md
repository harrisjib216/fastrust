# slb (sharded load-balancing flatmap/fold for Unix pipelines)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🔴 abandoned

> Hash-sharded parallel 'flatmap then fold' for shell pipelines; 8x to 33x faster than one awk process on 16 cores, never timed against GNU parallel.

| | |
|---|---|
| **Beats** | A single-threaded awk script doing the whole aggregation; GNU parallel --pipe --roundrobin is the tool it positions against but does not measure |
| **Claimed result** | 16-physical-cpu machine, one awk process vs slb: enwik9 word count 203.97 sec vs 6.20 sec; KDD12 (17G) feature frequencies 1032.18 sec 13721032 KB vs 122.50 sec 881436 KB (children not counted, about 12.3GB by htop); kdda (2.5G) distinct values per feature 388.72 sec 23895104 KB vs 26.79 sec 1499992 KB. About 33x, 8.4x and 14.5x (ratios derived from page data) |
| **Workload** | Keyed aggregations over large text: word frequencies in cleaned enwik9, feature frequencies in KDD12 (17 GB SVMlight), distinct values per feature in kdda (2.5 GB) |
| **Metric** | Wall-clock seconds and peak RSS of the parent process (/usr/bin/time) |
| **Hardware** | Machine with 16 physical CPUs (model not stated) |
| **Measured** | 2021-04 |
| **Last commit** | 2021-07-18 |
| **Platforms** | Unix (spawns shell pipelines) |
| **Install** | cargo install slb |
| **Links** | [repository](https://github.com/vlad17/slb) · [documentation](https://docs.rs/crate/slb/latest) · [benchmark](https://github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23/README.md) |

## Verdict

On a 16-physical-CPU machine slb's parallel pipelines beat one awk process by about 33x on an enwik9 word count (6.20 s vs 203.97 s), 8.4x on KDD12 feature counts (122.50 s vs 1032.18 s) and 14.5x on kdda distinct feature values (26.79 s vs 388.72 s) (derived from page data). That is parallel against serial, and the slb pipelines also hand tokenizing to tr, sed and ripgrep; the README never times a parallel map-reduce such as GNU parallel with a merge step, which is the comparison its 'less time' claim needs. Its memory figures leave out the child processes.

**Why tier C:** First-party /usr/bin/time transcripts with public datasets and exact commands; the machine is described only as having 16 physical CPUs, with no OS or versions.

## Use it when

- You run keyed aggregations (counts, distinct values) over files of many gigabytes on a many-core machine
- Your folds are existing awk or shell tools you want to keep

## Skip it when

- You are comparing against an already-parallel pipeline: the README has no numbers for that
- The input is a stream rather than a file (mapping splits --infile by byte ranges)

## How it is fast

It splits the input file across mapper processes, hashes the first word of each mapped line and routes it to one of several folder processes, so each folder owns a disjoint key range and no merge step is needed. The work runs on all cores, where the awk baseline uses one.

## What it costs

- Output is split across one file per folder
- Requires the mapper and folder commands to be correct shell pipelines

## Problems with the evidence

- Every comparison is parallel slb against a single awk process
- The KDD12 memory figure counts only the parent; the README notes the children peaked around 12.3 GB
- Word-count pipelines differ: slb maps with tr and ripgrep, the baseline tokenizes inside awk
- No machine model, OS or versions; one run each

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> Like `parallel --pipe --roundrobin` but load balancing is performed based on input line hashing.
>
> — [github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23…](https://github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23/README.md)

> Here's a word count example on a 16-physical-cpu machine:
>
> — [github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23…](https://github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23/README.md)

> # 203.97 sec
>
> — [github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23…](https://github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23/README.md)

> # 6.20 sec
>
> — [github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23…](https://github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23/README.md)

> # 17G     kdd12.tr
>
> — [github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23…](https://github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23/README.md)

> # 1032.18 sec 13721032 KB
>
> — [github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23…](https://github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23/README.md)

> # 122.50 sec 881436 KB # note above doesn't count child memory # eyeballing htop, max memory use is ~12.3GB
>
> — [github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23…](https://github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23/README.md)

> # 2.5G    kdda
>
> — [github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23…](https://github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23/README.md)

> # 388.72 sec 23895104 KB
>
> — [github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23…](https://github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23/README.md)

> # 26.79 sec 1499992 KB
>
> — [github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23…](https://github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23/README.md)

> Compared to an equivalent map-reduce, we use less memory, less time, and less code.
>
> — [github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23…](https://github.com/vlad17/slb/blob/b17e55b6763c0ce73e66e47e2b2863fe7fd28b23/README.md)

</details>
