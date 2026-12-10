# Ruvio (RESP key-value server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Ships with Rust · `Rust` · `AGPL-3.0-only (server); clients MIT` · 🟢 active

> Rust key-value server that speaks a RESP2 subset with sharded owners and a WAL; about 1.2x Redis 8.10.2 throughput per core and 0.7-0.9x its memory in its own benchmarks.

| | |
|---|---|
| **Beats** | Redis 8.10.2 built from source (jemalloc 5.3.0), one process per core or an eight-node Redis Cluster |
| **Claimed result** | One shard vs one Redis 8.10.2, redis-benchmark 50 clients, pipeline 16, 64-byte values: geometric mean 1.22× over 60 commands, 59 at or above 0.97×, lowest 0.96×; GET 1.20M/s vs 1.12M/s (1.08×), SET 1.21M/s vs 917k/s (1.32×), MSET 1.74×, DUMP 2.15×; HGETALL and LRANGE 0 9 0.97×. Total RSS 0.71–0.86× of Redis on 12 data shapes. Eight shards vs an eight-node Redis Cluster: geometric mean 1.13× over 59 commands; 1.23× at pipeline 64 (GET 1.75×, SET 2.21×). |
| **Workload** | 60 Redis commands (strings, lists, hashes, sets, sorted sets, bitmaps, HyperLogLog, geo, key management) driven by redis-benchmark 8.10.2 over loopback, five alternating rounds, median requests/s; memory after loading 12 data structures. A second run puts eight Ruvio shards against an eight-master Redis Cluster on the same eight cores, three rounds. |
| **Metric** | requests per second (median of rounds) and total RSS |
| **Hardware** | Azure VM, AMD EPYC 7763 (virtualized), 8 vCPU = 4 cores x 2 threads, 31 GiB; eight-shard run on Azure F16as_v6, AMD EPYC 9V74, 16 vCPU, 64 GiB |
| **OS** | Ubuntu 24.04, kernel 6.17.0-azure |
| **Toolchain** | cargo build --profile release-fast (lto off, codegen-units 16); rust-toolchain.toml pins Rust 1.97.0 |
| **Measured** | 2026-10-11 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Linux and macOS; Docker image, release binaries and an AUR package |
| **Install** | docker run -p 6379:6379 salihcantekin/ruvio, a release binary, or build from the repository (the server is not published as a crate) |
| **Links** | [repository](https://github.com/salihcantekin/ruvio) · [documentation](https://ruviodb.com/) · [benchmark](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md) |

## Verdict

In the project's pinned single-core run on a 4-core Azure EPYC VM, Ruvio beat Redis 8.10.2 by a geometric mean of 1.22x over 60 commands with redis-benchmark at pipeline 16, lowest row 0.96x, and used 0.71-0.86x of Redis's total RSS on 12 data shapes. On a 16-core VM, eight Ruvio shards in one process beat an eight-node Redis Cluster by a geometric mean of 1.13x. The margins are modest and only cover the RESP2 subset Ruvio implements; Valkey, Dragonfly and Garnet were not measured.

**Why tier A:** First-party, but the comparison scripts, raw per-sample JSON records, the Redis build, CPU pinning, VM types and kernel are all published, with the Ruvio commit and toolchain pinned (rust-toolchain.toml 1.97.0, release-fast profile). Server and load generator share one VM.

## Use it when

- You want a Redis-protocol cache or lock service and the commands you use are on Ruvio's listed RESP2 subset
- You want built-in conditional writes, change feeds or delayed work without Lua scripts

## Skip it when

- You need modules, RESP3, the full Redis surface or Sentinel
- You need a multi-node cluster bus with automatic rebalancing and failover across nodes
- Your workload is PUBLISH-heavy across shards: per-shard mode forwards every PUBLISH to the other shards and waits, and it was the one large regression in the first eight-shard run (it later measured 1.36x in the final run)

## How it is fast

Each shard is owned by one thread and applies commands without taking a lock; the GET, SET and INCR command paths avoid a second allocation, and in per-shard mode a plain single-slot command takes a lean dispatch path instead of the generic gate. Against an eight-node Redis Cluster, the eight shards run in one process.

## What it costs

- AGPL-3.0 server license
- Implements a RESP2 subset rather than the full Redis command set

## Problems with the evidence

- First-party benchmarks; no independent rerun found
- Ruvio and the load generator share one VM, so absolute numbers describe that host
- Single-core comparison against Redis; Valkey, Dragonfly and Garnet were not measured
- Margins are small: most commands are within 1.0x to 1.3x of Redis

## Evidence

<details>
<summary>25 quotes from the sources, checked 2026-12-09</summary>

> Geometric mean of the 60 rows: 1.22×; 59 rows at or above 0.97×; lowest 0.96×.
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> | GET (baseline, for scale) | 1.20M/s | 1.12M/s | 1.08× | not a new command |
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> | SET (baseline, for scale) | 1.21M/s | 917k/s | 1.32× | not a new command |
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> | MSET (3 keys) | 1.06M/s | 610k/s | 1.74× |  |
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> | DUMP (64 B string) | 898k/s | 418k/s | 2.15× | formats differ: Ruvio's is not RDB |
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> | HGETALL (10-field hash) | 524k/s | 540k/s | 0.97× |  |
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> | LRANGE 0 9 (20-item list) | 721k/s | 743k/s | 0.97× |  |
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> Ruvio is lower in all 12 rows (0.71–0.86×).
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> Host: Azure VM, AMD EPYC 7763 (virtualized), 8 vCPU = 4 cores x 2 threads, 31 GiB, Ubuntu 24.04, kernel 6.17.0-azure
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> Ruvio commit `5520164`; Redis 8.10.2 built from source (jemalloc 5.3.0); redis-benchmark is the 8.10.2 binary from the same build.
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> `redis-benchmark` 8.10.2, 50 clients, pipeline 16, 64-byte values, five rounds with alternating order, median requests/s. Ruvio and Redis each run alone on cpu 0 (core 0, its hyper-thread idle), the load generator on cpus 2 and 4 (two other cores), one shard, `memory` durability.
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> Server and load generator share the VM, so absolute numbers describe this host; compare the two servers with each other only.
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> cargo build --profile release-fast --bin ruvio
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-11-azure-command-comparison.md)

> Against the eight-node Redis Cluster the geometric mean over the 59 rows without `PUBLISH` is 1.13× (median 1.05×, 55 rows at or above 0.97×, none below 0.90×)
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-16-azure-8-shards.md)

> Host: Azure F16as_v6, AMD EPYC 9V74 (virtualized), 16 vCPU = 16 cores without SMT, 64 GiB, Ubuntu 24.04, kernel 6.17.0-azure.
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-16-azure-8-shards.md)

> `PUBLISH` is the one regression: 0.29M/s total against 2.21M/s for the cluster and 1.15M/s for one Redis.
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-16-azure-8-shards.md)

> 1.23× at pipeline 64 (`GET` 1.75×, `SET` 2.21×, 29M and 30M req/s)
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/README.md)

> | Hot path | Shared engine, I/O threads | Single-node throughput | Separate string and object stores | One owner per shard, no lock on apply |
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/README.md)

> | Wire | RESP2/3, full surface | Redis and Memcached | Redis-compatible | RESP2 subset, listed in CI |
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/README.md)

> There is no Garnet measurement.
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/README.md)

> channel = "1.97.0"
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/rust-toolchain.toml)

> [profile.release-fast] inherits = "release" lto = false codegen-units = 16
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/Cargo.toml)

> The command path for `SET`, `GET`, and `INCR` does not allocate a second
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/PERFORMANCE.md)

> `PUBLISH` 2.98M/s against 2.19M/s (1.36×).
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-16-azure-8-shards.md)

> Letting a plain command on one slot take the lean path in per-shard mode gave +11% geometric mean over the 59 rows
>
> — [github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce…](https://github.com/salihcantekin/ruvio/blob/31730c9ab399c3911eadbedc381c2ce69b2b1309/docs/evidence/2026-10-16-azure-8-shards.md)

</details>
