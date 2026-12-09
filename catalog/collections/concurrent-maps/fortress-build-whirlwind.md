# whirlwind (async sharded HashMap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Concurrent maps](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Sharded HashMap with async (tokio RwLock) shard locks; scales far past a single RwLock<HashMap> and edges out DashMap in an async benchmark.

| | |
|---|---|
| **Beats** | std::sync::RwLock<HashMap> (and DashMap) in an async fork of conc-map-bench |
| **Claimed result** | Read-heavy, std hasher, 14 threads: Whirlwind 93,731,238 ops/s vs std::sync::RwLock<StdHashMap> 6,575,421 ops/s (about 14x, derived from page data) and DashMap 72,503,603 ops/s (about 1.3x, derived from page data); Exchange, 14 threads: 50,408,268 vs 4,586,314 (RwLock) and 46,476,288 (DashMap); 1 thread read-heavy: 16,393,348 vs 16,066,787 (RwLock) and 16,976,808 (DashMap) |
| **Workload** | conc-map-bench (bustle) made async: 33,554,432 operations per run on read-heavy, exchange and rapid-grow mixes, 1 to 14 threads, with the std hasher and ahash. |
| **Metric** | throughput (ops/s) |
| **Hardware** | Apple M3 Max (2023 16-inch MacBook Pro, 36GB RAM) |
| **OS** | macOS 15.0 |
| **Measured** | 2024-11 |
| **Last commit** | 2025-01-16 |
| **Platforms** | Any target Tokio supports |
| **Install** | cargo add whirlwind |
| **Links** | [repository](https://github.com/fortress-build/whirlwind) · [documentation](https://docs.rs/whirlwind) · [benchmark](https://github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e225e5299167db58/README.md) |

## Verdict

In the README's results at 14 threads, ShardMap does 93.7M ops/s on the read-heavy mix against 6.58M for RwLock<HashMap>, about 14x (derived from page data), and stays ahead on the exchange mix. Against DashMap the lead is much smaller (93.7M vs 72.5M read-heavy), and on one thread whirlwind is no faster than either.

**Why tier C:** First-party. The benchmark fork is public and the CSVs are committed, and the machine and OS are stated, but not the Rust version or build flags.

## Use it when

- Many Tokio tasks read and write one shared map
- You want map access to await rather than block when a shard is held

## Skip it when

- Code is synchronous or mostly single-threaded: one thread is no faster than RwLock<HashMap> and slower than DashMap
- You need iteration, entry APIs or other features of DashMap or scc

## How it is fast

Keys are hashed to one of many shards, each a hashbrown table behind its own tokio::sync::RwLock, so threads touching different shards don't contend; waiting for a busy shard yields to the async runtime instead of blocking a worker thread.

## What it costs

- Every access is an async call through a tokio RwLock, which costs more than a synchronous lock when uncontended
- Small API surface

## Problems with the evidence

- Benchmarked on a laptop (M3 Max), Rust version and flags not stated
- Version 0.1.1 from November 2024 with no commits since January 2025
- The other maps run inside an async harness they weren't designed for: DashMap and std RwLock block the worker thread

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> std::sync::RwLock<StdHashMap>,33554432,14,5103008833,6575421.109015353,2129
>
> — [github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e2…](https://github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e225e5299167db58/results/ReadHeavy.std.csv)

> Whirlwind,33554432,14,357985584,93731238.07130736,149
>
> — [github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e2…](https://github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e225e5299167db58/results/ReadHeavy.std.csv)

> DashMap,33554432,14,462796750,72503603.36367963,193
>
> — [github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e2…](https://github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e225e5299167db58/results/ReadHeavy.std.csv)

> std::sync::RwLock<StdHashMap>,33554432,1,2088434458,16066787.191460906,62
>
> — [github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e2…](https://github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e225e5299167db58/results/ReadHeavy.std.csv)

> Whirlwind,33554432,1,2046832125,16393348.33089939,61
>
> — [github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e2…](https://github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e225e5299167db58/results/ReadHeavy.std.csv)

> DashMap,33554432,1,1976486458,16976808.449248683,58
>
> — [github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e2…](https://github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e225e5299167db58/results/ReadHeavy.std.csv)

> std::sync::RwLock<StdHashMap>,33554432,14,7316207584,4586314.9199567605,3052
>
> — [github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e2…](https://github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e225e5299167db58/results/Exchange.std.csv)

> Whirlwind,33554432,14,665653333,50408268.59346621,277
>
> — [github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e2…](https://github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e225e5299167db58/results/Exchange.std.csv)

> DashMap,33554432,14,721968833,46476288.81785815,301
>
> — [github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e2…](https://github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e225e5299167db58/results/Exchange.std.csv)

> Machine: Apple M3 Max (2023 16-inch MacBook Pro, 36GB RAM)  OS: macOS 15.0
>
> — [github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e2…](https://github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e225e5299167db58/README.md)

> use tokio::sync::{RwLock, RwLockReadGuard, RwLockWriteGuard};
>
> — [github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e2…](https://github.com/fortress-build/whirlwind/blob/52bf3c859f2242a53828b0b9e225e5299167db58/src/shard.rs)

</details>
