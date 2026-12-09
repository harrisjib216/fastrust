# runiq (duplicate line filter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Filters duplicate lines with a choice of hash-set, pre-hashed, Bloom-filter or sorted-input strategies; about 31x faster than sort -u and 2.4x faster than uniq in its README's run.

| | |
|---|---|
| **Beats** | GNU sort -u on unsorted input and uniq on sorted input; huniq and uq alongside |
| **Claimed result** | 25,000,000 generated JSON lines (~1.9 GB, 20.67% duplicates), output to /dev/null: runiq -f quick 12.1s and -f compact 17.8s vs sort -u 380.2s on unsorted input; on sorted input runiq -f sorted 10.3s vs uniq 24.9s. 100,000,000 lines (~7.7 GB, 55.69% duplicates): -f quick 34.7s vs sort -u 2529.9s unsorted; -f sorted 24.9s vs uniq 105.8s sorted. About 31x and 73x over sort -u, and 2.4x and 4.2x over uniq (derived from page data). huniq: 11.9s and 31.2s. |
| **Workload** | Remove duplicate lines from 25 million and 100 million JSON documents generated with Jen from the repository's basic template, unsorted and pre-sorted, writing output to /dev/null |
| **Metric** | time |
| **Measured** | 2024-01-05 |
| **Last commit** | 2025-12-12 |
| **Platforms** | Anywhere Rust builds; also usable as a library |
| **Install** | cargo install runiq |
| **Links** | [repository](https://github.com/whitfin/runiq) · [documentation](https://docs.rs/runiq) · [benchmark](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md) |

## Verdict

In its README's table runiq's hashed filter took 12.1 s against 380.2 s for sort -u on 25 million JSON lines (about 31x), and its sorted-input filter beat uniq (10.3 s vs 24.9 s). The author calls the numbers a reference point rather than a competition; huniq was slightly faster than every runiq filter on unsorted input.

**Why tier C:** First-party README table; the data generator templates are in the repository, but hardware, OS, tool versions and the number of runs are not stated.

## Use it when

- Deduplicating large unsorted streams when output need not be sorted
- Input already sorted: -f sorted beat uniq by 2.4x to 4.2x in constant memory
- Memory is tight and rare false positives are acceptable: -f compact used 162.2MB on the 1.9 GB file

## Skip it when

- You need sorted output
- You cannot accept dropped unique lines: the compact filter is probabilistic, and the quick filter compares 64-bit hashes rather than the lines themselves

## How it is fast

The quick filter keeps only a 64-bit hash of each line in a hash set, so it makes one pass and uses memory per distinct line, not per byte; sort -u has to sort the whole input first. The compact filter replaces the set with a scaling Bloom filter, and the sorted filter compares each line only with the previous one, like uniq, with less per-line overhead.

## What it costs

- Hash-set filters hold one entry per distinct line in memory (298.7MB for -f quick, 2.33GB for -f simple on the 1.9 GB file)
- The compact filter can drop a unique line as a false positive

## Problems with the evidence

- First-party, with no hardware, OS, tool versions, locale for sort, or run count given
- Unequal work against sort -u, which sorts its output
- huniq, a similar hash-set tool, was a little faster than runiq's quickest filter (11.9s vs 12.1s, 31.2s vs 34.7s)

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> File Size:     1,913,658,811 (~1.9 GB) Total Count:      25,000,000 Unique Count:     19,832,571 Dup Offset:        5,167,429 Dup Rate:             20.67%
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

> These numbers are *not* meant to be a competition. They are simply a point of reference for myself when testing improvements.
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

> | uniq  | N/A        | N/A             | N/A               | 24.9s         | 1.6MB           | | sort  | -u         | 380.2s          | 8.33GB            | 58.7s         | 8.15GB          | | uq    | N/A        | 22.6s           | 2.34GB            | 21.0s         | 2.34GB          | | huniq | N/A        | 11.9s           | 298.5MB           | 11.6s         | 300.7MB         | | runiq | -f quick  …
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

> File Size:     7,654,658,706 (~7.7 GB) Total Count:     100,000,000 Unique Count:     44,305,712 Dup Offset:       55,694,288 Dup Rate:             55.69%
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

> | uniq  | N/A        | N/A             | N/A               | 105.8s        | 1.6MB           | | sort  | -u         | 2529.9s         | 12.70GB           | 373.0s        | 12.42GB         | | uq    | N/A        | 76.4s           | 5.03GB            | 57.9s         | 5.03GB          | | huniq | N/A        | 31.2s           | 586.3MB           | 28.4s         | 587.4MB         | | runiq | -f quick  …
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

> | runiq | -f sorted  | N/A             | N/A               | 24.9s         | 1.3MB           |
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

> All of these numbers are with the tool output being written to `/dev/null`.
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

> Perfect accuracy is no longer guaranteed; there can be rare cases of false positives.
>
> — [github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660e…](https://github.com/whitfin/runiq/blob/d9122b48f801da3bc914c9fd0b763a9ac660ec40/README.md)

</details>
