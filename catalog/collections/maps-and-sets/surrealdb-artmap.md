# artmap (concurrent adaptive radix tree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Concurrent ordered map on an adaptive radix tree from SurrealDB; 2.5x BTreeMap's point reads and 33x a locked BTreeMap under 8 writers, but 3x slower range scans.

| | |
|---|---|
| **Beats** | std::collections::BTreeMap (behind parking_lot::RwLock for the concurrent runs), plus crossbeam-skiplist, concread, imbl, vart, DashMap, papaya and scc |
| **Claimed result** | Single-threaded, ArtMap vs BTreeMap: read 24.8 vs 62.4 ns; sequential insert 32.5 vs 31.1 ns; random insert 38.7 vs 65.7 ns; range scan of 100 items 718 vs 235 ns. 8 threads, 100k writes: ArtMap 2.00 ms vs RwLock<BTreeMap> 66.53 ms; 4 readers + 4 writers 2.07 ms vs 39.01 ms. Memory for 100,000 keys: 5.46 MB vs 2.71 MB |
| **Workload** | Point reads, sequential and random inserts and 100-item range scans on integer and slice keys; 100k operations from 8 writer threads, or 4 readers plus 4 writers; memory of 100,000 64-bit keys and values |
| **Metric** | time per operation, total time for 100k concurrent operations, memory |
| **Hardware** | AMD Ryzen Threadripper 9970X 32-core/64-thread @ 5.48 GHz, 128 GB DDR5, bare metal |
| **OS** | Linux 6.8 |
| **Measured** | 2026-09 |
| **Last commit** | 2026-10-02 |
| **Platforms** | Any Rust target with std |
| **Install** | cargo add artmap |
| **Links** | [repository](https://github.com/surrealdb/artmap) · [documentation](https://docs.rs/artmap) · [benchmark](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md) |

## Verdict

Single-threaded, ArtMap read in 24.8 ns against BTreeMap's 62.4 ns (2.5x) and inserted random keys in 38.7 ns against 65.7 ns, but sequential inserts tied (32.5 against 31.1 ns) and 100-item range scans were 3x slower (718 against 235 ns). Under 8 concurrent writers it took 2.00 ms against 66.53 ms for an RwLock-wrapped BTreeMap (33x), which is the comparison it is built for. It also used twice BTreeMap's memory (5.46 MB against 2.71 MB for 100,000 keys) (derived from page data).

**Why tier C:** First-party benchmarks with public Criterion code and bare-metal hardware and kernel stated, but no rustc version or key count for the latency table.

## Use it when

- Many threads read and write one ordered map, where a lock around BTreeMap serializes them
- Point lookups dominate and keys share prefixes

## Skip it when

- Single-threaded range scans or sequential bulk loads dominate; BTreeMap was faster or equal
- Memory is tight: ArtMap used about twice BTreeMap's footprint

## How it is fast

An adaptive radix tree indexes keys byte by byte with nodes sized to their fan-out, so lookups touch few cache lines without comparisons on whole keys. Optimistic lock coupling lets readers proceed without writing shared memory while writers latch only the nodes they change; memory is reclaimed with epochs, or all at once in the arena variants.

## What it costs

- Higher memory per entry than BTreeMap
- Epoch-based reclamation delays frees; arena variants free nothing until dropped

## Problems with the evidence

- First-party benchmarks on a 64-thread workstation
- The latency table does not state the key count or distribution in the README

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> Benchmarked on bare metal (**AMD Ryzen Threadripper 9970X 32-Core / 64-Thread Processor @ 5.48 GHz, 128 GB DDR5 RAM**, Linux 6.8):
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> | **`artmap::ArtMap`** | **24.8
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> ns**<br><sup>(40.4M/s)</sup> | **25.1
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> ns**<br><sup>(39.9M/s)</sup> | **32.5
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> **38.7
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> ns**<br><sup>(25.9M/s)</sup> | **718
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> | `std::collections::BTreeMap` | 62.4
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> ns<br><sup>(16.0M/s)</sup> | — | 31.1
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> ns<br><sup>(32.1M/s)</sup> | 65.7
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> **235
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> | **`artmap::ArtMap`** | **2.00
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> ms**<br><sup>(50.1M/s)</sup> | **2.07
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> | `parking_lot::RwLock<BTreeMap>` | 66.53
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> ms<br><sup>(1.5M/s)</sup> | 39.01
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> | **`artmap::ArtMap`** | **5.46
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> | `std::collections::BTreeMap` | 2.71
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

> Benchmarked with 100,000 keys (64-bit integer keys and 64-bit values)
>
> — [github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374e…](https://github.com/surrealdb/artmap/blob/c3a53e22df7021091053816bfc7fb1374ee392e5/README.md)

</details>
