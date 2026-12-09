# xskiplist (unrolled skip-list maps, sets and lists, against BTreeMap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Unrolled skip-list collections with BTreeMap-style APIs: faster scans and O(log n) split/join, but 1.7-2.4x slower point lookups than BTreeMap.

| | |
|---|---|
| **Beats** | std::collections::BTreeMap/BTreeSet (and the skiplist 2.0.1 and crossbeam-skiplist 0.1 crates) |
| **Claimed result** | 100k entries, ns: map iterate 49,607.8 vs BTreeMap 72,782.4; split and join 100.8 vs 620,150.3; lookup 24.3 vs 14.1 (slower); insert and remove 83.6 vs 43.5 (slower). Concurrent writes at 1/4/14 threads 157.5 / 205.0 / 401.3 vs crossbeam 298.2 / 527.2 / 1,301.9 |
| **Workload** | Prebuilt maps, sets and lists of 1k and 100k u64 keys; single-threaded point, scan, split/append, from_iter and retain operations, plus 1-14-thread read/write mixes for the concurrent map |
| **Metric** | nanoseconds per operation |
| **Hardware** | Apple M4 Pro (14 cores), high-power mode |
| **OS** | macOS |
| **Last commit** | 2026-11-08 |
| **Platforms** | Any Rust target |
| **Install** | cargo add xskiplist |
| **Links** | [repository](https://github.com/normano/xskiplist) · [documentation](https://docs.rs/xskiplist) · [benchmark](https://github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb87eac092/docs/BENCHMARKS.md) |

## Verdict

The README states both sides. On 100k-entry maps, xskiplist iterates in 49,607.8 ns against BTreeMap's 72,782.4 (1.5x) and splits and re-joins in 100.8 ns against 620,150.3 ns, but point lookups (24.3 vs 14.1 ns) and insert-remove (83.6 vs 43.5 ns) are 1.7-1.9x slower than BTreeMap. It beats the older skiplist crate everywhere, and its concurrent map beats crossbeam-skiplist on writes by up to 3.2x at 14 threads (401.3 vs 1,301.9 ns). The speed claim is narrow: whole-structure, scan and split/join work, not point operations.

**Why tier C:** First-party; the bench harness (benches/prelim.rs, benches/concurrent.rs) and per-cell results for 1k and 100k elements are in the repository with the machine named, but each cell is one 10 s pass and no rustc version is given.

## Use it when

- Workloads dominated by range scans, full iteration, or splitting and concatenating ordered maps
- You need rank or index queries on a sorted list
- A concurrent sorted map with heavy writes, instead of crossbeam-skiplist

## Skip it when

- Point lookups and inserts dominate: BTreeMap is faster

## How it is fast

Each skip-list node stores up to 32 elements contiguously, so iteration reads cache lines instead of chasing a pointer per element, and splitting or joining only relinks the O(log n) tower pointers at the cut.

## What it costs

- Slower point operations than BTreeMap
- MPL-2.0 licence

## Problems with the evidence

- First-party; one Apple M4 Pro, one 10 s pass per cell
- No toolchain stated

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> * Iterating a `SkipMap` of 100k entries is 1.5x faster than `BTreeMap`. * Splitting a `SkipMap` of 100k entries and joining the halves again costs 100 ns. `BTreeMap` takes 620 µs.
>
> — [github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb8…](https://github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb87eac092/README.md)

> * Point lookups and updates on a map of 100k entries take 1.7x to 2.4x longer than on `BTreeMap`. Scans, splits and whole-structure operations are faster.
>
> — [github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb8…](https://github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb87eac092/README.md)

> | map lookup | **24.3** | 70.4 | +190% | 14.1 | -42% | | map insert and remove | **83.6** | 187.4 | +124% | 43.5 | -48% | | map iterate, whole structure | **49,607.8** | 2,116,333.9 | +4,166% | 72,782.4 | +47% | | map split and join | **100.8** | 252.7 | +151% | 620,150.3 | +615,128% |
>
> — [github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb8…](https://github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb87eac092/README.md)

> | writes only | **157.5** / **205.0** / **401.3** | - | 298.2 / 527.2 / 1,301.9 | +89% / +157% / +224% | - |
>
> — [github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb8…](https://github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb87eac092/README.md)

> All runs are one pass of 10 s per cell, in high-power mode on an Apple M4 Pro.
>
> — [github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb8…](https://github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb87eac092/docs/BENCHMARKS.md)

> impl MapApi for std::collections::BTreeMap<u64, u64> {
>
> — [github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb8…](https://github.com/normano/xskiplist/blob/8204a8bf10eb2b5f2f776e5029e5fbeb87eac092/benches/prelim.rs)

</details>
