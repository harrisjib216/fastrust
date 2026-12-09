# dsrs (Apache DataSketches CLI: approximate distinct count and heavy hitters)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust and C++ (Apache datasketches-cpp through cxx)` · `Apache-2.0` · 🟡 stale

> Approximate distinct-count and heavy-hitter CLI over Apache DataSketches; 7.5x faster than an awk hash set and 84x faster than sort -u on 200M lines, about 2% off.

| | |
|---|---|
| **Beats** | sort -u \| wc -l and an awk hash set for distinct lines; sort \| uniq -c \| sort -rn for the most frequent lines (Go topfew alongside) |
| **Claimed result** | Distinct lines in 1..100M printed twice: dsrs 5.22 sec 4288 KB (estimate 102055590) vs sort -u \| wc -l 438.66 sec 12880 KB and awk 39.28 sec 898240 KB (exact 100000000); top-3 heavy hitters over 10M numbers each followed by 1, 2, 3: dsrs --hh 4.48 sec 4560 KB vs sort \| uniq -c \| sort -rn 54.88 sec 8968 KB and Go topfew 10.67 sec 1060332 KB. About 84x and 7.5x faster on distinct counting, with a 2.1% overcount (derived from page data) |
| **Workload** | Pipe seq output into each tool: 200M lines with 100M distinct values for distinct counting; 40M lines in which 1, 2 and 3 each appear 10M+1 times for heavy hitters |
| **Metric** | Wall-clock seconds and peak RSS (/usr/bin/time) |
| **Measured** | 2021-06 |
| **Last commit** | 2025-08-17 |
| **Platforms** | Linux and macOS (needs a C++ compiler) |
| **Install** | cargo install dsrs |
| **Links** | [repository](https://github.com/vlad17/datasketches-rs) · [documentation](https://docs.rs/dsrs) · [benchmark](https://github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9f6cc041a5805/README.md) |

## Verdict

The launch pitch was 'sort -u | wc -l but faster, with less memory, and slightly wrong', and the README run bears it out: counting distinct lines in 1..100M printed twice took 5.22 s and 4,288 KB against 438.66 s for sort -u and 39.28 s and 898,240 KB for an awk hash set, with an estimate 2.1% high (derived from page data). Top-3 heavy hitters took 4.48 s against 54.88 s for sort | uniq -c | sort -rn. The fair exact baseline is the awk hash set (about 7.5x); sort -u does a full sort the task does not need.

**Why tier C:** First-party shell transcripts with /usr/bin/time and the exact commands; the machine, OS, locale and versions are not stated.

## Use it when

- You need approximate distinct counts or top-k over streams too large to hold or sort
- A few percent of error is acceptable
- You want mergeable sketches (--merge) across files or machines

## Skip it when

- You need exact counts
- The input is small enough that sort -u or awk finish in seconds
- You cannot build C++ code

## How it is fast

It streams lines into a compressed probabilistic counting (CPC) sketch or a frequent-items sketch of fixed size, so memory stays at a few megabytes and nothing is sorted or stored per distinct line. sort -u sorts every line; awk keeps every distinct line in a hash table.

## What it costs

- Approximate results
- Builds the C++ DataSketches headers through cxx

## Problems with the evidence

- No hardware, OS or locale stated; GNU sort is much faster under LC_ALL=C than in a UTF-8 locale, which can inflate the sort -u gap
- The estimate in the README run was 102,055,590 for 100,000,000 distinct lines
- One run per command

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> the following experiment checks how many unique lines exist when you print all numbers up to 100M twice.
>
> — [github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9…](https://github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9f6cc041a5805/README.md)

> 102055590 5.22 sec 4288 KB
>
> — [github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9…](https://github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9f6cc041a5805/README.md)

> 438.66 sec 12880 KB 100000000
>
> — [github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9…](https://github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9f6cc041a5805/README.md)

> 100000000 39.28 sec 898240 KB
>
> — [github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9…](https://github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9f6cc041a5805/README.md)

> m10=$((10 * 1000 * 1000)) seq $m10 | sed 's/$/\n1\n2\n3/'
>
> — [github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9…](https://github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9f6cc041a5805/README.md)

> 54.88 sec 8968 KB
>
> — [github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9…](https://github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9f6cc041a5805/README.md)

> 10.67 sec 1060332 KB
>
> — [github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9…](https://github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9f6cc041a5805/README.md)

> 4.48 sec 4560 KB
>
> — [github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9…](https://github.com/vlad17/datasketches-rs/blob/856ea0389909145200b4fdc55dd9f6cc041a5805/README.md)

</details>
