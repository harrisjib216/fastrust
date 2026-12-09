# RustFS (S3-compatible object storage in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [S3-compatible object storage](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Apache-licensed S3-compatible object store in Rust; one migration report shows ~2x MinIO's PUT throughput but 2.7-3.2x slower small-object reads.

| | |
|---|---|
| **Beats** | MinIO community edition on the same 4-node, 4+2 erasure-coded cluster hardware |
| **Claimed result** | PUT throughput MinIO vs RustFS: 4 KiB 2.88 vs 6.1 MiB/s, 100 KiB 56.8 vs 106.7 MiB/s, 4 MiB 1,017 vs 1,926 MiB/s, 10 MiB 1,660 vs 2,667 MiB/s; 4 KiB PUT P99 329.7 vs 76.5 ms. GET: 4 KiB 60.6 vs 22.8 MiB/s, 100 KiB 1,151 vs 360 MiB/s; mixed GET 1 MiB 977 vs 262 MiB/s, 10 MiB 2,322 vs 1,854 MiB/s |
| **Workload** | S3 PUT, GET and 70/30 mixed workloads at object sizes from 4 KiB to 10 MiB against 4-node clusters with matching 4+2 erasure coding, before and after migrating 12.4 TB / 47M objects from MinIO to RustFS. |
| **Metric** | throughput (MiB/s) and write latency |
| **Hardware** | 4 nodes, each 32 vCPU / 64 GB RAM / NVMe SSD, 25 Gbps network |
| **Measured** | 2026 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS, Windows; Docker images |
| **Install** | Docker image rustfs/rustfs, release binaries, or cargo build |
| **Links** | [repository](https://github.com/rustfs/rustfs) · [documentation](https://docs.rustfs.com/) · [benchmark](https://dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured-what-changed-and-what-didnt-425h) |

## Verdict

The only before/after numbers found are a user's migration write-up: RustFS roughly doubled PUT throughput (2.88 vs 6.1 MiB/s at 4 KiB, 1,017 vs 1,926 MiB/s at 4 MiB) and cut 4 KiB P99 write latency from 330 to 77 ms, but small-object GETs were 2.7-3.2x slower than MinIO and mixed 70/30 read/write GETs were slower at every size (977 vs 262 MiB/s at 1 MiB). RustFS's own README shows only a video. Faster for write-heavy workloads, not across the board.

**Why tier C:** A third-party write-up, part of a RustFS-focused article series, that mixes the author's infrastructure numbers with 'public benchmarks' and names neither the load tool, the run protocol nor the versions; hardware is stated.

## Use it when

- Write-heavy object workloads (CI artifacts, ML checkpoints, uploads) where tail write latency matters
- You need a permissively licensed (Apache-2.0) S3-compatible store to embed or ship

## Skip it when

- Read-heavy small-object serving (thumbnails, CDN origin), where MinIO was 2.7-3.2x faster
- Heavy mixed read/write traffic on 1 MiB and larger objects

## How it is fast

Native async I/O with no garbage collector, which the report credits for the shorter write tail (P99 330 ms down to 77 ms) and the lower idle memory; its read path for small objects is less optimized than MinIO's.

## What it costs

- Younger S3 API surface: the report hit ListObjectsV2 grouping differences and missing MinIO-specific health endpoints
- Smaller ecosystem and operational track record than MinIO

## Problems with the evidence

- The source does not name the benchmark tool or versions and partly cites 'public benchmarks'
- The author's series is RustFS-focused
- Results from one 4-node cluster

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> Below is what we measured before, during, and after, with actual numbers from our infrastructure and public benchmarks so you can decide whether your situation looks like ours.
>
> — [dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured…](https://dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured-what-changed-and-what-didnt-425h)

> Hardware: 32 vCPU / 64GB RAM / NVMe SSD per node
>
> — [dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured…](https://dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured-what-changed-and-what-didnt-425h)

> Stand up a 4-node RustFS cluster on identical hardware
>
> — [dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured…](https://dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured-what-changed-and-what-didnt-425h)

> Object Size MinIO PUT RustFS PUT Winner 4 KiB 2.88 MiB/s 6.1 MiB/s RustFS +112% 16 KiB 12.2 MiB/s 24.4 MiB/s RustFS +100% 100 KiB 56.8 MiB/s 106.7 MiB/s RustFS +88% 4 MiB 1,017 MiB/s 1,926 MiB/s RustFS +89% 10 MiB 1,660 MiB/s 2,667 MiB/s RustFS +61%
>
> — [dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured…](https://dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured-what-changed-and-what-didnt-425h)

> Metric MinIO (4 KiB PUT) RustFS (4 KiB PUT) Avg latency 27.6 ms 13.4 ms P99 latency 329.7 ms 76.5 ms
>
> — [dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured…](https://dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured-what-changed-and-what-didnt-425h)

> Object Size MinIO GET RustFS GET Winner 4 KiB 60.6 MiB/s 22.8 MiB/s MinIO +166% 16 KiB 227.0 MiB/s 85.4 MiB/s MinIO +166% 100 KiB 1,151 MiB/s 360 MiB/s MinIO +220%
>
> — [dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured…](https://dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured-what-changed-and-what-didnt-425h)

> Object Size MinIO Mixed GET RustFS Mixed GET 1 MiB 977 MiB/s 262 MiB/s 4 MiB 1,597 MiB/s 855 MiB/s 10 MiB 2,322 MiB/s 1,854 MiB/s
>
> — [dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured…](https://dev.to/ethan-carter/minio-vs-rustfs-migrating-12tb-what-we-measured-what-changed-and-what-didnt-425h)

> ## RustFS vs MinIO Performance
>
> — [github.com/rustfs/rustfs/blob/a8bad238d639bc2ba9babf9c077289be4a0b1…](https://github.com/rustfs/rustfs/blob/a8bad238d639bc2ba9babf9c077289be4a0b185c/README.md)

</details>
