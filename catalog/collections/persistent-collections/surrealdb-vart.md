# vart

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Persistent collections](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> SurrealDB's versioned adaptive radix trie: point reads about 2x faster than BTreeMap and 1.6x faster than imbl::OrdMap, but slower inserts and range scans.

| | |
|---|---|
| **Beats** | imbl::OrdMap (persistent B-tree) and std::collections::BTreeMap |
| **Claimed result** | Point reads 27.3 ns (slice key) and 28.9 ns vs imbl::OrdMap 46.5 ns and BTreeMap 58.6 ns ('58% faster' and '2× faster'); snapshot clone 8.12 ns, equal to imbl, vs a 568.2 µs BTreeMap deep clone. Inserts slower: sequential 83.2 ns vs 52.8 (imbl) and 31.5 (BTreeMap), random 114.6 vs 71.6 and 64.7 ns; 100-item range scan 819 ns vs 341 and 183 ns |
| **Workload** | Point lookups, sequential and random inserts, 100-item range scans and snapshot clones on an in-memory ordered map |
| **Metric** | time per operation |
| **Hardware** | AMD Ryzen Threadripper 9970X (32 cores) at 5.48 GHz, 128 GB DDR5 |
| **OS** | Linux 6.8 |
| **Measured** | 2026-09 |
| **Last commit** | 2026-09-28 |
| **Platforms** | portable; 100% safe Rust (forbid(unsafe_code)) |
| **Install** | cargo add vart |
| **Links** | [repository](https://github.com/surrealdb/vart) · [documentation](https://docs.rs/vart) · [benchmark](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md) |

## Verdict

Point reads hold up: 27-29 ns against 46.5 ns for imbl::OrdMap and 58.6 ns for BTreeMap, and O(1) snapshots match imbl. But in the same table vart inserts more slowly than both (83 to 115 ns vs 32 to 72 ns) and scans a 100-item range 2.4x slower than imbl and 4.5x slower than BTreeMap.

**Why tier C:** First-party Criterion comparison with the CPU, memory and kernel stated and the benchmark commands in the README, but no rustc version or build flags.

## Use it when

- Your workload is dominated by point reads on a versioned, snapshot-able index (MVCC, point-in-time queries)
- You need O(1) snapshots of an ordered map and BTreeMap's deep clone is too slow

## Skip it when

- You insert heavily or scan ranges: BTreeMap and imbl::OrdMap were faster at both in the README's own table
- You need neither snapshots nor versions: std HashMap (13.1 ns reads) or BTreeMap are simpler

## How it is fast

An adaptive radix tree resizes inner nodes between 4, 16, 48 and 256 children to keep lookups in cache and compress shared key prefixes; lookups take raw byte slices without building a key, and copy-on-write snapshots are an atomic reference-count bump.

## What it costs

- Allocates about one heap object per insert against ~0.14 for imbl and ~0.17 for BTreeMap (README table)
- Each key can carry several versions and timestamps, which ordinary maps do not need

## Problems with the evidence

- First-party; no rustc version or build flags are given
- The fast sequential-insert figure uses insert_unchecked, which mutates in place only when the tree is uniquely owned

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Benchmarked on bare metal (**AMD Ryzen Threadripper 9970X 32-Core / 64-Thread Processor @ 5.48 GHz, 128 GB DDR5 RAM**, Linux 6.8):
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

> - **Fastest Persistent Point Lookups**: Point reads in `vart` (**27.3 ns** slice, **28.9 ns** standard key) are **58% faster than `imbl::OrdMap`** (46.5 ns) and **2× faster than standard `BTreeMap`** (58.6 ns).
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

> - **Instantaneous Snapshot Creation**: $O(1)$ snapshot creation via atomic reference counting (`tree.clone()`) takes **8.12 ns**, matching `imbl::OrdMap` and outperforming `BTreeMap` deep clones (568.2 µs) by **70,000×**.
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

> **83.2&nbsp;ns**<br><sup>(12.0M/s)</sup> | **114.6&nbsp;ns**<br><sup>(8.7M/s)</sup> | **819&nbsp;ns**<br><sup>(122.1M/s)</sup> |
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

> | `imbl::OrdMap` | 46.5&nbsp;ns<br><sup>(21.5M/s)</sup> | — | 52.8&nbsp;ns<br><sup>(19.0M/s)</sup> | 71.6&nbsp;ns<br><sup>(14.0M/s)</sup> | 341&nbsp;ns<br><sup>(293M/s)</sup> |
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

> **31.5&nbsp;ns**<br><sup>(31.7M/s)</sup>
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

> **64.7&nbsp;ns**<br><sup>(15.5M/s)</sup>
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

> **183&nbsp;ns**<br><sup>(546M/s)</sup>
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

> | `std::collections::HashMap`* | 13.1&nbsp;ns<br><sup>(76.1M/s)</sup> | — | 18.7&nbsp;ns<br><sup>(53.5M/s)</sup> | 21.1&nbsp;ns<br><sup>(47.4M/s)</sup> | N/A |
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

> | **`vart::Tree`** | <img width="16" align="absmiddle" src="/img/rocket.png" alt="🚀">&nbsp;**8.12&nbsp;ns** | **1.0** | 100% Safe Rust (`#![forbid(unsafe_code)]`) + Structural Sharing |
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

> | `imbl::OrdMap` | <img width="16" align="absmiddle" src="/img/rocket.png" alt="🚀">&nbsp;**8.12&nbsp;ns** | ~0.14 | Safe Rust + Chunked Copy-on-Write B-Tree |
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

> | `std::collections::BTreeMap` | 568.2&nbsp;µs | ~0.17 | Standard Library B-Tree (Deep Clone $O(N)$) |
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

> Sequential insert for `vart::Tree` utilizes in-place mutation via `insert_unchecked`.
>
> — [github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1…](https://github.com/surrealdb/vart/blob/f6237996982674c69a1929666bc7d03c5ce1ee2b/README.md)

</details>
