# pheap (pairing heap with decrease-key)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Priority queues](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Pairing heap with a built-in Dijkstra that beat hash-indexed priority-queue crates on insert/pop and pathfinding on road graphs, but is 8-10x slower when priorities change.

| | |
|---|---|
| **Beats** | The priority-queue and keyed_priority_queue crates (std BinaryHeap not measured), and pathfinding for Dijkstra and MST |
| **Claimed result** | 500_500 inserts and deletes: pheap 20.37 ms vs priority-queue 116.84 ms, keyed_priority_queue 111.30 ms, addressable-pairing-heap 56.6 ms, pairing-heap 24.18 ms. With priority updates: 1.399 s vs 0.171 s and 0.142 s (pheap slower). Dijkstra vs pathfinding: DIMACS-NY 88 vs 110 ms, DIMACS-FLA 377 vs 626 ms. MST on DIMACS-NY: solve 78 ms, solve + build 140 ms vs pathfinding 132 ms. Peak memory for 1 million elements: 30.5 MB vs 62 and 76 MB. |
| **Workload** | Batches of 1000 inserts with growing numbers of delete-min (and optionally priority updates) on i32 keys; single-source shortest paths and minimum spanning trees on DIMACS road graphs |
| **Metric** | mean time (criterion; average of ten runs for graphs), peak heap (massif) |
| **Hardware** | AMD Ryzen 7 3800X, 32 GB RAM |
| **OS** | Fedora 34 |
| **Measured** | 2021-06 |
| **Last commit** | 2021-06-28 |
| **Platforms** | Any Rust target |
| **Install** | cargo add pheap |
| **Links** | [repository](https://github.com/1crcbl/pheap-rs) · [documentation](https://docs.rs/pheap) · [benchmark](https://github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed6582202/README.md) |

## Verdict

On plain insert/delete-min, pheap took 20.37 ms against 116.84 ms for priority-queue and 111.30 ms for keyed_priority_queue, but those two maintain a hash index for key lookup that pheap skips, and std's BinaryHeap, the real default for this workload, was not measured. With priority updates pheap was about 8x to 10x slower (1.399 s vs 0.171 s and 0.142 s), because it finds keys by linear search. Its Dijkstra beat pathfinding on the DIMACS road graphs (88 vs 110 ms to 377 vs 626 ms), and its MST lost once graph building is counted. One machine, June 2021, untouched since.

**Why tier C:** Criterion benchmark code and dataset scripts in the repository with CPU and OS stated; no rustc version, first-party.

## Use it when

- Single-source shortest paths on large sparse graphs where building pheap's graph type is acceptable

## Skip it when

- Plain priority queues without decrease-key, where std's BinaryHeap is the baseline it never measured
- Workloads with many priority updates, where it was 8-10x slower

## How it is fast

A pairing heap makes insert O(1) and delete-min amortized O(log n) with no hash map alongside, so plain insert/pop does less work and uses half the memory of the hash-indexed queues; its Dijkstra works on its own graph type.

## What it costs

- decrease_prio searches for the key in O(n)
- Unmaintained since 2021

## Problems with the evidence

- std BinaryHeap not compared
- priority-queue and keyed_priority_queue pay for a key index pheap lacks
- Single machine and run set from June 2021; dependencies have moved on

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> > OS: Fedora 34 64-bit
>
> — [github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed65…](https://github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed6582202/README.md)

> > CPU: AMD® Ryzen 7 3800x 8-core processor
>
> — [github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed65…](https://github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed6582202/README.md)

> This means each implementation has to execute 500_500 insertions and 500_500 deletions.
>
> — [github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed65…](https://github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed6582202/README.md)

> |  | Pairing heap<br>(this crate)  | Addressable pairing heap | Pairing heap <br>(Apasel422) | Priority queue | Keyed priority queue
>
> — [github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed65…](https://github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed6582202/README.md)

> |Average time<br>(milliseconds)|20.37|56.6|24.18|116.84|111.30|
>
> — [github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed65…](https://github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed6582202/README.md)

> |Average time<br>(seconds)|1.399|No implementation|No implementation|0.171|0.142|
>
> — [github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed65…](https://github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed6582202/README.md)

> For this experiment, the pairing heap fairs worse than other two libraries. This is due to the fact that pairing heap data structures must search for keys, which in worse cases takes ```O(n)``` time,
>
> — [github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed65…](https://github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed6582202/README.md)

> |Peak heap<br>memory consumption<br> (MB)|30.5|72.0|segfault|62|76|
>
> — [github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed65…](https://github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed6582202/README.md)

> |DIMACS-NY| 264_346 | 733_846 | 88 |110|
>
> — [github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed65…](https://github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed6582202/README.md)

> |DIMACS-FLA| 1_070_376 | 2_712_798 | 377 |626|
>
> — [github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed65…](https://github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed6582202/README.md)

> |DIMACS-NY| 264_346 | 733_846 | 78 |140 | 132|
>
> — [github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed65…](https://github.com/1crcbl/pheap-rs/blob/10bd276911b0d94fe8bbe6590daf90fed6582202/README.md)

</details>
