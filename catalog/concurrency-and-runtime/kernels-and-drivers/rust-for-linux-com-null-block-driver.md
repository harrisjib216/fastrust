# rnull (Rust null block driver for Linux)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Operating-system kernels and drivers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (safe Rust in the driver; unsafe code confined to the kernel's block-layer abstractions)` · `GPL-2.0` · 🟢 active

> Rust rewrite of Linux's null_blk test block device. It is not faster: fio runs put it level with the C driver, within noise.

| | |
|---|---|
| **Beats** | The C null_blk driver in Linux (drivers/block/null_blk), configured to the same modes: memory-backed, blk-mq, direct completion, scheduler none |
| **Claimed result** | RFC: "between 6.8 and -11.8 percent with an average of 0.2 percent better for reads" and "16.8 to -4.5 percent with an average of 0.9 percent better" for writes, over 432 fio configurations. RFC v2: "the mean of the difference is -2.5%, with individual configurations showing [-10%;30%] difference in IO/s". Project page, on an early round run on an i5-12600: "less than 2% difference" in most cases |
| **Workload** | fio with the psync engine, 30-second runs, workers pinned to separate cores, against a 4 GiB memory-backed device with 4 KiB logical blocks, irqmode 0, blk-mq, hw_queue_depth 256 and the none scheduler. Random and sequential reads, writes and mixed read/write at block sizes from 4 KiB to 8 MiB with 1-3 jobs in the RFC; later rounds use random reads and writes at queue depths 1-128, block sizes up to 16 MiB and 1-6 threads. |
| **Metric** | IOPS, Rust relative to C ((Rust - C) / C) |
| **Hardware** | Intel Core i5-12600 workstation running the drivers in a qemu/kvm guest (2023 RFC); AMD Ryzen 5 7600, 32 GB DDR5 on one channel, bare metal (2024-2026 rounds) |
| **OS** | Linux rust-next for 6.4 (RFC); NixOS 24.05 and 24.11 hosts for later rounds |
| **Toolchain** | Not stated |
| **Measured** | 2023-05-03 |
| **Last commit** | 2026-09-29 |
| **Platforms** | Linux with CONFIG_RUST; a subset is in mainline (drivers/block/rnull, since 6.11), and the full-featured version is an 83-patch series under review |
| **Install** | CONFIG_BLK_DEV_RUST_NULL in mainline for the basic driver; for the full feature set, build the author's rnull branch on git.kernel.org |
| **Links** | [repository](https://git.kernel.org/pub/scm/linux/kernel/git/a.hindborg/linux.git) · [documentation](https://rust-for-linux.com/null-block-driver) · [benchmark](https://lore.kernel.org/rust-for-linux/20230503090708.2524310-1-nmi@metaspace.dk/) |

## Verdict

The claim is parity, not speed, and every published round supports it. The May 2023 RFC ran 432 fio configurations. Rust averaged 0.2% more IOPS than C on reads and 0.9% more on writes, with single configurations ranging from -11.8% to +16.8%. The March 2024 RFC v2 put the mean difference at -2.5%, with single configurations from -10% to +30%. The project page says most September 2023 results were within 2%. Its later charts, run on bare metal from 2024 to 2026, are images only. The 6.19-rc5 chart shows Rust at or above C in most configurations. The page itself warns that these results may mislead because the samples are not normally distributed.

**Why tier C:** First-party (the driver's author). The RFC gives the fio engine, run length, null_blk parameters, CPU and VM setup and an average over 432 configurations. Later rounds state the hardware and sampling (40 samples, t-distribution intervals) but publish only plots. No compiler versions are given.

## Use it when

- You are writing a Rust block driver and want a working blk-mq reference implementation
- You test the block layer with a null device and want a memory-safe one, without giving up throughput

## Skip it when

- You need every null_blk feature on a mainline kernel today: mainline has a subset, and the rest is still under review
- You want a faster null device: the published means are within a few percent of C either way

## How it is fast

It doesn't try to be faster. A null block device does almost no work per request, so the benchmark mostly measures the overhead of the Rust block-layer abstractions (request lifetime tracking, tag sets, memory backing through an XArray). Those turn out to cost about the same as the C paths they wrap.

## What it costs

- Needs a kernel built with Rust support
- Mainline rnull lacks many null_blk options until the full series lands

## Problems with the evidence

- The 2023 RFC ran inside a VM, and its author called the spread possibly noisy
- The 2024-2026 results are plots without tabulated numbers, and the project page warns they may be misleading because the samples are not normally distributed
- The early comparisons covered only the features implemented at the time (memory backing, direct completion, blk-mq)
- null_blk is a test device, so these numbers measure driver-framework overhead, not storage performance
- The one independent run, posted to the RFC thread in July 2023 by Yexuan Yang (BUPT; RFL kernel on Ubuntu, 4 KiB psync random reads, one job), measured C null_blk at 124.7k IOPS against 67.7k for rnull, with other I/O types closer; the driver's author reran that configuration with Rust 0.28% and 5.75% ahead (with and without prefilled data) and pointed to setup differences such as prefilling and the random generator, and the thread has no further reply from the tester.

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-10</summary>

> The driver performs similarly to the C driver for the implemented features, see table below [5].
>
> — [lore.kernel.org/rust-for-linux/20230503090708.2524310-1-nmi@metaspa…](https://lore.kernel.org/rust-for-linux/20230503090708.2524310-1-nmi@metaspace.dk/)

> Over the 432 benchmark configurations, the relative performance of the Rust driver to the C driver (in terms of IOPS) is between 6.8 and -11.8 percent with an average of 0.2 percent better for reads. For writes the span is 16.8 to -4.5 percent with an average of 0.9 percent better.
>
> — [lore.kernel.org/rust-for-linux/20230503090708.2524310-1-nmi@metaspa…](https://lore.kernel.org/rust-for-linux/20230503090708.2524310-1-nmi@metaspace.dk/)

> C null_blk is configured to match the implemented modes of the Rust driver: `blocksize` is set to 4 KiB, `completion_nsec` to 0, `irqmode` to 0 (IRQ_NONE), `queue_mode` to 2 (MQ), `hw_queue_depth` to 256 and `memory_backed` to 1.
>
> — [lore.kernel.org/rust-for-linux/20230503090708.2524310-1-nmi@metaspa…](https://lore.kernel.org/rust-for-linux/20230503090708.2524310-1-nmi@metaspace.dk/)

> These measurements are made using 30 second runs of `fio` with the `PSYNC` IO engine with workers pinned to separate CPU cores. The measurements are done inside a virtual machine (qemu/kvm) on an Intel Alder Lake workstation (i5-12600).
>
> — [lore.kernel.org/rust-for-linux/20230503090708.2524310-1-nmi@metaspa…](https://lore.kernel.org/rust-for-linux/20230503090708.2524310-1-nmi@metaspace.dk/)

> Given the relatively large spread in these numbers, it is possible that there is quite a bit of noise in the results.
>
> — [lore.kernel.org/rust-for-linux/20230503090708.2524310-1-nmi@metaspa…](https://lore.kernel.org/rust-for-linux/20230503090708.2524310-1-nmi@metaspace.dk/)

> In general across all of the benchmark configurations, the mean of the difference is -2.5%, with individual configurations showing [-10%;30%] difference in IO/s.
>
> — [lore.kernel.org/rust-for-linux/20240313110515.70088-1-nmi@metaspace…](https://lore.kernel.org/rust-for-linux/20240313110515.70088-1-nmi@metaspace.dk/)

> In most cases there is less than 2% difference between the Rust and C drivers.
>
> — [rust-for-linux.com/null-block-driver](https://rust-for-linux.com/null-block-driver)

> Please note that the performance measurements on this page might be misleading due to the results not being normally distributed.
>
> — [rust-for-linux.com/null-block-driver](https://rust-for-linux.com/null-block-driver)

> AMD Ryzen 5 7600
>
> — [rust-for-linux.com/null-block-driver](https://rust-for-linux.com/null-block-driver)

> Plot shows (mean_iops_r - mean_iops_c) / mean_iops_c
>
> — [rust-for-linux.com/null-block-driver](https://rust-for-linux.com/null-block-driver)

> The driver is implemented entirely in safe Rust, with all unsafe code fully contained in the abstractions that wrap the C APIs.
>
> — [rust-for-linux.com/null-block-driver](https://rust-for-linux.com/null-block-driver)

> This series aims to bring the feature set of the Rust null block driver on par with that of the C null_blk driver.
>
> — [lore.kernel.org/rust-for-linux/20260609-rnull-v6-19-rc5-send-v2-0-8…](https://lore.kernel.org/rust-for-linux/20260609-rnull-v6-19-rc5-send-v2-0-82c7404542e2@kernel.org/)

> Specifically, for `randread`, the C driver had a bandwidth of 487MiB/s and IOPS of 124.7k, while the Rust driver had a bandwidth of 264MiB/s and IOPS of 67.7k. However, for other I/O types, the performance of the C and Rust drivers was more similar.
>
> — [lore.kernel.org/rust-for-linux/2B3CA5F1CCCFEAB2+20230727034517.GB12…](https://lore.kernel.org/rust-for-linux/2B3CA5F1CCCFEAB2+20230727034517.GB126117@1182282462@bupt.edu.cn/)

> For the case where the drive is empty Rust null_block performs 5.75 percent better than C null_block.
>
> — [lore.kernel.org/rust-for-linux/87r0oop176.fsf@metaspace.dk/](https://lore.kernel.org/rust-for-linux/87r0oop176.fsf@metaspace.dk/)

> Did you prepare the volumes with data in your experiment?
>
> — [lore.kernel.org/rust-for-linux/87r0oop176.fsf@metaspace.dk/](https://lore.kernel.org/rust-for-linux/87r0oop176.fsf@metaspace.dk/)

</details>
