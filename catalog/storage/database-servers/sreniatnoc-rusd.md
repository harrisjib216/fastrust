# rusd (etcd v3-compatible key-value store)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Database servers and SQL caches](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> An etcd v3 API reimplementation on sled whose write and Kubernetes wins over etcd compare unflushed sled writes with etcd's synced log, timed one etcdctl process per operation.

| | |
|---|---|
| **Beats** | etcd v3.6.7, single node (bbolt storage), as the Kubernetes backing store |
| **Claimed result** | etcdctl, 1000 keys, one process per operation: Put 9,331ms vs 14,521ms (107 vs 68 ops/s, 1.56x); Get 7,066ms vs 7,171ms (141 vs 139 ops/s); Range 740ms vs 747ms; Delete 7,109ms vs 12,266ms (1.73x); RSS 21 MB vs 42 MB. Kind cluster: Deploy + Scale to 5 replicas 1,542ms vs 15,863ms (10.3x); Rolling Update 2,006ms vs 12,067ms (6.0x); Create 50 ConfigMaps 1,538ms vs 1,820ms (1.2x); startup ~30ms vs ~500ms |
| **Workload** | k8s-benchmark.sh: 1000 sequential etcdctl put, get and del invocations (each a new etcdctl process, with each put value built by a head \| base64 pipeline) and 100 prefix range queries against a single-node server; then Kubernetes operations on a Kind v1.35 cluster backed by each store. |
| **Metric** | wall time and derived ops/s; RSS |
| **Hardware** | Apple Silicon Mac (model not stated) |
| **OS** | macOS Darwin 25.3.0 |
| **Measured** | 2026-02-09 |
| **Last commit** | 2026-02-16 |
| **Platforms** | Linux and macOS (Docker image provided) |
| **Install** | cargo build --release from the repository, or the Docker image |
| **Links** | [repository](https://github.com/sreniatnoc/rusd) · [benchmark](https://github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec0dc3b/docs/benchmark-results.md) |

## Verdict

The write wins don't compare like with like: etcd syncs its log to disk before acknowledging a put, while rusd writes to sled and, in the code at this commit, never calls sled's flush on the write path (only in defragment and close), so acknowledged writes can still be lost. Each "op" is also a fresh etcdctl process at about 7 ms, so reads tie at 141 vs 139 ops/s, and the 10.3x Kubernetes deploy figure is a single run in which, the authors note, etcd's cluster was created second.

**Why tier C:** First-party; the benchmark script is in the repository and the etcd and Kubernetes versions are given, but the machine is only "Apple Silicon", each figure is one run, and the numbers predate a storage change (dual-write of revision history) that the page says it did not re-measure.

## Use it when

- Test and development clusters (Kind and similar) where etcd's memory use and startup matter more than crash durability

## Skip it when

- Production Kubernetes or anything that depends on acknowledged writes surviving a crash
- You need the speed claims to hold under etcd-equivalent durability; that was not measured
- Long-term support matters: it builds on sled 0.34, which has not had a stable release since 2021

## How it is fast

It serves the etcd v3 gRPC API with tonic over sled, an embedded B-tree store that buffers writes and flushes them in the background; etcd fsyncs its write-ahead log on every commit. Watch events go through per-watcher channels. A small static binary starts in about 30 ms.

## What it costs

- Writes acknowledged before they are on disk
- Built on sled, an unmaintained beta storage engine

## Problems with the evidence

- Durability mismatch: etcd syncs before acknowledging; rusd relies on sled's background flushing
- Each operation includes starting an etcdctl process (about 7 ms), which swamps the server's own latency; reads tie
- Single runs, single node, one Apple Silicon machine
- The authors note the etcd Kind cluster was created second and its numbers "may be skewed"
- Revision history was later stored twice (kv and kv_rev); the benchmark was run before that change

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> **Date:** 2026-02-09 (v0.1.0), verified unchanged on v0.2.0 **Platform:** macOS Darwin 25.3.0, Apple Silicon **etcd version:** 3.6.7, API 3.6
>
> — [github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec…](https://github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec0dc3b/docs/benchmark-results.md)

> | Sequential Put (1000 keys) | 9,331ms (107 ops/s) | 14,521ms (68 ops/s) | **1.56x faster** | | Sequential Get (1000 keys) | 7,066ms (141 ops/s) | 7,171ms (139 ops/s) | ~same | | Range Query (100 iterations) | 740ms (135 ops/s) | 747ms (133 ops/s) | ~same | | Sequential Delete (1000 keys) | 7,109ms (140 ops/s) | 12,266ms (81 ops/s) | **1.73x faster** | | Memory (RSS after benchmark) | **21 MB** | …
>
> — [github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec…](https://github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec0dc3b/docs/benchmark-results.md)

> | Create 50 ConfigMaps | 1,538ms | 1,820ms | **1.2x faster** | | Deploy + Scale to 5 replicas | **1,542ms** | 15,863ms | **10.3x faster** | | Rolling Update (5 replicas) | **2,006ms** | 12,067ms | **6.0x faster** |
>
> — [github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec…](https://github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec0dc3b/docs/benchmark-results.md)

> | Startup time | ~30ms | ~500ms |
>
> — [github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec…](https://github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec0dc3b/docs/benchmark-results.md)

> **etcd K8s numbers may be skewed:** The etcd Kind cluster was the second cluster created in the session
>
> — [github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec…](https://github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec0dc3b/docs/benchmark-results.md)

> The original benchmark was run before this fix
>
> — [github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec…](https://github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec0dc3b/docs/benchmark-results.md)

> ETCDCTL_API=3 etcdctl --endpoints="$ENDPOINT" put "/bench/key$i" "value-$i-$(head -c 100 /dev/urandom | base64 | head -c 100)" 2>/dev/null >/dev/null
>
> — [github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec…](https://github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec0dc3b/benchmarks/k8s-benchmark.sh)

> let db = sled::open(&config.data_dir).map_err(|e| {
>
> — [github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec…](https://github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec0dc3b/src/storage/backend.rs)

> /// Defragments the database to reclaim disk space.     /// Flushes all data to disk and triggers sled's internal GC.     pub fn defragment(&self) -> BackendResult<()> {         // Flush all pending writes         self.db.flush()?;
>
> — [github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec…](https://github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec0dc3b/src/storage/backend.rs)

> For power loss, etcd persists the Raft log to disk; etcd replays the log to the point of failure and resumes cluster participation.
>
> — [etcd.io/docs/v3.6/faq/](https://etcd.io/docs/v3.6/faq/)

> monitor wal_fsync_duration_seconds (p99 duration should be less than 10ms)
>
> — [etcd.io/docs/v3.6/faq/](https://etcd.io/docs/v3.6/faq/)

> Synchronously flushes all dirty IO buffers and calls fsync. If this succeeds, it is guaranteed that all previous writes will be recovered if the system crashes.
>
> — [docs.rs/sled/0.34.7/sled/struct.Db.html](https://docs.rs/sled/0.34.7/sled/struct.Db.html)

> sled = "0.34"
>
> — [github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec…](https://github.com/sreniatnoc/rusd/blob/43d86cd816faa92e06e08577a46b0b85aec0dc3b/Cargo.toml)

</details>
