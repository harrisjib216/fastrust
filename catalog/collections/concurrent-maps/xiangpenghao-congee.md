# Congee (concurrent adaptive radix tree, ART-OLC)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Concurrent maps](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Concurrent adaptive radix tree for 8-byte keys with optimistic lock coupling; ordered range scans, and point throughput that trails DashMap until very high thread counts in its own charts.

| | |
|---|---|
| **Beats** | Concurrent hash maps (DashMap, flurry, evmap) and RwLock<HashMap>/RwLock<BTreeMap>, via conc-map-bench |
| **Claimed result** | Faster than most hash tables for basic operations, range scans an order of magnitude faster; reaches 150Mop/s on 32 cores. |
| **Workload** | conc-map-bench read-heavy, exchange and rapid-grow mixes with u64 keys, 1 to 40 threads |
| **Metric** | throughput (Mop/s) |
| **Last commit** | 2025-09-26 |
| **Platforms** | x86_64 and other 64-bit targets (SIMD node search) |
| **Install** | cargo add congee |
| **Links** | [repository](https://github.com/XiangpengHao/congee) · [documentation](https://docs.rs/congee) · [benchmark](https://github.com/XiangpengHao/congee/blob/c64633e8cd108a2663b8a34b1c57e147a164d7c7/README.md) |

## Verdict

The README says basic operations are faster than most hash tables and range scans an order of magnitude faster, but the evidence is conc-map-bench charts with no numbers in text. Those charts show Congee far ahead of RwLock-wrapped maps, flurry and evmap, yet behind DashMap at every thread count up to 32 on the read-heavy and exchange workloads, passing it only at 40 threads. Keys are limited to 8 bytes.

**Why tier D:** Results only as chart images in the README; no hardware, toolchain or raw numbers given.

## Use it when

- Concurrent maps keyed by u64 that also need ordered range scans
- Database-style indexes where a hash map's lack of ordering is the problem

## Skip it when

- Point lookups and updates only: DashMap or papaya are simpler and at least as fast below very high thread counts
- Keys that are not 8 bytes

## How it is fast

An adaptive radix tree (node sizes 4/16/48/256 with SIMD search in Node16) synchronised by optimistic lock coupling: readers take no locks and validate version counters, writers lock only the nodes they change, and memory is reclaimed with epochs.

## What it costs

- Fixed 8-byte keys
- Epoch guards must be pinned for every operation

## Problems with the evidence

- Only chart images; no numbers, machine or compiler details
- The performance-tracking page linked from the README was not checked

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> due to this specialization, congee has great performance -- basic operations are faster than most hash tables, range scan is an order of magnitude faster.
>
> — [github.com/XiangpengHao/congee/blob/c64633e8cd108a2663b8a34b1c57e14…](https://github.com/XiangpengHao/congee/blob/c64633e8cd108a2663b8a34b1c57e147a164d7c7/README.md)

> - Concurrent, super scalable, it reaches 150Mop/s on 32 cores.
>
> — [github.com/XiangpengHao/congee/blob/c64633e8cd108a2663b8a34b1c57e14…](https://github.com/XiangpengHao/congee/blob/c64633e8cd108a2663b8a34b1c57e147a164d7c7/README.md)

> - Not for arbitrary key size. This library only supports 8 byte key.
>
> — [github.com/XiangpengHao/congee/blob/c64633e8cd108a2663b8a34b1c57e14…](https://github.com/XiangpengHao/congee/blob/c64633e8cd108a2663b8a34b1c57e147a164d7c7/README.md)

> Benchmarked with the [`conc-map-bench`](https://github.com/xacrimon/conc-map-bench)
>
> — [github.com/XiangpengHao/congee/blob/c64633e8cd108a2663b8a34b1c57e14…](https://github.com/XiangpengHao/congee/blob/c64633e8cd108a2663b8a34b1c57e147a164d7c7/README.md)

</details>
