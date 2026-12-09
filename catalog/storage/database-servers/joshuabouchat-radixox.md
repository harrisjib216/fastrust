# RadixOx

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Redis-protocol key-value server on an adaptive radix tree and a hand-written io_uring loop, about 1.4x-1.6x Valkey's throughput on one to three cores.

| | |
|---|---|
| **Beats** | Valkey 9.1.2 (the Redis fork) on the same pinned cores, 1M keys of 100-byte values, memtier 2.4.2 over loopback |
| **Claimed result** | 1 core, no pipeline: 312 k vs 191 k ops/s (p99 0.39 ms vs 0.54 ms); 1 core, pipeline 32: 3.08 M vs 2.15 M ops/s; 3 cores, no pipeline: 607 k vs 421 k ops/s; RSS with 1M keys 132 MB vs 165 MB; SCAN MATCH over 1M keys 4 ms vs 121 ms. Slower with AOF always: 31 k vs 51 k ops/s (p99.9 52 ms vs 6.0 ms) |
| **Workload** | 1M keys loaded beforehand, 100-byte values, uniform random access at 1:4 SET:GET, 60 connections from memtier on six other CPUs over loopback; server main thread pinned to one core (Valkey's background threads and BGSAVE child on a second core). Further tables cover hashes, sets, sorted sets, BRPOP, BGSAVE, AOF, maxmemory/eviction and replication. |
| **Metric** | throughput |
| **Hardware** | AMD Ryzen 5 7600X (6 cores, 12 threads), 30 GB RAM, SATA SSD (PNY CS900, ext4) for dumps and AOF |
| **OS** | Linux 7.2.11, power profile performance |
| **Measured** | 2026-10-29 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Linux 6.12+ on x86-64 with io_uring allowed (AVX2 build by default) |
| **Install** | Build from source with cargo build --release, or download the static radixox-nostd binary from the GitHub releases |
| **Links** | [repository](https://github.com/JoshuaBOUCHAT/radixox) · [benchmark](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md) |

## Verdict

The README publishes per-workload tables against Valkey with the setup, pinning and a reproduce script, and lists where RadixOx loses (appendfsync always, eviction keeps fewer keys). On the measured workloads it is ahead by roughly 1.4x to 1.6x in throughput with lower tails, and its sorted keys make prefix scans far cheaper. The caveat is scope: it is a single-threaded, Linux-only subset of Redis, measured on loopback with one run per point.

**Why tier C:** First-party benchmark with hardware, kernel, Valkey version, memtier settings and a reproduce script in the repository, but no rustc version or build flags, loopback only and one run per data point.

## Use it when

- Caches, session stores and prefix or pagination indexes on Linux where the supported command subset is enough
- Workloads with prefix scans or namespace deletes (SCAN MATCH prefix*, UNLINK prefix*), where walking one subtree beats Redis's full-keyspace scan

## Skip it when

- You need MULTI/EXEC, Lua, cluster mode, TLS, ACLs or RESP3
- Durability with appendfsync always matters: Valkey was faster and had a much lower tail there
- Primary data that must survive failures: replication is asynchronous and failover is manual
- Non-Linux hosts or kernels older than 6.12, or environments that disable io_uring

## How it is fast

Keys live in an adaptive radix tree instead of a hash table, served by one thread per dataset over a hand-written io_uring loop with no locks. Under pipelining it interleaves the tree descents of up to 64 commands so their cache misses overlap; extra cores are used by handing sends to pinned io_uring kernel workers rather than sharing data. Sorted keys let SCAN MATCH and prefix commands walk only the matching subtree instead of the whole keyspace.

## What it costs

- A subset of Redis: no transactions, scripting, cluster, TLS or ACLs, RESP2 only
- BGSAVE runs on the serving thread, costing about 15% throughput during a save instead of a forked child on another core
- Linux-only because the event loop is built on io_uring

## Problems with the evidence

- Loopback only, with client and server on one machine; two-machine figures are not published
- One run per data point; the README itself says a few percent between two lines is noise
- Compared with Valkey 9.1.2 only, not Redis 8 or Dragonfly
- Under maxmemory 200mb Valkey kept more keys (1.47 M vs 1.26 M) though at higher process RSS
- Memtier values repeat from key to key, which favours dump compression
- No rustc version or build flags stated for the benchmarked binary

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Against Valkey 9.1.2 on the same cores, 1M keys of 100 bytes, loopback, 2026-10-29
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> | 1 core, no pipeline | 312 k ops/s, p99 0.39 ms | 191 k ops/s, p99 0.54 ms |
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> | 1 core, pipeline 32 | 3.08 M ops/s, p99 0.90 ms | 2.15 M ops/s, p99 1.66 ms |
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> | 3 cores, no pipeline | 607 k ops/s, p99 0.18 ms | 421 k ops/s, p99 0.27 ms |
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> | RSS with 1M keys | 132 MB | 165 MB |
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> | `SCAN MATCH key:1234*` over 1M keys | 4 ms | 121 ms |
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> | AOF `always`, `SET` without pipeline | 31 k ops/s, p99.9 52 ms | 51 k ops/s, p99.9 6.0 ms |
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> | `maxmemory 200mb`, once full: keys kept / process RSS | 1.26 M / 160 MB | 1.47 M / 224 MB |
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> Ryzen 5 7600X (6 cores, 12 threads), 30 GB, Linux 7.2.11, power profile `performance`,
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> values, 8 s per point, **one run per point**. These are orders of magnitude: repeated runs
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> - Loopback only: the clients' TCP stack runs on the same machine. Two-machine figures are
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> - no `MULTI`/`EXEC`, no Lua, no cluster, no TLS, no ACLs (one password), RESP2 only;
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> The pipelined gain comes from interleaved lookups. Inside a window of 64 commands, the
>
> — [github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a14…](https://github.com/JoshuaBOUCHAT/radixox/blob/ce27bd9125128450fb46a25a02a147f23c7d42bb/README.md)

> That allow me use yahoo benchmark to have a good ideas on real world performance. And it perform better than Redis
>
> — [users.rust-lang.org/t/a-blazingly-fast-oxidised-redis/138330](https://users.rust-lang.org/t/a-blazingly-fast-oxidised-redis/138330)

</details>
