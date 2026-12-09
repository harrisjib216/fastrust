# Curvine (distributed cache file system)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A Rust distributed cache over object storage that reports up to 3.7x Alluxio's read throughput, though against Alluxio's own published numbers rather than a shared run.

| | |
|---|---|
| **Beats** | Alluxio open source (read throughput) and JuiceFS (metadata operations), with Alibaba Cloud OSS for metadata |
| **Claimed result** | 256 KB sequential reads (GiB/s, Curvine vs Alluxio OSS): 1 thread 2.2 vs 0.6, 4 threads 6.8 vs 2.3, 32 threads 9.5 vs 8.8; random reads 0.3 vs 0.0, 1.4 vs 0.1, 7.8 vs 0.3. Metadata, 40 clients (QPS, Curvine vs JuiceFS): rename 43,009 vs 21,000, delete 39,013 vs 41,000. Curvine's FIO page gives 2.1 and 6.1 GiB/s for 1 and 4 sequential-read threads. |
| **Workload** | fio 256 KB sequential and random reads of a 100 GB file through the FUSE mount at 1 to 128 threads; HDFS NNBench metadata operations (create, open, rename, delete) from 40 threads. |
| **Metric** | throughput (GiB/s) and metadata QPS |
| **Hardware** | Alibaba Cloud ECS i5.8xlarge (32-core CPU, 256 GB memory, 80 Gbps network), one server for master and worker and one for the FUSE client (Curvine side only) |
| **Toolchain** | fio with libaio and direct=1; HDFS NNBenchWithoutMR |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux (FUSE, Kubernetes CSI); Java, Python and Rust SDKs, Hadoop FileSystem API, S3 gateway |
| **Install** | curl -fsSL https://curvineio.github.io/install.sh \| bash, or the Helm charts |
| **Links** | [repository](https://github.com/curvineio/curvine) · [documentation](https://curvineio.github.io/docs/) · [benchmark](https://github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976e823bf0/README.md) |

## Verdict

The README sets Curvine's own runs beside figures copied from Alluxio's and JuiceFS's published benchmarks, so the two sides were not measured together despite the 'identical hardware' wording. Taken at face value Curvine reads 3.7x faster than Alluxio on one thread and about 1.1x faster at 16 to 32 threads, and is 1.2x to 2x faster than JuiceFS on most metadata operations but slightly slower on delete. Curvine's own FIO page reports different single-run numbers for the same test.

**Why tier C:** First-party. Curvine's side has a documented environment (Alibaba Cloud ECS i5.8xlarge, 32 cores, 256 GB, 80 Gbps) and fio/NNBench commands, but the baselines are other vendors' published numbers from their own set-ups.

## Use it when

- AI training or inference reading the same object-storage data repeatedly, where a cache tier in front of S3 or OSS pays off
- Replacing an Alluxio deployment whose JVM memory or CPU use is a problem

## Skip it when

- Delete-heavy metadata workloads: its own table has JuiceFS slightly ahead
- You need numbers from a head-to-head run before choosing; none is published

## How it is fast

Tokio async I/O with zero-copy data paths and no garbage collector in the master, workers or FUSE client; memory, SSD and HDD cache tiers in front of object storage; Raft-replicated metadata.

## What it costs

- A 0.6 alpha release; a CNCF sandbox project
- Another cluster (master, workers, FUSE clients) to operate in front of object storage

## Problems with the evidence

- The Alluxio and JuiceFS figures are those vendors' published results, not a run beside Curvine
- Curvine's own FIO page gives different values for the same sequential-read test (2.1 vs 2.2 GiB/s on 1 thread, 6.1 vs 6.8 on 4)
- No dates or software versions are given for either side
- The resource-usage claim (over 90% less memory than Alluxio) comes from unnamed production workloads with no data

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> 256 KB reads on identical hardware. Alluxio figures come from [Alluxio's own published comparison](https://www.alluxio.com.cn/alluxio-enterprise-vs-open-source/).
>
> — [github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976…](https://github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976e823bf0/README.md)

> | 1 | 2.2 | 0.6 | 0.3 | 0.0 |
>
> — [github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976…](https://github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976e823bf0/README.md)

> | 4 | 6.8 | 2.3 | 1.4 | 0.1 |
>
> — [github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976…](https://github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976e823bf0/README.md)

> | 32 | 9.5 | 8.8 | 7.8 | 0.3 |
>
> — [github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976…](https://github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976e823bf0/README.md)

> 40 concurrent clients. JuiceFS and OSS figures come from [JuiceFS's published benchmark](https://juicefs.com/en/blog/engineering/meta-perf-hdfs-oss-jfs).
>
> — [github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976…](https://github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976e823bf0/README.md)

> | rename | 43,009 | 21,000 | 200 |
>
> — [github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976…](https://github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976e823bf0/README.md)

> | delete | 39,013 | 41,000 | 1,900 |
>
> — [github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976…](https://github.com/curvineio/curvine/blob/0720620642524bbaeb6b6665bbed12976e823bf0/README.md)

> Test instance type: Alibaba Cloud ECS i5.8xlarge, with 32-core CPU and 256 GB memory. Network bandwidth: 80 Gbps
>
> — [curvineio.github.io/docs/Benchmark/fio/](https://curvineio.github.io/docs/Benchmark/fio/)

> Thread Count Read Speed (GiB/s) 1 2.1 2 3.7 4 6.1
>
> — [curvineio.github.io/docs/Benchmark/fio/](https://curvineio.github.io/docs/Benchmark/fio/)

</details>
