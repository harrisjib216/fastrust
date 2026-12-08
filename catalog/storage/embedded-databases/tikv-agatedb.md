# AgateDB (Rust port of Badger for TiKV)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Embedded databases](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Experimental Rust port of Badger for TiKV; its own CI shows it 5x to 6x slower than RocksDB at writing small values, faster only at large-value reads.

| | |
|---|---|
| **Beats** | RocksDB through rust-rocksdb (default options, no compression, synced WAL writes) |
| **Claimed result** | Last CI run (ns/iter, agate vs rocks): sequential populate small values 1,003,570,267 vs 186,171,419 (5.39x slower); random populate small 1,096,996,202 vs 170,331,214 (6.44x slower); random read small 94,596,904 vs 107,088,555 (1.13x faster); iterate small 22,274,120 vs 7,775,197 (2.86x slower); random populate large 6,486,653,757 vs 4,087,499,503 (1.59x slower); random read large 126,071,115 vs 342,849,438 (2.72x faster); iterate large 62,002,655 vs 167,112,900 (2.70x faster) (ratios derived from page data). |
| **Workload** | 160,000 keys written by threads in chunks of 10,000 and batches of 100 per transaction or write batch with synced writes, then random reads and a full iteration; 32-byte (small) and 4,096-byte (large) values. Criterion iter_custom. |
| **Metric** | time |
| **Hardware** | GitHub Actions ubuntu-latest runner (shared VM, CPU not recorded) |
| **OS** | Ubuntu (GitHub Actions ubuntu-latest image) |
| **Toolchain** | Rust nightly on the run date, cargo +nightly bench --all-features |
| **Measured** | 2024-04-16 |
| **Last commit** | 2024-04-16 |
| **Platforms** | Any Rust target with a file system (CI on Linux) |
| **Install** | agatedb = { git = "https://github.com/tikv/agatedb" } (the crates.io release is a 2020 placeholder, 0.1.0) |
| **Links** | [repository](https://github.com/tikv/agatedb) · [benchmark](https://tikv.github.io/agatedb/dev/bench/) |

## Verdict

AgateDB calls itself fast and publishes a continuous comparison with RocksDB. In the last run (April 2024) it was 5.4x to 6.4x slower than RocksDB at loading 32-byte values, 1.5x to 1.6x slower with 4 KB values, and 2.9x slower iterating small values; it won only random reads (1.13x small, 2.7x large) and iteration of large values (2.7x).

**Why tier A:** Benchmark source is in the repository and ran in CI on every push with the runner and nightly toolchain stated in the workflow; first-party.

## Use it when

- Studying or prototyping a WiscKey-style engine in Rust with values of several KB, where its reads beat RocksDB

## Skip it when

- Write-heavy or small-value workloads: RocksDB was 5x to 6x faster at loading 32-byte values
- Production use: the README calls it early, heavy development and nothing has been committed since April 2024

## How it is fast

It follows Badger's WiscKey design: values above a threshold go to a separate value log, so the LSM tree holds only keys and pointers and compaction moves less data. That makes reads and scans of large values cheaper, while small values pay for transaction and log overhead.

## What it costs

- Separate value log needs garbage collection, as in Badger
- Badger-style managed transactions rather than RocksDB's richer feature set

## Problems with the evidence

- First-party benchmark on a shared CI VM; the large-value RocksDB random read had a spread of plus or minus 126,934,460 ns on a 342,849,438 ns mean
- RocksDB ran with near-default options and no compression, not tuned for the workload
- The last benchmark run is from April 2024; the project has had no commits since

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> AgateDB is an embeddable, persistent and fast key-value (KV) database written in pure Rust.
>
> — [github.com/tikv/agatedb/blob/49dc9b5d6038b5245042a10fa809d24243be7d…](https://github.com/tikv/agatedb/blob/49dc9b5d6038b5245042a10fa809d24243be7d2e/README.md)

> AgateDB is still under early heavy development
>
> — [github.com/tikv/agatedb/blob/49dc9b5d6038b5245042a10fa809d24243be7d…](https://github.com/tikv/agatedb/blob/49dc9b5d6038b5245042a10fa809d24243be7d2e/README.md)

> "id": "49dc9b5d6038b5245042a10fa809d24243be7d2e"
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "agate sequentially populate small value", "value": 1003570267,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "rocks sequentially populate small value", "value": 186171419,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "agate randomly populate small value", "value": 1096996202,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "rocks randomly populate small value", "value": 170331214,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "agate randread small value", "value": 94596904,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "rocks randread small value", "value": 107088555,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "agate iterate small value", "value": 22274120,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "rocks iterate small value", "value": 7775197,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "agate randomly populate large value", "value": 6486653757,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "rocks randomly populate large value", "value": 4087499503,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "agate randread large value", "value": 126071115,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "rocks randread large value", "value": 342849438, "range": "± 126934460",
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "agate iterate large value", "value": 62002655,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> "name": "rocks iterate large value", "value": 167112900,
>
> — [github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d0…](https://github.com/tikv/agatedb/blob/a571a9f1f703379ef91ee50a30b3684c1fc4d04a/dev/bench/data.js)

> const KEY_NUMS: u64 = 160_000;
>
> — [github.com/tikv/agatedb/blob/49dc9b5d6038b5245042a10fa809d24243be7d…](https://github.com/tikv/agatedb/blob/49dc9b5d6038b5245042a10fa809d24243be7d2e/benches/benches_agate_rocks.rs)

> run: cargo +nightly bench --all-features --workspace --bench benches_agate_rocks -- --output-format bencher | tee output.txt
>
> — [github.com/tikv/agatedb/blob/49dc9b5d6038b5245042a10fa809d24243be7d…](https://github.com/tikv/agatedb/blob/49dc9b5d6038b5245042a10fa809d24243be7d2e/.github/workflows/bench.yml)

> runs-on: ubuntu-latest
>
> — [github.com/tikv/agatedb/blob/49dc9b5d6038b5245042a10fa809d24243be7d…](https://github.com/tikv/agatedb/blob/49dc9b5d6038b5245042a10fa809d24243be7d2e/.github/workflows/bench.yml)

</details>
