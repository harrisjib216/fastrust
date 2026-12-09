# chashmap (bucket-locked concurrent HashMap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Concurrent maps](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Concurrent HashMap with a reader-writer lock per bucket: about 6x to 7x the throughput of RwLock<HashMap> under write-heavy contention, but well behind DashMap.

| | |
|---|---|
| **Beats** | RwLock<std::collections::HashMap> with the std hasher |
| **Claimed result** | README: excellent performance characteristics, no numbers. Independent conc-map-bench, std hasher, ops per second: exchange at 8 threads 9845414 vs 1331625 for RwLock<StdHashMap>; rapid grow at 8 threads 8031795 vs 1293235; read heavy at 32 threads 17886350 vs 4734568, but at 1 thread 7184150 vs 9042652 and at 8 threads 10541074 vs 11750415. DashMap at 32 threads: 74540278 read heavy, 56353556 exchange, 50658797 rapid grow. About 7.4x, 6.2x and 3.8x faster, then 0.8x and 0.9x, with DashMap 4.2x, 4.8x and 3.9x ahead of chashmap (ratios derived from page data). |
| **Workload** | bustle port of the libcuckoo benchmark: read heavy (98% reads, 1% inserts, 1% removes), exchange (10% reads, 40% inserts, 40% removes, 10% updates) and rapid grow (5% reads, 80% inserts, 5% removes, 10% updates), 1 to 47 threads, u64 keys, std SipHash hasher. |
| **Metric** | throughput (operations per second) |
| **Hardware** | AMD Threadripper 3950X (16 cores, 32 threads) per the README |
| **OS** | Ubuntu 20.04 |
| **Toolchain** | Rust nightly (unpinned), release build |
| **Measured** | 2022-03 |
| **Last commit** | 2026-11-03 |
| **Platforms** | Any target with std (parking_lot) |
| **Install** | cargo add chashmap |
| **Links** | [repository](https://gitlab.redox-os.org/redox-os/chashmap) · [documentation](https://docs.rs/chashmap) · [benchmark](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/README.md) |

## Verdict

The README claims excellent performance with no numbers. In an independent conc-map-bench run it beat RwLock<HashMap> under write-heavy contention, about 7.4x on the exchange mix and 6.2x on rapid growth at 8 threads, and 3.8x on the read-heavy mix at 32 threads. But it was slower than the plain RwLock map single-threaded on reads and up to 8 threads on the read-heavy mix, and DashMap was 3.9x to 4.8x faster than it at 32 threads.

**Why tier B:** Independent of chashmap's authors: the robclu fork of conc-map-bench (bustle harness) publishes code, raw CSV results, the CPU and the OS; the rustc nightly date is not pinned.

## Use it when

- Existing code uses chashmap and needs a write-heavy shared map without a global lock
- You want an API that mirrors std::collections::HashMap with guard-based in-place mutation

## Skip it when

- Choosing a concurrent map for new code: DashMap was 2.6x to 4.8x faster across the three workloads at 16 and 32 threads in the same run, and scc and papaya are other maintained options
- The map is read-mostly with few threads: RwLock<HashMap> was faster single-threaded and up to 8 threads on the read-heavy mix
- You need lock-free progress: every operation takes a bucket lock, and resizing takes a global one

## How it is fast

Every bucket of an open-addressing (linear probing) table has its own parking_lot RwLock, so threads touching different keys rarely contend, while an RwLock around a whole HashMap serializes every writer. A table-wide lock is taken only to resize, and the table grows adaptively so that happens a few times early on.

## What it costs

- One lock per bucket costs memory per slot
- Global lock during resize stalls all threads

## Problems with the evidence

- The run measured chashmap 2.2.2; 2.2.3 and 2.2.4 (November 2026) updated parking_lot and the guard types after years without releases
- The fork only ran RwLock<StdHashMap> up to 8 threads on the exchange and rapid-grow workloads, so those comparisons stop there
- Bustle prefills the map and draws keys at random; skewed or hot-key workloads were not measured
- chashmap depends on owning_ref, which has a RustSec soundness advisory (RUSTSEC-2022-0040)

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> This crate implements concurrent hash maps, based on bucket-level multi-reader locks. It has excellent performance characteristics¹ and supports resizing, in-place mutation and more.
>
> — [gitlab.redox-os.org/redox-os/chashmap/-/raw/12f7022e9bd9c98175b4fa1…](https://gitlab.redox-os.org/redox-os/chashmap/-/raw/12f7022e9bd9c98175b4fa129393d3af2bec22b5/README.md)

> a global lock is obtained while rehashing the table.
>
> — [gitlab.redox-os.org/redox-os/chashmap/-/raw/12f7022e9bd9c98175b4fa1…](https://gitlab.redox-os.org/redox-os/chashmap/-/raw/12f7022e9bd9c98175b4fa129393d3af2bec22b5/README.md)

> ├── chashmap v2.2.2
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/README.md)

> CPU: AMD Threadripper 3950x
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/README.md)

> OS: Ubuntu 20.4
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/README.md)

> CHashMap,8388608,8,852032011,9845414.12963415,812
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/Exchange.std.csv)

> RwLock<StdHashMap>,8388608,8,6299524461,1331625.593635424,6007
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/Exchange.std.csv)

> DashMap,8388608,32,148856764,56353556.09369554,567
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/Exchange.std.csv)

> CHashMap,16777216,8,2088850005,8031795.466328853,996
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/RapidGrow.std.csv)

> RwLock<StdHashMap>,16777216,8,12973051844,1293235.8709226476,6186
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/RapidGrow.std.csv)

> DashMap,16777216,32,331180701,50658797.295075476,631
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/RapidGrow.std.csv)

> CHashMap,16777216,1,2335309502,7184150.959704355,139
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/ReadHeavy.std.csv)

> RwLock<StdHashMap>,16777216,1,1855342397,9042652.195696037,110
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/ReadHeavy.std.csv)

> CHashMap,16777216,8,1591603932,10541074.73768166,758
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/ReadHeavy.std.csv)

> RwLock<StdHashMap>,16777216,8,1427797624,11750415.96791451,680
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/ReadHeavy.std.csv)

> CHashMap,16777216,32,937989907,17886350.241932828,1789
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/ReadHeavy.std.csv)

> RwLock<StdHashMap>,16777216,32,3543557735,4734568.265754529,6758
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/ReadHeavy.std.csv)

> DashMap,16777216,32,225075844,74540278.0762204,429
>
> — [github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd…](https://github.com/robclu/conc-map-bench/blob/5b06f3ebe88dd59b7cd6cb85d26fd05fd68f62ec/results/ReadHeavy.std.csv)

</details>
