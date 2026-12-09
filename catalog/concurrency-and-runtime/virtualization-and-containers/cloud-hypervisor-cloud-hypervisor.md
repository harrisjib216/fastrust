# Cloud Hypervisor (Rust VMM)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 AND BSD-3-Clause` · 🟢 active

> Rust VMM on KVM or MSHV with about a tenth of QEMU's per-VM memory overhead in a 2020 measurement; no current HTML benchmark shows it faster than QEMU.

| | |
|---|---|
| **Beats** | QEMU with KVM: QEMU 4.2.0 in the Firecracker paper's 2020 measurement; QEMU as a Kata Containers backend (version not stated) in Edera's 2025 comparison |
| **Claimed result** | Firecracker paper (NSDI), as summarized by The Morning Paper: VMM memory overhead around 13MB per VM for Cloud Hypervisor vs 131MB for QEMU and 3MB for Firecracker, so 10x less than QEMU (derived from page data). Edera, Kata Containers with clh, cloud hypervisor, dragonball and qemu backends: CPU, memory and syscall results "very similar". Nanvix study, cold start of a Linux guest to the first HTTP reply: Cloud Hypervisor v45.0 p50 1047.55 ms vs Firecracker 1055.05 ms; from a snapshot, Cloud Hypervisor 41.44 ms vs Firecracker 69.45 ms |
| **Workload** | Firecracker paper: VMM memory overhead per microVM. Edera: sysbench CPU and memory, perf-bench memory and system-call microbenchmarks inside Kata Containers guests with each hypervisor backend. Nanvix: a Rust HTTP echo server, timed from request to reply with no running instance, booting Linux from scratch or restoring a generic OS snapshot. |
| **Metric** | memory overhead; guest CPU, memory and syscall performance; cold-start latency |
| **Hardware** | Firecracker paper: EC2 m5d.metal (two Xeon Platinum 8175M). Nanvix: bare-metal two-socket Intel Xeon, ten cores per socket, hyperthreading and frequency scaling off, 32 GiB. Edera: not stated in the appendix |
| **OS** | Nanvix: Ubuntu 24.04, kernel 6.8.0-90-generic |
| **Toolchain** | QEMU 4.2.0 and an early 2019-2020 Cloud Hypervisor in the Firecracker paper; Cloud Hypervisor v45.0 and Firecracker v1.12.0 in the Nanvix study |
| **Measured** | 2026-04 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux hosts with KVM, or the Microsoft Hypervisor (MSHV); x86-64 and AArch64, with experimental riscv64; Linux and Windows guests |
| **Install** | Download a static release binary (cloud-hypervisor and ch-remote) from GitHub releases, or use it as a Kata Containers backend; not published as a crate |
| **Links** | [repository](https://github.com/cloud-hypervisor/cloud-hypervisor) · [documentation](https://github.com/cloud-hypervisor/cloud-hypervisor/tree/main/docs) · [benchmark](https://arxiv.org/html/2604.11669v1) |

## Verdict

The one published number against QEMU is memory: the Firecracker team measured about 13MB of VMM overhead per VM for an early Cloud Hypervisor against 131MB for QEMU, 10x less (derived from page data). For speed there is no text-form number against QEMU in an HTML source; inside Kata Containers an independent team found Cloud Hypervisor and QEMU guests performed very similarly, and with a Linux guest a 2026 paper measured Cloud Hypervisor's cold start at about a second, level with Firecracker.

**Why tier B:** All the measurements are by parties independent of the Cloud Hypervisor project: AWS's Firecracker team (a competing VMM, quoted from a summary because the paper is a PDF), Edera (charts only, with a one-line conclusion) and the Nanvix authors (hardware, kernel and versions stated). None is a Cloud Hypervisor vs QEMU benchmark with public code.

## Use it when

- You run many cloud VMs per host and per-VM monitor overhead matters: about 13MB against QEMU's 131MB in the Firecracker paper's measurement
- You want a smaller, memory-safe VMM than QEMU but still need PCI, hotplug, VFIO or live migration, which Firecracker lacks or added only recently
- You restore VMs from snapshots: the Nanvix study measured 41.44 ms to first reply from a snapshot against 69.45 ms for Firecracker

## Skip it when

- You expect guests to run faster than on QEMU: inside Kata Containers an independent comparison found the backends' CPU, memory and syscall results very similar
- You boot a full Linux guest per request: guest kernel and network setup dominate, about a second for both Cloud Hypervisor and Firecracker in the Nanvix study
- You need legacy devices, 32-bit guests or architectures QEMU emulates

## How it is fast

Like Firecracker, which shares the rust-vmm crates with it, Cloud Hypervisor implements only paravirtualized (virtio) devices, 64-bit guests and modern firmware or direct kernel boot, with no legacy device emulation. A smaller monitor process means less memory per VM and less to initialize at boot. Unlike Firecracker it keeps PCI, device hotplug, VFIO passthrough and live migration, so it sits between Firecracker's minimalism and QEMU's breadth.

## What it costs

- Supports fewer devices, architectures and guest types than QEMU
- Configured through its own command line and REST API (ch-remote), not QEMU's or libvirt's interfaces, though libvirt has a Cloud Hypervisor driver
- Block I/O in the Firecracker paper's measurement topped out far below the hardware, like Firecracker's

## Problems with the evidence

- The only number against QEMU is AWS's 2020 measurement of an early Cloud Hypervisor, quoted from a summary because the paper is a PDF; Cloud Hypervisor is now at v55
- The Firecracker paper also reported Cloud Hypervisor booting about twice as fast as QEMU, and an independent 2021 Middleware paper (arXiv 2110.11462) found Cloud Hypervisor the fastest of three hypervisors to boot, but both are PDF-only and cannot be quoted here
- Edera's backend comparison is in charts with only a one-sentence conclusion, and does not state versions or the QEMU machine type
- The Nanvix authors patched Cloud Hypervisor for lazy snapshot loading in their own system; the baseline rows use upstream v45.0

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> The memory overhead is very low, at around 3MB per MicroVM (compared to 13MB for Cloud Hypervisor, and 131MB for QEMU).
>
> — [blog.acolyer.org/2020/03/02/firecracker/](https://blog.acolyer.org/2020/03/02/firecracker/)

> Firecracker (and Cloud Hypervisor) is limited to around 13,000 IOPS (52 MB/s at 4kB), whereas the same hardware is capable of over 340,000 read IOPS (1GB/s at 4kB).
>
> — [blog.acolyer.org/2020/03/02/firecracker/](https://blog.acolyer.org/2020/03/02/firecracker/)

> We tested clh, cloud hypervisor, dragonball, and qemu. We found the results to be very similar, with Dragonball performing slightly better in a few cases. The CPU, memory, and syscall performance from this comparison are shown in fig.
>
> — [arxiv.org/html/2501.04580v2](https://arxiv.org/html/2501.04580v2)

> Firecracker 1055.05 1097.50 37.76x Cloud Hypervisor 1047.55 1069.77 37.49x
>
> — [arxiv.org/html/2604.11669v1](https://arxiv.org/html/2604.11669v1)

> CloudHypervisor-S 41.44 118.23 5.71x Firecracker-S 69.45 83.77 9.56x
>
> — [arxiv.org/html/2604.11669v1](https://arxiv.org/html/2604.11669v1)

> Firecracker v1.12.0 (FC), CloudHypervisor v45.0 (CLH)
>
> — [arxiv.org/html/2604.11669v1](https://arxiv.org/html/2604.11669v1)

> Our server has 32 GiB of memory, two NUMA regions, and runs Ubuntu 24.04 with the 6.8.0-90-generic kernel.
>
> — [arxiv.org/html/2604.11669v1](https://arxiv.org/html/2604.11669v1)

> We had to patch CloudHypervisor to load the snapshot lazily, as we found that the upstream version did not have support for this feature crucial to achieve high density and low start-up times.
>
> — [arxiv.org/html/2604.11669v1](https://arxiv.org/html/2604.11669v1)

> - Runs on KVM or MSHV - Minimal emulation - Low latency - Low memory footprint
>
> — [github.com/cloud-hypervisor/cloud-hypervisor/blob/97cce5ec94c7e15c7…](https://github.com/cloud-hypervisor/cloud-hypervisor/blob/97cce5ec94c7e15c74cbbae4f0489da2a3249ea3/README.md)

</details>
