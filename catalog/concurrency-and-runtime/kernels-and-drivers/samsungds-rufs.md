# RUFS (Rust UFS host controller driver for Linux)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Operating-system kernels and drivers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (kernel driver; depends on Rust block, DMA, IRQ and platform abstractions not yet in mainline)` · `GPL-2.0-only` · 🟢 active

> A Rust UFS host driver that bypasses the SCSI midlayer; its RFC shows parity on writes and a noisy, low-confidence +17.6% to +47.4% on random reads.

| | |
|---|---|
| **Beats** | The in-tree C UFS driver (ufshcd) on the SCSI midlayer, on the same Intel UFS 2.1 hardware |
| **Claimed result** | 4 KiB direct io_uring at QD32 per job over 1/2/4 jobs, RUFS vs C kIOPS: randread 48.91-61.26 vs 41.56-41.60 (+17.6% to +47.4%); randwrite 8.19-8.30 vs 8.21-8.22 (-0.4% to +1.1%); randrw read 5.26-5.34 vs 5.28-5.38 (-0.9% to -0.4%); randrw write 5.27-5.34 vs 5.29-5.37 (-0.8% to -0.5%). RUFS randread CV 28-57% vs below 0.8% for C; stable write and mixed points differed by no more than 1.1% |
| **Workload** | fio-style 4 KiB direct I/O through io_uring at queue depth 32 per job, with 1, 2 and 4 jobs, three samples per point: random read, random write, and mixed random read/write, against a UFS 2.1 device on an Intel PCI UFS host controller, comparing RUFS (blk-mq native, no SCSI midlayer) with the C ufshcd driver. |
| **Metric** | throughput (kIOPS) |
| **Hardware** | Intel PCI UFS host controller with a UFS 2.1 device (CPU not stated) |
| **OS** | Linux v7.2 development tree (the SamsungDS/rufs rufs-7.2 branch) |
| **Measured** | 2026-09 |
| **Last commit** | 2026-11-03 |
| **Platforms** | Linux with CONFIG_RUST; PCI frontend (QEMU UFS model, Intel and Samsung IDs) and Qualcomm platform frontend |
| **Install** | Out of tree: build the SamsungDS/rufs kernel tree (rfc/rufs-public, based on v7.3-rc2) with CONFIG_RUFS; not merged upstream |
| **Links** | [repository](https://github.com/SamsungDS/rufs) · [documentation](https://lwn.net/Articles/1093887/) · [benchmark](https://lwn.net/Articles/1093887/) |

## Verdict

The RFC's only hardware numbers show RUFS ahead on 4 KiB random reads (48.91-61.26 vs 41.56-41.60 kIOPS, +17.6% to +47.4%), but the author flags that gain as low-confidence: RUFS's randread runs varied by a coefficient of variation of 28-57% against under 0.8% for C, with three samples per point and UIC errors logged on both drivers. Random writes and mixed I/O are at parity (within 1.1%). The case for the driver is architectural (dropping the SCSI midlayer), not proven speed.

**Why tier C:** First-party RFC cover letter from the Samsung author, reported by LWN's mirror of the posting. It states the I/O engine, block size, queue depth, job counts, sample count and the exact tree measured, and the code is public, but the fio job files, CPU, kernel config and compiler are not given and each point has only three samples.

## Use it when

- Evaluating a block-layer-native UFS stack on Qualcomm or Intel PCI UFS hosts for development or research
- You want the reads-heavy, high-queue-depth path without the SCSI midlayer and can tolerate an RFC-quality driver

## Skip it when

- Production devices: timeout recovery, error handling and power management are not implemented yet
- Write-heavy or mixed workloads, where the RFC measured no difference from the C driver
- You need a mainline driver: RUFS depends on Rust abstractions that have not been merged

## How it is fast

RUFS exposes UFS logical units as native blk-mq block devices, the way NVMe does, instead of routing I/O through the SCSI midlayer and ufshcd. It builds the SCSI CDBs inside UFS command UPIUs itself, maps blk-mq tags directly to UFS task tags, completes requests per multi-circular-queue completion queue and returns polled completions in blk-mq batches, so the per-I/O path is shorter than SCSI's.

## What it costs

- Drops the SCSI midlayer's error handling and power management, which RUFS still has to reimplement
- UFS devices appear as new blk-mq devices rather than sd SCSI disks, which changes device naming and tooling
- Needs CONFIG_RUST and a set of out-of-tree Rust kernel abstractions

## Problems with the evidence

- The randread gain comes with a 28-57% coefficient of variation over three samples; the author calls it preliminary
- Both drivers logged platform UIC errors during the measurements
- Measured on an older UFS 2.1 part with single-doorbell (SDB) mode; MCQ was tested only on the QEMU model, without published numbers
- Only 4 KiB io_uring at QD32 was measured; latency, sequential throughput, CPU use and power were not reported
- Measured on the v7.2 tree; the posted RFC was ported to v7.3-rc2 and only compile-tested there

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> This RFC introduces RUFS, a UFS host controller driver that sits directly on the block layer and does not use the SCSI midlayer. UFS logical units are exposed as native blk-mq block devices, the same way NVMe namespaces are. The driver is written in Rust.
>
> — [lwn.net/Articles/1093887/](https://lwn.net/Articles/1093887/)

> On Intel UFS 2.1 hardware, 4 KiB direct io_uring at QD32/job gave these optimized-mode ranges over 1/2/4 jobs (three samples):
>
> — [lwn.net/Articles/1093887/](https://lwn.net/Articles/1093887/)

> randread  read   48.91-61.26  41.56-41.60  +17.6% to +47.4%   randwrite write  8.19-8.30    8.21-8.22    -0.4% to +1.1%   randrw    read   5.26-5.34    5.28-5.38    -0.9% to -0.4%   randrw    write  5.27-5.34    5.29-5.37    -0.8% to -0.5%
>
> — [lwn.net/Articles/1093887/](https://lwn.net/Articles/1093887/)

> RUFS randread had a CV of 28-57%, versus below 0.8% for C. Its apparent gain therefore has low confidence and should be treated as preliminary. Both drivers also logged platform UIC errors. Stable write and mixed points differed by no more than 1.1%.
>
> — [lwn.net/Articles/1093887/](https://lwn.net/Articles/1093887/)

> The v7.2 development version has been exercised with SDB and MCQ on the QEMU UFS model, including ext4 fio workloads and module load/unload cycles. SDB probe and normal I/O have also been exercised on Intel PCI and Qualcomm UFS hardware.
>
> — [lwn.net/Articles/1093887/](https://lwn.net/Articles/1093887/)

> Full timeout recovery, error handling, and power management remain follow-up work.
>
> — [lwn.net/Articles/1093887/](https://lwn.net/Articles/1093887/)

> Map shared blk-mq tags directly to UFS task tags, retain request ownership while commands are in flight, dispatch completion per MCQ completion queue, and return polled completions through the blk-mq completion batch.
>
> — [lwn.net/Articles/1093887/](https://lwn.net/Articles/1093887/)

> The driver depends on Rust block, DMA, IRQ, and platform abstractions that are intentionally excluded from this posting.
>
> — [lwn.net/Articles/1093887/](https://lwn.net/Articles/1093887/)

> Enable the experimental Rust UFS host controller driver. RUFS exposes 	  UFS logical units as native blk-mq block devices without depending on 	  the SCSI midlayer.
>
> — [github.com/SamsungDS/rufs/blob/1fec3019553cd87b4caec22a0a0c60940df8…](https://github.com/SamsungDS/rufs/blob/1fec3019553cd87b4caec22a0a0c60940df8dfad/drivers/rufs/Kconfig)

</details>
