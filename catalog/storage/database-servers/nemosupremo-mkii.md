# mkii (experimental Redis-compatible server)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Experimental thread-per-core Redis clone; 35% slower than Redis 3.2.12 on one core, and ahead (about 3x at 8 threads, from bar charts) only against single-threaded Redis.

| | |
|---|---|
| **Beats** | Redis 3.2.12 (single-threaded), driven by memtier_benchmark from a second machine |
| **Claimed result** | Single core: mkii 35% slower than Redis v3.2.12. Read off the README bar charts (ops/sec, approximate), SET Redis about 13,200 at every thread count vs mkii about 9,700, 15,200, 25,500 and 36,900 at 1, 2, 4 and 8 threads, and GET Redis about 131,000 vs mkii about 97,000, 152,000, 255,000 and 405,000, so roughly 2.8x (SET) and 3.1x (GET) Redis at 8 threads and about 26% slower at 1 thread (derived from page data). |
| **Workload** | memtier_benchmark -s <server> -t 8 against GET and SET, server and client on separate Google Cloud n1-highcpu-8 machines, mkii run with 1, 2, 4 and 8 threads; Redis 3.2.12 shown at the same value for every thread count |
| **Metric** | throughput (ops/sec) |
| **Hardware** | 2 Google Cloud n1-highcpu-8 machines (one server, one load generator) |
| **Toolchain** | Rust nightly (README: requires nightly 1.39.0 for async/await); build flags not stated |
| **Measured** | 2019-09-11 |
| **Last commit** | 2019-09-12 |
| **Platforms** | Not stated; built on tokio 0.2.0-alpha.4 and a git fork of tokio-io-pool |
| **Install** | git clone https://github.com/nemosupremo/mkii && cargo run (not published on crates.io) |
| **Links** | [repository](https://github.com/nemosupremo/mkii) · [benchmark](https://github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae2424003c/README.md) |

## Verdict

By the README's own account mkii is 35% slower than Redis on one core; it only pulls ahead when given 2 to 8 threads against a single-threaded Redis 3.2.12, which the README itself likens to running several Redis instances on one machine, the obvious fair comparison that was not run. The multi-core gains are shown only as bar charts, and mkii implements just GET/SET-style string and bit commands with no persistence or transactions.

**Why tier D:** First-party; the only numbers in text are the 35% single-core figure, the multi-thread results are PNG bar charts, and the rustc build flags, memtier options beyond -t 8 and run counts are not given.

## Use it when

- You want a small example of a sharded thread-per-core key-value server in Rust to study

## Skip it when

- You need a Redis replacement: mkii has no persistence, no transactions, no tests and only a handful of string commands, and its README says it is not production ready
- You need more Redis throughput on one machine: run several Redis instances or Redis Cluster, use Redis 6+ I/O threads, or a maintained multi-threaded server such as KeyDB or Dragonfly

## How it is fast

It runs one tokio-io-pool reactor per core and shards the keyspace across them, Seastar-style, with each thread owning a thread-local hash table and forwarding commands for other shards by message passing; single-threaded Redis cannot use the extra cores.

## What it costs

- Commands for keys on another shard pay a cross-thread message hop
- Implements only a small subset of Redis commands

## Problems with the evidence

- The baseline is Redis 3.2.12, already old in 2019; Redis 6 (2020) added threaded I/O, and the README's own suggested equivalent, several Redis instances, was not benchmarked
- Multi-thread numbers exist only as bar charts; the values here are approximate readings, and the 1-thread bars suggest about 26% slower rather than the 35% the text states
- SET rates are about a tenth of GET rates for both servers, consistent with memtier_benchmark's default 1:10 SET:GET ratio, so the two charts are probably two views of one mixed workload
- Depends on pre-release tokio 0.2.0-alpha.4, futures-preview 0.3.0-alpha.18 and a pinned git fork of tokio-io-pool; it is unlikely to build on a current toolchain without changes

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> mkii single core performance is 35% slower than Redis v3.2.12 - however mkii scales with more cores as Redis performance stays relatively flat. The following benchmarks were run with 2 `n1-highcpu-8` machines - one running the database and the other running [https://github.com/RedisLabs/memtier_benchmark](https://github.com/RedisLabs/memtier_benchmark).
>
> — [github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae24…](https://github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae2424003c/README.md)

> `memtier_benchmark -s 10.128.0.2 -t 8`
>
> — [github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae24…](https://github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae2424003c/README.md)

> This is similar to running multiple redis instances on a single machine to improve performance, but having the sharding logic inside the database itself.
>
> — [github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae24…](https://github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae2424003c/README.md)

> mkii only implements a small surface of Redis and does not implement any persistence or transactions.
>
> — [github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae24…](https://github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae2424003c/README.md)

> ***mkii is not production ready***
>
> — [github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae24…](https://github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae2424003c/README.md)

> mkii requires Rust nightly 1.39.0 as it depends on the stabilized async/await and futures.
>
> — [github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae24…](https://github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae2424003c/README.md)

> tokio = "0.2.0-alpha.4"
>
> — [github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae24…](https://github.com/nemosupremo/mkii/blob/d7781b2254ce65ea5779f74560bf7fae2424003c/Cargo.toml)

</details>
