# sortuniq

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Hash-based replacement for sort | uniq -c that counted 200 million words 6x faster with 21x less memory, unsorted.

| | |
|---|---|
| **Beats** | sort \| uniq -c (GNU coreutils) |
| **Claimed result** | sortuniq -c 17.5s (single core, 190MB max RSS) vs sort \| uniq -c 111s (405s total user time, ~4gb); 6x-23x speedup and 21x memory improvement |
| **Workload** | Count distinct lines in more than 200 million words extracted from 1 GB of Wikipedia pages |
| **Metric** | time and peak memory |
| **Measured** | 2019-01 |
| **Last commit** | 2023-02-18 |
| **Platforms** | Anywhere Rust builds |
| **Install** | cargo install sortuniq |
| **Links** | [repository](https://github.com/FauxFaux/sortuniq) · [documentation](https://docs.rs/crate/sortuniq) · [benchmark](https://github.com/FauxFaux/sortuniq/blob/962d16ece6763a2a5ae4db0c833de035acb8fbdc/README.md) |

## Verdict

On more than 200 million words from a gigabyte of Wikipedia text, sortuniq -c took 17.5s and 190MB against 111s (405s of user time) and about 4 GB for sort | uniq -c, which the README calls a 6x-23x speedup. sortuniq counts with a hash map and prints unsorted, so it skips the full sort that the pipeline does; the locale (sort's collation is much slower outside LC_ALL=C), the coreutils version and the machine aren't stated, and a hash-based awk '!seen[$0]++' or sort -u under LC_ALL=C would be the fair comparison.

**Why tier D:** One indicative run described in prose, with no machine, locale or exact commands.

## Use it when

- You need distinct values or counts from a large stream and don't need them sorted
- You want results to appear while the input is still streaming

## Skip it when

- You need sorted output, or the number of distinct lines doesn't fit in memory

## How it is fast

It keeps one hash map entry per distinct line and streams the input once, so memory scales with the number of distinct lines and nothing is sorted; sort | uniq -c sorts every line (spilling to temporary files) before counting adjacent duplicates.

## What it costs

- Memory grows with the number of distinct lines
- No sorted output

## Problems with the evidence

- Output order differs from sort | uniq
- Locale and machine not stated; sort is far slower outside LC_ALL=C
- Single indicative run

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> * `| sortuniq -c` takes 17.5s (single core) and 190MB of memory (max RSS)  * `| sort | uniq -c` takes 111s (405s total user time) and around 4gb of memory.  That's a 6x-23x speedup, and a 21x memory improvement.
>
> — [github.com/FauxFaux/sortuniq/blob/962d16ece6763a2a5ae4db0c833de035a…](https://github.com/FauxFaux/sortuniq/blob/962d16ece6763a2a5ae4db0c833de035acb8fbdc/README.md)

> I took a gigabyte of rendered Wikipedia pages, and extracted the "words", giving >200 million lines.
>
> — [github.com/FauxFaux/sortuniq/blob/962d16ece6763a2a5ae4db0c833de035a…](https://github.com/FauxFaux/sortuniq/blob/962d16ece6763a2a5ae4db0c833de035acb8fbdc/README.md)

</details>
