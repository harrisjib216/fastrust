# scc (scalable concurrent HashMap)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Concurrent maps](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Concurrent HashMap with sync and async APIs; edges past DashMap only at high thread counts and runs at about half its speed on one thread.

| | |
|---|---|
| **Beats** | DashMap 6.0.0-rc.1; the run's RwLock<HashMap> cases are commented out, so the catalog default was not measured |
| **Claimed result** | 10 threads, ahash: read-heavy 89,499,656 vs 75,459,232 ops/s for DashMap (1.19x), exchange 70,411,817 vs 57,347,979 ops/s (1.23x); 1 thread: read-heavy 13,457,538 vs 28,964,064 ops/s (0.46x), exchange 10,172,192 vs 19,648,141 ops/s (0.52x). With the std hasher at 10 threads: exchange 49,622,028 vs 39,732,429 ops/s (1.25x), read-heavy 62,840,393 vs 63,931,936 ops/s (0.98x) (ratios derived from page data). |
| **Workload** | bustle harness (port of the libcuckoo benchmark) with u64 keys, 1 to 10 threads: read-heavy (98% reads, 1% insert, 1% remove) and exchange (10% read, 40% insert, 40% remove, 10% update), with std's SipHash and with ahash. |
| **Metric** | throughput (operations per second) |
| **Hardware** | Apple M1 Pro (2021 14-inch MacBook Pro) |
| **OS** | macOS 14.5 |
| **Toolchain** | rustc 1.71.1, lto = "fat", codegen-units = 1, panic = "abort"; scc 2.1.1, dashmap 6.0.0-rc.1 |
| **Measured** | 2024-06 |
| **Last commit** | 2026-01-05 |
| **Platforms** | All targets with std; SIMD lookup needs RUSTFLAGS='-C target_feature=+avx2' on x86-64 |
| **Install** | cargo add scc |
| **Links** | [repository](https://github.com/wvwwvwwv/scalable-concurrent-containers) · [documentation](https://docs.rs/scc) · [benchmark](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/README.md) |

## Verdict

In the only text numbers, run by DashMap's author on an Apple M1 Pro, scc's HashMap does about half DashMap's throughput on one thread and pulls ahead only at the top thread count, by 19% to 25%; on the read-heavy mix with the std hasher they tie. scc's author links newer Xeon results, but they are hosted off GitHub and are not in the repository.

**Why tier A:** Public conc-map-bench code with a pinned rustc, LTO and codegen-units flags, and the machine and OS stated; run by DashMap's author, not scc's.

## Use it when

- Many threads write to a shared map and DashMap's shard locks show contention.
- Async code that must wait on map access without blocking the executor thread, using the *_async methods.

## Skip it when

- Low thread counts: it ran at 0.46x to 0.52x of DashMap's throughput on one thread.
- You need a std-style Iterator: HashMap offers callback and entry-walking methods instead.
- You read far more than you write and want lock-free reads: scc's own HashIndex, not HashMap, is the read-optimized variant.

## How it is fast

Each bucket is a small fixed-size array of entries behind its own read-write lock, with no container-level or shard-level lock, so contention falls as the table grows. The bucket arrays form a lock-free stack managed by the sdd reclamation crate: a resize pushes a new array and entries move over incrementally on later accesses, so resizing never blocks readers or writers. Lookups scan a bucket with SIMD when built with avx2 on x86-64.

## What it costs

- Slower than DashMap when few threads touch the map.
- No Iterator implementation; whole-map walks go through retain, scan or entry-chaining methods.

## Problems with the evidence

- Run by DashMap's author with scc 2.1.1 in 2024; scc is now at 3.9 on crates.io.
- No RwLock<HashMap> or Mutex<HashMap> baseline: those cases are commented out of the run.
- Apple M-series CPUs lack the 256-bit SIMD scc is tuned for, so an x86-64 avx2 run may favour it more.
- The 10-thread point mixes 8 performance and 2 efficiency cores; the read-heavy std-hasher result was within 2% either way.
- The GitHub repository says it has moved to Codeberg and will no longer be maintained there; its last GitHub commit is from 2026-01-05, while crates.io has releases from 2026-11. scc's author keeps newer Xeon results on Codeberg.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-05</summary>

> SccMap,33554432,10,374911292,89499656.89483687,111
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/results/ReadHeavy.ahash.csv)

> DashMap,33554432,10,444669667,75459232.97709444,132
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/results/ReadHeavy.ahash.csv)

> SccMap,33554432,1,2493355833,13457538.453156678,74
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/results/ReadHeavy.ahash.csv)

> DashMap,33554432,1,1158484916,28964064.647346694,34
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/results/ReadHeavy.ahash.csv)

> SccMap,33554432,10,476545458,70411817.87950228,142
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/results/Exchange.ahash.csv)

> DashMap,33554432,10,585102250,57347979.77618442,174
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/results/Exchange.ahash.csv)

> SccMap,33554432,1,3298643041,10172192.499442985,98
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/results/Exchange.ahash.csv)

> DashMap,33554432,1,1707766167,19648141.91098798,50
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/results/Exchange.ahash.csv)

> SccMap,33554432,10,676200334,49622028.13700473,201
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/results/Exchange.std.csv)

> DashMap,33554432,10,844509959,39732429.016861364,251
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/results/Exchange.std.csv)

> SccMap,33554432,10,533962792,62840393.56809716,159
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/results/ReadHeavy.std.csv)

> DashMap,33554432,10,524846167,63931936.84121923,156
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/results/ReadHeavy.std.csv)

> Machine: Apple M1 Pro (2021 14-inch MacBook Pro)
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/README.md)

> OS: macOS 14.5
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/README.md)

> channel = "1.71.1"
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/rust-toolchain.toml)

> //case::<StdRwLockStdHashMapTable<u64, H>>("std::sync::RwLock<StdHashMap>", options, h);
>
> — [github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a…](https://github.com/xacrimon/conc-map-bench/blob/0713fa3ca4a21fd7325f7ef649a48d00c41a011f/src/bench.rs)

> Note that Apple M-series CPUs do not support the 256-bit SIMD instructions required for optimal performance.
>
> — [github.com/wvwwvwwv/scalable-concurrent-containers/blob/3d3d6b412dd…](https://github.com/wvwwvwwv/scalable-concurrent-containers/blob/3d3d6b412dd5eb569c778f0e35409fb80169b285/README.md)

> There are no container-level locks; therefore, the larger the container gets, the lower the chance of the bucket-level lock being contended.
>
> — [github.com/wvwwvwwv/scalable-concurrent-containers/blob/3d3d6b412dd…](https://github.com/wvwwvwwv/scalable-concurrent-containers/blob/3d3d6b412dd5eb569c778f0e35409fb80169b285/README.md)

</details>
