# rnvme (Rust PCI NVMe driver for Linux)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Operating-system kernels and drivers](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `GPL-2.0` · 🟡 stale

> Out-of-tree Rust NVMe driver for Linux, built to prove Rust's fitness for fast drivers. Not faster: level with C, up to 6% slower on tiny I/O.

| | |
|---|---|
| **Beats** | The C PCI NVMe driver in Linux (drivers/nvme/host/pci.c), on the same drives and kernel |
| **Claimed result** | Project's analysis: "For 4 KiB block size, the Rust NVMe driver performs similar to the C driver"; "For 512 B block size, the C driver outperforms the Rust driver by up to 6%" (Rust slower when compute-bound). Later rounds are plots of (R - C) / C only |
| **Workload** | fio's t/io_uring and fio random reads against NVMe drives at block sizes from 512 B to 16 MiB and queue depths 1-128. The LPC 2022 runs used IRQ-driven and polled I/O in a 2-vCPU KVM guest with PCI pass-through; later rounds run on bare metal. |
| **Metric** | IOPS, Rust relative to C |
| **Hardware** | Dell PowerEdge R6525, one EPYC 7313 (16 cores), 128 GB, 3x Intel Optane P5800X (January 2023); Intel Core i5-12600 with an Intel Optane MEMPEK1W016GA (2023); AMD Ryzen 5 7600, 32 GB DDR5, Samsung 990 Pro 1 TB (2024-2025) |
| **OS** | Debian bullseye with Linux 5.19 (January 2023); Debian Bullseye userspace, then NixOS 23.11-24.11 for later rebases |
| **Toolchain** | Not stated; the page notes that some 2023 results used an unpublished build patch to enable LTO |
| **Measured** | 2023-01 |
| **Last commit** | 2025-06-19 |
| **Platforms** | Linux x86_64 with CONFIG_RUST; out of tree only, on the author's rnvme branches |
| **Install** | Build the author's rnvme-v6.15 branch from git.kernel.org; the driver is not in mainline and the page says it is not suitable for general use |
| **Links** | [repository](https://git.kernel.org/pub/scm/linux/kernel/git/a.hindborg/linux.git) · [documentation](https://rust-for-linux.com/nvme-driver) · [benchmark](https://rust-for-linux.com/nvme-driver) |

## Verdict

The project claims performance comparable to C and admits where it falls short, and its measurements bear that out. In its January 2023 analysis, Rust matched C at 4 KiB, where the drives limit bandwidth. At 512 B, where the CPU is the limit, C was faster by up to 6%. The later rounds, from 2023 to the 6.15 rebase in 2025, are published only as charts. The 6.15 chart has single-core random reads within about 3% of C either way. It is not faster than C, and the project says the driver is not ready for general use.

**Why tier D:** First-party, with the hardware stated for each round. The only number given as text is the directional "up to 6%"; every other result is a plot. The fio command lines appear only in the LPC 2022 slides, which are a PDF.

## Use it when

- You are developing Rust block or PCI abstractions for Linux and want a high-performance reference driver
- You are studying what safe Rust costs in a latency-critical driver

## Skip it when

- Any production use: the driver lives out of tree, and its page says it is not currently suitable for general use
- You want more IOPS than the C driver gives

## How it is fast

Its job is to match C, not beat it. It plugs into the same blk-mq multiqueue framework with per-CPU submission and completion queues, supports polled completion, and wraps the PCI, DMA and blk-mq C APIs in thin Rust abstractions. When I/O sizes are large enough for the drive to be the bottleneck, any extra per-request work in Rust is hidden. At 512 B the CPU becomes the bottleneck, and there the Rust driver's higher overhead shows.

## What it costs

- Out of tree, with a force-pushed branch that is rebased without notice
- The January 2023 work items still listed device removal and the sysfs nodes nvme-cli needs as missing

## Problems with the evidence

- The only text figure (C up to 6% faster at 512 B) is from January 2023; later rounds are charts without tables
- The page says the September and November 2023 LTO results needed an unpublished build-system patch
- The branch has not been rebased since Linux 6.15 (June 2025)

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> For 4 KiB block size, the Rust NVMe driver performs similar to the C driver. For this configuration the target drive is bandwidth limited.
>
> — [rust-for-linux.com/nvme-driver](https://rust-for-linux.com/nvme-driver)

> For 512 B block size, the C driver outperforms the Rust driver by up to 6%. In this configuration the drive is not bandwidth limited, but the benchmark becomes compute limited. The Rust driver has a higher overhead and thus performs worse.
>
> — [rust-for-linux.com/nvme-driver](https://rust-for-linux.com/nvme-driver)

> Dell PowerEdge R6525
>
> — [rust-for-linux.com/nvme-driver](https://rust-for-linux.com/nvme-driver)

> 3x P5800x 16GT/s x4 7.88 GB/s (PCIe 4)
>
> — [rust-for-linux.com/nvme-driver](https://rust-for-linux.com/nvme-driver)

> The purpose of the driver is to provide a vehicle for development of safe Rust abstractions and to prove feasibility of Rust as an implementation language for high performance device drivers.
>
> — [rust-for-linux.com/nvme-driver](https://rust-for-linux.com/nvme-driver)

> The driver is not currently suitable for general use.
>
> — [rust-for-linux.com/nvme-driver](https://rust-for-linux.com/nvme-driver)

> where C is IO/s for the C driver and R is IO/s for the Rust driver. Thus, negative means the C driver is faster while positive means the Rust driver is faster.
>
> — [rust-for-linux.com/nvme-driver](https://rust-for-linux.com/nvme-driver)

> LTO results are enabled by a build system patch (a hack) that was not yet published.
>
> — [rust-for-linux.com/nvme-driver](https://rust-for-linux.com/nvme-driver)

> 6.15 Rebase Performance ( rnvme-v6.15 )
>
> — [rust-for-linux.com/nvme-driver](https://rust-for-linux.com/nvme-driver)

</details>
