# syq (file transfer tool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust file-transfer tool for local disks, SSH hosts and S3; its published runs beat rsync 8.74x across the Atlantic and cp 4x to 5.9x on local and NFS copies.

| | |
|---|---|
| **Beats** | rsync 3.4.1 over SSH for remote copies; GNU cp and rsync for local and NFS copies |
| **Claimed result** | syq 0.6.0 vs defaults, mean of 3 runs: one 1.07 GB file Germany to US East Coast, syq 159.9 MB/s (6.72 s), syq over SSH 88.3 MB/s (12.2 s), rsync 18.3 MB/s (58.7 s), 'syq is 8.74× faster than rsync'; 16,000 files, 17.18 GB on one ext4 NVMe drive, syq 3.99 GB/s (4.31 s) vs cp 996.2 MB/s (17.2 s) vs rsync 764.3 MB/s (22.5 s), '4.00× faster than cp'; 25,000 files, 104.8 MB to NFS, syq 6.21 s vs cp 36.6 s vs rsync 49.3 s, '5.90× faster than cp'; unchanged 100,000-file folder across the Atlantic, syq 5.67 s vs rsync 11.9 s, '2.09× faster than rsync'. syq over SSH vs rsync about 4.8x (derived from page data) |
| **Workload** | Generated incompressible data copied to an empty destination (or checked against an identical one): server-to-server between two Hetzner CCX23 cloud VMs with tmpfs at both ends and about 108 ms RTT; a local copy on one ext4 filesystem on a Hetzner dedicated server with file-data eviction before each run; small files from local XFS to a mounted NFS share; and a no-change sync of 100,000 files. Timing covers the whole command including start-up and connection setup but not a final flush; three repetitions per tool in rotated order, each verified with checksums. |
| **Metric** | throughput (MB/s) and elapsed time |
| **Hardware** | Two Hetzner Cloud CCX23 VMs (4 dedicated vCPUs, AMD EPYC-Milan, 16 GiB) for the WAN tests; Hetzner dedicated server with Ryzen 9 5950X, 128 GiB RAM and Samsung PM9A3 NVMe for the local test; an unspecified shared NFS client and server |
| **OS** | Debian 13 (kernel 6.12) on the cloud VMs |
| **Toolchain** | Official syq 0.6.0 Linux release binary; rustc version for that build not stated (the repository now pins 1.94.1) |
| **Measured** | 2026-09-13 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux and macOS on x86-64 and ARM64; remote ends over SSH; S3-compatible object storage |
| **Install** | curl -LsSf https://dl.syq.christmas/latest/install.sh \| sh, or brew install greaber/tap/syq |
| **Links** | [repository](https://github.com/greaber/syq) · [documentation](https://greaber.github.io/syq/) · [benchmark](https://greaber.github.io/syq-bench/all-results.html) |

## Verdict

On the four published workloads syq 0.6.0 beat the default tool every time: a 1.07 GB file across a 108 ms transatlantic link 8.74x faster than rsync over SSH (4.8x even when syq is forced through SSH too), a 17.18 GB folder on one NVMe drive 4.00x faster than cp, 25,000 small files to NFS 5.90x faster than cp, and a no-op check of 100,000 unchanged files 2.09x faster than rsync. Every run is published with versions, hardware and checksums; the caveat is that these are the author's chosen workloads and no final flush is timed.

**Why tier A:** First-party, but the harness is public (greaber/syq-bench), each result lists tool versions, binary hashes, arguments, hardware and every repetition, tool order is rotated and copies are checksum-verified; the rustc version of the 0.6.0 release binary is not stated.

## Use it when

- Moving large files over long-distance links where rsync over SSH stalls at tens of MB/s
- Copying many small files to or from network filesystems
- Repeated syncs of large trees that rarely change

## Skip it when

- You need rsync's full option set or an rsync daemon on the far end
- Policy only allows traffic inside the SSH connection: forced through SSH, syq's lead over rsync on the WAN test fell from 8.74x to about 4.8x
- You need durability at exit: the timings exclude a final flush to storage

## How it is fast

After authenticating over SSH it moves data over its own encrypted TCP connections, avoiding the per-channel flow-control window that caps SSH throughput on long, high-latency links; it copies many files concurrently, which hides per-file latency on NFS and keeps an NVMe drive busy where cp works file by file; and its remote helper compares directory trees on the far side, so an unchanged-tree check needs fewer round trips than rsync's file list exchange.

## What it costs

- Needs its own helper binary on the remote side (bootstrapped over SSH) and opens extra TCP connections
- A young tool with its own transfer protocol, not the ubiquitous rsync

## Problems with the evidence

- First-party workloads chosen by the author; the rclone comparison is marked preliminary
- No final flush is timed, so local-copy speeds partly measure writes into the page cache
- The NFS test's server caches and other clients are uncontrolled, per the page
- Measured with syq 0.6.0; the project is now at 0.11.0

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> syq is 8.74× faster than rsync in this run.
>
> — [greaber.github.io/syq-bench/](https://greaber.github.io/syq-bench/)

> 1 file · 1.07 GB total · copying to an empty folder syq is 8.74× faster than rsync in this run. syq Data path: Unrecorded 3 runs syq: 159.9 MB/s · 6.72 s average
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> rsync 3 runs rsync: 18.3 MB/s · 58.7 s average
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> syq over SSH: 88.3 MB/s · 12.2 s average
>
> — [greaber.github.io/syq-bench/](https://greaber.github.io/syq-bench/)

> Two Hetzner Cloud CCX23 guests, each with 4 dedicated vCPUs and 16 GiB RAM, Debian 13; warm tmpfs at both endpoints. Germany to US East Coast, approximately 108 ms RTT. Default syq uses SSH-authenticated encrypted TCP; the SSH control disables TCP; rsync uses SSH. Run 1 · 2026-09-13
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> rsync rsync version 3.4.1 protocol version 32
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> "cpu_model": "AMD EPYC-Milan Processor"
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> Hetzner dedicated server, Ryzen 9 5950X, 128 GiB RAM, Samsung PM9A3 NVMe. Source and destination on one ext4 filesystem.
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> 16,000 files · 17.18 GB total · copying to an empty folder syq is 4.00× faster than cp in this run. syq Data path: Local copy 3 runs syq: 3.99 GB/s · 4.31 s average
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> rsync 3 runs rsync: 764.3 MB/s · 22.5 s average
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> cp 3 runs cp: 996.2 MB/s · 17.2 s average
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> 25,000 files · 104.8 MB total · copying to an empty folder syq is 5.90× faster than cp in this run. syq Data path: Local copy · NFS 3 runs syq: 16.9 MB/s · 6.21 s average
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> rsync 3 runs rsync: 2.1 MB/s · 49.3 s average
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> cp 3 runs cp: 2.9 MB/s · 36.6 s average
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> metadata and NFS server caches and other clients are uncontrolled
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> 100,000 files · identical copies at both ends · no file contents transferred syq is 2.09× faster than rsync in this run. syq No file data transferred 3 runs syq: 5.67 s · average time
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> rsync 3 runs rsync: 11.9 s · average time
>
> — [greaber.github.io/syq-bench/all-results.html](https://greaber.github.io/syq-bench/all-results.html)

> These tests finish when the tool exits; they do not include a final flush to persistent storage.
>
> — [greaber.github.io/syq-bench/method.html](https://greaber.github.io/syq-bench/method.html)

> We repeat the job three times per tool, vary which tool goes first, and verify every copy with checksums.
>
> — [greaber.github.io/syq-bench/method.html](https://greaber.github.io/syq-bench/method.html)

> channel = "1.94.1"
>
> — [github.com/greaber/syq/blob/3ab6c08002649be959f2ed0dc1f672e2c1dfdef…](https://github.com/greaber/syq/blob/3ab6c08002649be959f2ed0dc1f672e2c1dfdefa/rust-toolchain.toml)

</details>
