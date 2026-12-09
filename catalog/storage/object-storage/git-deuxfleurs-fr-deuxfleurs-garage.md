# Garage (geo-distributed S3-compatible object store)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [S3-compatible object storage](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `AGPL-3.0` · 🟢 active

> A lightweight geo-distributed S3 server; its 2022 self-study beat MinIO on tiny-object inserts and cross-site latency but trailed it on throughput.

| | |
|---|---|
| **Beats** | MinIO (version not stated), the usual self-hosted S3 server |
| **Claimed result** | Tiny (16-byte) object inserts toward 1M objects on 3 local nodes: MinIO 'between 3x and 4x times slower per batch', around 20ms vs 5ms per object. GetObject time-to-first-byte on a simulated 5 Mbps link: Garage v0.8 as low as 43ms, MinIO between Garage v0.8 and v0.7 (1.6s to 2s); single-request latency on a multi-site network: similar for ListObjects and ListBuckets, better for GetObject, PutObject and RemoveObject (plots only). Mixed minio/warp throughput: MinIO best. |
| **Workload** | Three local nodes simulated with the authors' mknet scripts on one machine (plus Grid5000 for preliminary runs): s3billion sends 128 batches of 8192 16-byte objects concurrently and times each batch; s3ttfb measures GetObject time-to-first-byte over a slow simulated link; s3lat issues one request at a time to five S3 endpoints over a high-latency simulated network; minio/warp in a small-scale configuration for mixed throughput. |
| **Metric** | time per batch; time-to-first-byte; request latency; throughput |
| **Hardware** | Dell Inspiron 27" 7775 AIO, Ryzen 5 1400, 16GB RAM, 512GB SSD |
| **OS** | NixOS 22.05, Linux 5.15.50, encrypted ext4 |
| **Toolchain** | Garage v0.7.3 and v0.8.0 betas (LMDB metadata engine for the insert test); MinIO version not stated |
| **Measured** | 2022-09-26 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (static binaries and Docker images); designed for small clusters spread across sites |
| **Install** | Download the static binary or Docker image from garagehq.deuxfleurs.fr, or build with cargo build --release |
| **Links** | [repository](https://git.deuxfleurs.fr/Deuxfleurs/garage) · [documentation](https://garagehq.deuxfleurs.fr/documentation/) · [benchmark](https://garagehq.deuxfleurs.fr/blog/2022-perf/) |

## Verdict

Garage's own September 2022 study used MinIO only as a reference point and got mixed results: MinIO had the best throughput in the minio/warp mixed workload, while Garage was ahead on tiny-object inserts (MinIO 3x to 4x slower per batch, about 20 ms vs 5 ms per object) and on single-request latency over a simulated high-latency multi-site network. The insert win came with Garage's metadata fsync disabled, on a filesystem the authors say was unsuited to MinIO, and the study predates Garage 1.0 and 2.x.

**Why tier C:** First-party; the machine, kernel and filesystem are stated and the s3ttfb, s3billion and s3lat tools are public, but MinIO's version and configuration are not given, the authors say they know MinIO's internals far less well, and most results are shown only as plots.

## Use it when

- Self-hosting S3 storage across several sites with tens of milliseconds between nodes, where per-request latency matters more than peak throughput
- Workloads with many small objects, or static websites served from buckets, where time-to-first-byte matters

## Skip it when

- Peak single-site throughput is the goal: MinIO was faster in the authors' own warp run
- You need erasure coding for storage density: Garage replicates whole copies
- You need strong durability on power loss without changing defaults: metadata fsync is off by default

## How it is fast

Objects under 3KB are stored inline in the metadata engine (LMDB or SQLite) rather than as one file per object, metadata writes are not fsynced by default, a GetObject needs only two sequential internal round trips, and since v0.8 the gateway streams a block to the client as it arrives instead of waiting for the full 1MB block.

## What it costs

- No erasure coding; replication only
- Smaller S3 API coverage than MinIO
- AGPL-3.0 license

## Problems with the evidence

- Measured in September 2022 with Garage v0.7.3 and v0.8 betas; Garage is now at 2.6.0 and the study has not been rerun
- The insert comparison ran Garage with metadata fsync disabled while MinIO fsyncs, on an encrypted ext4 filesystem with a fixed inode count that the authors say is not adapted to MinIO
- The authors used MinIO 'only as a reference point', say they know its internals much less well, and do not give its version or settings
- Past 200k objects MinIO's batch time was flat while Garage's still grew; whether they cross at larger counts was not tested
- Most comparisons are plots; the text gives only the 3x to 4x, 20 ms vs 5 ms and 43 ms figures

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> Published on     September 26, 2022
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> For some benchmarks, we used Minio as a reference.
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> generally, we have significantly less knowledge of Minio's internals compared to Garage, which could lead to underrated performance measurements for Minio.
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> a Dell Inspiron 27" 7775 AIO, with a Ryzen 5 1400, 16GB of RAM and a 512GB SSD. In terms of software, NixOS 22.05 with the 5.15.50 kernel is used with an ext4 encrypted filesystem.
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> Garage v0.7, which does not support block streaming, gives us a TTFB between 1.6s and 2s
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> With Garage v0.8, we added a data streaming logic that allows the gateway to send the beginning of a block without having to wait for the full block to be received from the storage node.
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> streaming feature (the lowest value is 43ms). Minio sits between the two Garage versions
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> on a 5Mbps network, it takes at least 1.6 seconds to transfer our 1MB block
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> Minio, our reference point, gives us the best performances in this test.
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> to effectively create a target number of objects on the cluster (1M by default).
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> On our local setup with 3 nodes, both Minio and Garage with LMDB were able to achieve this target.
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> concurrently sending a defined number of tiny objects (8192 objects of 16 bytes by default) and measuring the wall clock time to the last object upload.
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> Additionally, we mentioned earlier that we deactivated fsync for our metadata engine in Garage, whereas Minio has some fsync logic here slowing down the creation of objects.
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> we know that the filesystem we used is not adapted at all for Minio (encryption layer, fixed number of inodes, etc.).
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> (Minio is between 3x and 4x times slower per batch).  We also note that, past the 200k objects mark, Minio's time to complete a batch of inserts is constant, while on Garage it still increases on the observed range.
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> it takes respectively around 20ms and 5ms to create an object.
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> Compared to Minio, these values are either similar (for ListObjects and ListBuckets) or significantly better (for GetObject, PutObject, and RemoveObject).
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> Below 3KB, a separate file is not created on the filesystem but the object is directly stored inline in the metadata engine.
>
> — [garagehq.deuxfleurs.fr/blog/2022-perf/](https://garagehq.deuxfleurs.fr/blog/2022-perf/)

> Whether to enable synchronous mode for the database engine or not. This is disabled (`false`) by default.
>
> — [git.deuxfleurs.fr/Deuxfleurs/garage/raw/commit/c2ee6189679098817c28…](https://git.deuxfleurs.fr/Deuxfleurs/garage/raw/commit/c2ee6189679098817c28bf0741b60543e394b0ee/doc/book/reference-manual/configuration.md)

> version = "2.6.0"
>
> — [git.deuxfleurs.fr/Deuxfleurs/garage/raw/commit/c2ee6189679098817c28…](https://git.deuxfleurs.fr/Deuxfleurs/garage/raw/commit/c2ee6189679098817c28bf0741b60543e394b0ee/src/garage/Cargo.toml)

</details>
