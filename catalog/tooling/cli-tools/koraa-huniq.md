# huniq (hash-based uniq)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🟡 stale

> Removes or counts duplicate lines with a hash set instead of sorting; about 20x to 32x faster than sort -u in two separate measurements, because it skips the sort.

| | |
|---|---|
| **Beats** | GNU sort -u (and sort \| uniq -c for counting); awk '!visited[$0]++' and datamash alongside |
| **Claimed result** | huniq README (words from /usr/share/dict repeated N times, unsorted input): uniq mode, 1 repetition 0.26 s vs 7.30 s for sort -u, 1.63 for awk and 1.78 for datamash; 100 repetitions 43.65 vs 1062.07 s; around 30 times faster than sort -u in the README's words, about 20x to 31x across the table's rows (derived from page data). Count mode (huniq -c vs sort \| uniq -c): 1.47 vs 7.71 s at 1 repetition and 90.80 vs 933.67 s at 100. runiq README (independent): 25,000,000 JSON lines (~1.9 GB, 20.67% duplicates), huniq 11.9s vs sort -u 380.2s unsorted and 11.6s vs 58.7s on sorted input (uniq: 24.9s); 100,000,000 lines (~7.7 GB, 55.69% duplicates), 31.2s vs 2529.9s unsorted (about 81x, derived from page data). Memory: 298.5MB vs 8.33GB for sort -u on the smaller file. |
| **Workload** | Remove duplicate lines (and, in count mode, count them) from a stream: the system word lists repeated 1 to 100 times (huniq), or 25 and 100 million generated JSON documents with output to /dev/null (runiq) |
| **Metric** | time |
| **Measured** | 2024-01-05 |
| **Last commit** | 2024-01-26 |
| **Platforms** | Anywhere Rust builds (Unix pipes) |
| **Install** | cargo install huniq |
| **Links** | [repository](https://github.com/koraa/huniq) · [documentation](https://docs.rs/crate/huniq/latest) · [benchmark](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md) |

## Verdict

huniq's own run has it about 20x to 31x faster than sort -u and about 5x to 10x faster than sort | uniq -c, and runiq's author measured it independently at 11.9 s against 380.2 s for sort -u on 25 million JSON lines (about 32x). The comparison is with a sort, which does more work: huniq keeps first-seen order and does not sort its output.

**Why tier B:** The 2024 measurement is by the author of a competing tool (runiq), independent of huniq's author, with the data generator templates published; it names no hardware or tool versions. huniq's own 2020 table comes with its benchmark script but no hardware either.

## Use it when

- Deduplicating large unsorted streams where output order does not matter beyond first occurrence (logs, URL lists, IDs)
- Replacing sort | uniq -c when you need counts but not sorted output, where it measured about 5x to 10x faster

## Skip it when

- You need sorted output; sort -u still has to run
- Input is already sorted, where plain uniq streams in constant memory (24.9 s vs 11.6 s in runiq's run, so huniq still won, but by 2x rather than 32x)
- Memory is tight: count mode used about 132 MB against 12 MB for sort | uniq -c in huniq's own table

## How it is fast

It hashes each line and keeps the hashes in a hash set, printing a line the first time its hash is seen, so the work is one pass over the input and memory grows with the number of distinct lines rather than the input size. sort -u has to sort the whole input (spilling to temporary files when it is large) before it can drop duplicates.

## What it costs

- Memory grows with the number of distinct lines, unlike uniq on sorted input
- Count mode (-c) output order is not stable
- Uniq mode stores only a 64-bit hash of each line, so a hash collision would silently drop a distinct line (very unlikely, but not impossible)

## Problems with the evidence

- Unequal work: sort -u sorts, huniq does not; the speedup is mostly the cost of sorting
- Neither page states hardware, the sort version or locale (LC_ALL=C makes GNU sort much faster), or the huniq version
- huniq's own table dates from version 2.1 (January 2020); the current release is 2.7.0
- The gap depends on the duplicate rate and input size: 20x to 31x in huniq's table, 32x and 81x in runiq's two files

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> `huniq` replaces `sort | uniq` (or `sort -u` with gnu sort) and `huniq -c` replaces `sort | uniq -c`
>
> — [github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a…](https://github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a9/readme.md)

> The benchmarks work by repeatedly feeding the implementations with data from /usr/share/dict/* and measuring memory usage and time needed to process the data with the unix `time` tool.
>
> — [github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a…](https://github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a9/readme.md)

> Compared to `sort -u`: huniq is around 30 times faster.
>
> — [github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a…](https://github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a9/readme.md)

> 1            huniq2-rust        0.26      29524 1            huniq1-c++         1.67      26188 1            awk                1.63     321936 1            datamash           1.78       9644 1            shell              7.30       9736
>
> — [github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a…](https://github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a9/readme.md)

> 100          huniq2-rust       43.65      29492 100          huniq1-c++       154.99      26180 100          awk              239.66     321956 100          datamash         285.94      12148 100          shell           1062.07      12208
>
> — [github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a…](https://github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a9/readme.md)

> Here the rust implementation is between 25% and 50% faster than the C++ implementation and between 5x and 10x faster than `sort | uniq -c`.
>
> — [github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a…](https://github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a9/readme.md)

> 1            huniq2-rust       1.47     132096 1            huniq1-c++        1.85      60196 1            awk               2.79     362940 1            datamash          2.28       9636 1            shell             7.71      11716
>
> — [github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a…](https://github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a9/readme.md)

> 100          huniq2-rust      90.80     132080 100          huniq1-c++      150.41      60196 100          awk             163.13     363008 100          datamash        322.70      12212 100          shell           933.67      14100
>
> — [github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a…](https://github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a9/readme.md)

> { measure sort -u >/dev/null; } 2>&1
>
> — [github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a…](https://github.com/koraa/huniq/blob/1078e77688187e8979499c93cab3ac5eedab80a9/benchmark.sh)

> File Size:     1,913,658,811 (~1.9 GB) Total Count:      25,000,000 Unique Count:     19,832,571 Dup Offset:        5,167,429 Dup Rate:             20.67%
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

> | uniq  | N/A        | N/A             | N/A               | 24.9s         | 1.6MB           | | sort  | -u         | 380.2s          | 8.33GB            | 58.7s         | 8.15GB          | | uq    | N/A        | 22.6s           | 2.34GB            | 21.0s         | 2.34GB          | | huniq | N/A        | 11.9s           | 298.5MB           | 11.6s         | 300.7MB         |
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

> File Size:     7,654,658,706 (~7.7 GB) Total Count:     100,000,000 Unique Count:     44,305,712 Dup Offset:       55,694,288 Dup Rate:             55.69%
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

> | sort  | -u         | 2529.9s         | 12.70GB           | 373.0s        | 12.42GB         | | uq    | N/A        | 76.4s           | 5.03GB            | 57.9s         | 5.03GB          | | huniq | N/A        | 31.2s           | 586.3MB           | 28.4s         | 587.4MB         |
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

> All of these numbers are with the tool output being written to `/dev/null`.
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

</details>
