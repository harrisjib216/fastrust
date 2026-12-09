# fmgrep (indexed grep over an FM-index)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Indexed grep with rg-compatible output: 12 ms median queries on Chromium against 498 ms for ripgrep, after a 38 s index build.

| | |
|---|---|
| **Beats** | ripgrep 15.2.0 (rg), which scans every file on each search; Microsoft tgrep and elgrep as other indexed searchers |
| **Claimed result** | Chromium tree, median over all queries: fmgrep server 12.1 ms vs rg 498 ms (41X), tgrep 206 ms, elgrep 58.2 ms; no server 37.7 ms; index build 38.04 s, 2.22 GB; Linux tree 4.90 ms vs rg 113 ms |
| **Workload** | One search process per query (literals, regexes, intersections, -i) over pinned linux, chromium and aosp checkouts, printing path:line:text; files in page cache. |
| **Metric** | per-query wall time (p50 and mean); index build time and size; memory |
| **Hardware** | AWS i4i.4xlarge: 16 vCPUs, Intel Xeon Platinum 8375C at 2.90 GHz, 123 GiB, local NVMe |
| **OS** | Ubuntu 24.04, kernel 7.0 |
| **Toolchain** | fmgrep 0.1.0 release build; ripgrep 15.2.0 |
| **Measured** | 2026-11-22 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Linux (measured), macOS; not Windows |
| **Install** | cargo install fmgrep |
| **Links** | [repository](https://github.com/pepeiborra/fmgrep) · [documentation](https://crates.io/crates/fmgrep) · [benchmark](https://github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc823678c/BENCHMARKS.md) |

## Verdict

On the Chromium tree a served fmgrep query took a median 12.1 ms against 498 ms for rg (41x), with output checked line-for-line against rg on every query; without a server it is 37.7 ms (13x). The win needs a 38 s, 2.22 GB index build first, so it pays off only for repeated searches of a tree that changes little.

**Why tier A:** Public harness (scripts/bench.sh and an EC2 runner script) on a stated AWS i4i.4xlarge (Xeon Platinum 8375C), with every tool version, pinned tree revisions and per-query correctness checks.

## Use it when

- Coding agents or tools that run hundreds of searches over a large, mostly static tree
- A shared search server for one commit of a monorepo

## Skip it when

- One-off searches: rg needs no 38 s index build
- Trees that change constantly, or Windows

## How it is fast

Builds an FM-index (a compressed suffix-array structure) of the tree once and answers each pattern from it, checking only candidate files, instead of scanning every file per query.

## What it costs

- Index build time, disk and up to several GB of RSS while indexing

## Problems with the evidence

- Experimental: index format and protocol may change
- Index is about 0.78x the repo size and holds the text unencrypted
- Not comparable work to rg: the index build is excluded from query times

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> An `fmgrep` server answers a query in the Chromium repo in a median 12.1 ms, 41X faster than `rg`,
>
> — [github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc…](https://github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc823678c/README.md)

> | rg | - | - | - | 494 ms | 509 ms | 490 ms | 508 ms | 480 ms | 510 ms | 509 ms | 524 ms | 498 ms | 511 ms | 99.10 MB | 104.58 MB | - | 8.23->8.33! |
>
> — [github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc…](https://github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc823678c/BENCHMARKS.md)

> | fmgrep | 38.04 s | 2.22 GB | 103 ms | 24.6 ms | 49.8 ms | 30.0 ms | 62.9 ms | 4.45 ms | 4.91 ms | 9.95 ms | 15.2 ms | 12.1 ms | 40.0 ms |
>
> — [github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc…](https://github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc823678c/BENCHMARKS.md)

> | fmgrep, no server | 43.09 s | 2.22 GB | - | 50.8 ms | 79.7 ms | 55.6 ms | 91.5 ms | 28.6 ms | 28.8 ms | 35.0 ms | 39.6 ms | 37.7 ms | 68.0 ms |
>
> — [github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc…](https://github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc823678c/BENCHMARKS.md)

> | tgrep | 39.29 s | 2.77 GB | 12.02 s | 191 ms | 436 ms | 510 ms | 859 ms | 161 ms | 401 ms | 143 ms | 585 ms | 206 ms | 515 ms |
>
> — [github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc…](https://github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc823678c/BENCHMARKS.md)

> | elgrep | 61.02 s | 3.23 GB | 61.46 s | 47.5 ms | 88.7 ms | 54.9 ms | 134 ms | 188 ms | 1.37 s | 77.1 ms | 882 ms | 58.2 ms | 403 ms |
>
> — [github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc…](https://github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc823678c/BENCHMARKS.md)

> | rg | - | - | - | 112 ms | 113 ms | 115 ms | 117 ms | 119 ms | 229 ms | 131 ms | 183 ms | 113 ms | 126 ms |
>
> — [github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc…](https://github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc823678c/BENCHMARKS.md)

> | fmgrep | 17.93 s | 1.11 GB | 99.8 ms | 4.07 ms | 5.11 ms | 7.98 ms | 14.0 ms | 6.67 ms | 10.2 ms | 18.5 ms | 19.2 ms | 4.90 ms | 7.34 ms |
>
> — [github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc…](https://github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc823678c/BENCHMARKS.md)

> AWS i4i.4xlarge spot instance (16 vCPUs, Intel Xeon Platinum 8375C at 2.90 GHz, 123 GiB, local NVMe formatted ext4), Ubuntu 24.04, kernel 7.0
>
> — [github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc…](https://github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc823678c/BENCHMARKS.md)

> ripgrep 15.2.0, tgrep 1.0.8, elgrep 1.0.0
>
> — [github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc…](https://github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc823678c/BENCHMARKS.md)

> measured 2026-11-22 (UTC)
>
> — [github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc…](https://github.com/pepeiborra/fmgrep/blob/3fcd6c7df8e6398706bd3c0609fcec7fc823678c/BENCHMARKS.md)

</details>
