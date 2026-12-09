# BrewFS

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Streaming, logging and analytics servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> FUSE filesystem on object storage, a JuiceFS alternative; higher fio throughput than JuiceFS in its own run, but a far worse write tail.

| | |
|---|---|
| **Beats** | JuiceFS 1.4.1 (Go), on the same Aliyun ECS specification, image, disk class, region and OSS internal path, with the same memory and SSD cache budgets |
| **Claimed result** | 2026-09-22 Aliyun run, BrewFS vs JuiceFS 1.4.1 (MiB/s): random read 2,510.7 vs 1,773.3 (+41.6%); sequential read 1,814.4 vs 1,321.6 (+37.3%); large read 334.42 vs 328.94 (+1.7%); large write, fully drained 217.55 vs 208.26 (+4.5%); sequential write, fully drained 320.43 vs 184.57 (+73.6%); random write, fully drained 328.73 vs 198.31 (+65.8%); mixed random I/O, fully drained 475.77 vs 190.55 (+149.7%). Random-write and mixed-write p99 463.471 ms and 492.831 ms against 92.799 ms and 10.945 ms for JuiceFS. The July 24, 2026 blog snapshot against JuiceFS 1.3.1 had BrewFS ahead in 15 of 24 rows |
| **Workload** | fio through the FUSE mount on object storage (OSS): large, sequential and random reads and writes and a mixed random workload, 4 MiB blocks, buffered io_uring, iodepth 1; 4 GiB memory and 8 GiB SSD cache on each side |
| **Metric** | throughput (MiB/s; write workloads include the time to drain the writeback queue) and p99 latency |
| **Hardware** | Aliyun ECS, the same specification for both systems (instance type not stated in the README), OSS over the internal endpoint |
| **OS** | Linux 6.8.12 with the upstream FUSE io_pages fix (BrewFS side) |
| **Toolchain** | fio with buffered io_uring, direct=0, iodepth=1, 4 MiB blocks |
| **Measured** | 2026-09-22 |
| **Last commit** | 2026-11-18 |
| **Platforms** | Linux (FUSE); metadata in Redis, TiKV, etcd, PostgreSQL or SQLite; data in S3-compatible object storage or a local filesystem |
| **Install** | The single-node installer script (scripts/install_brewfs_single_node.sh), which provisions BrewFS, Redis, RustFS and systemd services |
| **Links** | [repository](https://github.com/brewfs/brewfs) · [documentation](https://github.com/brewfs/brewfs/blob/main/doc/README.md) · [benchmark](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md) |

## Verdict

In the project's own 2026-09-22 run BrewFS beats JuiceFS on every throughput row, by 1.7% (large read) to 149.7% (mixed random I/O), but the same README reports random-write and mixed-write p99 of 463 ms and 493 ms against 93 ms and 11 ms for JuiceFS. The write rows use 'fully drained' throughput, and JuiceFS took 91-127 s to drain three of the four write workloads against 2-4 s for BrewFS, so they partly measure writeback policy. The earlier July snapshot had JuiceFS ahead in sequential read and strictly drained pure writes. Faster on throughput in one configuration, with a much worse write tail.

**Why tier C:** First-party, a single configuration on one cloud setup. The method is described (fio, io_uring, block size, cache sizes, kernel) and run IDs are given, but the instance type is not named and the raw results are in the project's own result vault.

## Use it when

- You want a POSIX filesystem over S3-compatible storage and read throughput matters more than write tail latency
- Read-heavy workloads that fit the local block cache

## Skip it when

- Latency-sensitive writes: p99 for random and mixed writes was 5-45 times JuiceFS's in the project's own run
- You need a mature, widely deployed system: BrewFS is 0.1.x and under active development

## How it is fast

One Rust data path from FUSE through caching, writeback and metadata transactions to object storage. Files are split into chunks stored as immutable blocks. Reads check the page cache before the disk cache and avoid premature full-block promotion. A large FUSE max_read (4 MiB, with a kernel fix) cuts request splitting.

## What it costs

- Much higher foreground write tail latency than JuiceFS in the published run
- Young project; agent workspace volumes sit behind an optional Cargo feature

## Problems with the evidence

- Single configuration measured by the authors; the README calls the results 'single-configuration engineering results, not a universal performance claim'
- Write throughput is 'fully drained' and JuiceFS drained for 91-127 s on three of the four write workloads, which dominates those rows
- The BrewFS side ran a patched kernel (FUSE io_pages fix) with max_read=4 MiB
- The July 2026 blog run against JuiceFS 1.3.1 had JuiceFS ahead in sequential read, strictly drained pure writes and TiKV create/open/rename

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> The current public baseline is the aligned Aliyun run from **2026-09-22**.
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> BrewFS and JuiceFS 1.4.1 used the same ECS specification, image, disk class,
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> Each side had 4 GiB of memory cache and 8 GiB of SSD cache.
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> | Large read | 334.42 MiB/s | 328.94 MiB/s | +1.7% |
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> | Sequential read | 1,814.4 MiB/s | 1,321.6 MiB/s | +37.3% |
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> | Random read | 2,510.7 MiB/s | 1,773.3 MiB/s | +41.6% |
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> | Large write, fully drained | 217.55 MiB/s | 208.26 MiB/s | +4.5% |
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> | Sequential write, fully drained | 320.43 MiB/s | 184.57 MiB/s | +73.6% |
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> | Random write, fully drained | 328.73 MiB/s | 198.31 MiB/s | +65.8% |
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> | Mixed random I/O, fully drained total | 475.77 MiB/s | 190.55 MiB/s | +149.7% |
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> Write drain was 4/4/2/2 seconds for BrewFS and 4/127/118/91 seconds for JuiceFS across large, sequential, random, and mixed writes.
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> Throughput is not the whole result. BrewFS random-write and mixed-write p99 were 463.471 ms and 492.831 ms, versus 92.799 ms and 10.945 ms for JuiceFS.
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> These are single-configuration engineering results, not a universal performance claim.
>
> — [github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc…](https://github.com/brewfs/brewfs/blob/f11bf5164c8c51166c9fc67af587c6b9697fc5bf/README.md)

> The July 24, 2026 snapshot compares BrewFS with JuiceFS 1.3.1 on the same host
>
> — [brewfs.ai/en/blog/introducing-brewfs](https://brewfs.ai/en/blog/introducing-brewfs)

> In a matched 24-row comparison with JuiceFS, BrewFS leads 15 rows: 10 of 14 data-path results and 5 of 10 metadata results.
>
> — [brewfs.ai/en/blog/introducing-brewfs](https://brewfs.ai/en/blog/introducing-brewfs)

> JuiceFS is still faster in sequential read, strictly drained pure writes, and TiKV create/open/rename.
>
> — [brewfs.ai/en/blog/introducing-brewfs](https://brewfs.ai/en/blog/introducing-brewfs)

</details>
