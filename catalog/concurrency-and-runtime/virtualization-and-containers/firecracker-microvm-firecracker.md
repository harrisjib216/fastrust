# Firecracker (microVM monitor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> AWS's Rust microVM monitor: about 3MB of VMM overhead vs QEMU's 131MB and a faster boot, but an independent study found slower teardown erasing most of the gain.

| | |
|---|---|
| **Beats** | QEMU with KVM: QEMU 4.2.0, statically built with a minimal option set, in the Firecracker paper (NSDI 2020); QEMU/KVM, version not stated, in the 2026 Joule Profiler study |
| **Claimed result** | Firecracker paper (NSDI), as summarized by The Morning Paper: VMM memory overhead around 3MB per microVM vs 13MB for Cloud Hypervisor and 131MB for QEMU, 44x less than QEMU (derived from page data); microVMs boot in around 100ms, 150ms including API call processing. Firecracker's specification: VMM memory overhead <= 5 MiB and <= 125 ms from the InstanceStart call to guest /sbin/init. Joule Profiler study (independent), Firecracker/QEMU geometric-mean ratios of RAPL package energy over 50 matched pairs: Nanos unikernel boot 0.46, teardown 3.84, compute 0.98, whole cold start 0.82; Unikraft boot 0.69, teardown 29.1, cold start 0.95; in the paper's words Firecracker "still saves 18% on Nanos, but only 5% on Unikraft". Nanvix study (independent), Linux guest, cold start to first HTTP reply: Firecracker p50 1055.05 ms vs Cloud Hypervisor 1047.55 ms |
| **Workload** | Firecracker paper: VMM memory overhead per microVM, and boot time from the start API call to guest init. Joule Profiler: serverless workers in Nanos or Unikraft unikernels on QEMU/KVM or Firecracker, one cold start per run (boot, one job from a queue, teardown), ten Benchmarks Game programs in five language runtimes, each run pinned to one core of one socket, energy read per phase from RAPL. Nanvix: a Rust HTTP echo server; time from sending the request to the reply with no instance running, including environment and network-device setup. |
| **Metric** | memory overhead; boot and teardown cost (energy); cold-start latency |
| **Hardware** | Firecracker paper: EC2 m5d.metal, two Xeon Platinum 8175M. Joule Profiler: two Intel Xeon Gold 6126 (12 cores each), 192 GB RAM, bare metal. Nanvix: bare-metal two-socket Intel Xeon, ten cores per socket, hyperthreading and frequency scaling off, 32 GiB |
| **OS** | Joule Profiler: Debian 12.11, kernel 6.1.0-44. Nanvix: Ubuntu 24.04, kernel 6.8.0-90-generic |
| **Toolchain** | Firecracker v0.20.0 and QEMU 4.2.0 in the 2020 paper; Firecracker v1.12.0 and Cloud Hypervisor v45.0 in the Nanvix study; versions not stated in the Joule Profiler study |
| **Measured** | 2026-09 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux hosts with KVM on x86_64 and aarch64; guests are Linux (and OSv) with a reduced virtio device set |
| **Install** | Download a release binary (firecracker and jailer) from GitHub releases and drive it through its REST API socket, or use it through firecracker-containerd or Kata Containers; not published as a crate |
| **Links** | [repository](https://github.com/firecracker-microvm/firecracker) · [documentation](https://github.com/firecracker-microvm/firecracker/tree/main/docs) · [benchmark](https://arxiv.org/html/2609.37531v1) |

## Verdict

The memory claim holds: Firecracker's own paper measured about 3MB of VMM overhead per microVM against 131MB for QEMU. The speed claim holds only for boot. An independent 2026 study found Firecracker's boot phase cost 0.46x and 0.69x of QEMU's for two unikernels, but its teardown cost 3.84x and 29.1x as much, so a whole cold start came out only 18% and 5% cheaper. With a full Linux guest, a 2026 paper measured about a second to the first HTTP reply on both Firecracker and Cloud Hypervisor.

**Why tier B:** The Joule Profiler and Nanvix papers are independent of AWS and state their hardware, kernel and method, with 50 matched pairs per Firecracker/QEMU contrast in the former; neither states the QEMU version or its machine type. The memory numbers are first-party and quoted here from a summary of the paper, whose own text is only in a PDF.

## Use it when

- You pack many small, short-lived VMs per host, as Lambda does, where a few MB of VMM overhead per VM instead of QEMU's 131MB adds up
- Boot latency is what users see: the independent study's boot phase cost 0.46x to 0.69x of QEMU's
- Your guests need only virtio network and block devices and a serial console

## Skip it when

- You need GPUs, USB, live migration across hosts or Windows guests, which Firecracker leaves out; PCI passthrough with VFIO is only in the unreleased main branch as of December 2026
- Total cost per cold start matters more than latency: teardown cost 3.84x to 29.1x QEMU's in the independent study, cutting the whole-lifecycle saving to 5% to 18%
- Block I/O is the bottleneck: the Firecracker paper measured about 13,000 IOPS on hardware capable of 340,000

## How it is fast

Firecracker replaces QEMU as the user-space half of KVM with a much smaller monitor: no BIOS, virtio network and block devices over MMIO by default, a serial console and a few legacy devices (an optional PCI transport arrived later). It boots an uncompressed kernel straight into 64-bit mode, so there is little firmware or device probing before the guest kernel runs, and the small monitor process is what keeps per-VM memory overhead to a few megabytes. Teardown is the exception: the independent study found destroying a Firecracker VM took far more energy than destroying a QEMU one.

## What it costs

- A deliberately small device model: no GPU or USB devices and no BIOS boot
- Block I/O well below the hardware's capability in the paper's measurement
- Driven through a REST API and its jailer rather than a QEMU-style command line, so tooling built for QEMU or libvirt does not carry over

## Problems with the evidence

- The 3MB vs 131MB memory figures come from AWS's own 2020 paper with Firecracker v0.20.0 and QEMU 4.2.0; the paper's text is only a PDF, so they are quoted from a summary
- An independent 2021 Middleware paper (van Rijn and Rellermeyer, arXiv 2110.11462, PDF only) measured end-to-end process time and found Firecracker the slowest of three hypervisors to boot a Linux guest, with Cloud Hypervisor fastest; it argued the Firecracker paper's pre-configured boot timing leaves out work before the kernel starts
- The Joule Profiler ratios are of RAPL energy per phase, not wall time, with unikernel guests; the paper reads the boot ratios as Firecracker booting 2.2x and 1.5x faster
- Neither 2026 study states the QEMU machine type, which matters: QEMU's microvm machine type and a minimal BIOS change its boot time
- With a full Linux guest the guest kernel and network setup dominate: the Nanvix study measured about one second to first reply on both Firecracker and Cloud Hypervisor

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Firecracker MicroVMs boot in around 100ms, 150ms if you also include the API call processing time.
>
> — [blog.acolyer.org/2020/03/02/firecracker/](https://blog.acolyer.org/2020/03/02/firecracker/)

> The memory overhead is very low, at around 3MB per MicroVM (compared to 13MB for Cloud Hypervisor, and 131MB for QEMU).
>
> — [blog.acolyer.org/2020/03/02/firecracker/](https://blog.acolyer.org/2020/03/02/firecracker/)

> The current weakness of Firecracker is block IO performance. Firecracker (and Cloud Hypervisor) is limited to around 13,000 IOPS (52 MB/s at 4kB), whereas the same hardware is capable of over 340,000 read IOPS (1GB/s at 4kB).
>
> — [blog.acolyer.org/2020/03/02/firecracker/](https://blog.acolyer.org/2020/03/02/firecracker/)

> Firecracker's virtual machine manager threads have a memory overhead      `<= 5 MiB`.
>
> — [github.com/firecracker-microvm/firecracker/blob/90f750c9a2cf77a1857…](https://github.com/firecracker-microvm/firecracker/blob/90f750c9a2cf77a1857f70b997de928da6e315e3/SPECIFICATION.md)

> It takes `<= 125 ms` to go from receiving the Firecracker InstanceStart API      call to the start of the Linux guest user-space `/sbin/init` process.
>
> — [github.com/firecracker-microvm/firecracker/blob/90f750c9a2cf77a1857…](https://github.com/firecracker-microvm/firecracker/blob/90f750c9a2cf77a1857f70b997de928da6e315e3/SPECIFICATION.md)

> Firecr. / QEMU (Nanos) 50 0.82 ∗∗∗ 0.46 ∗∗∗ 3.84 ∗∗∗ 0.98 ∗∗∗ Firecr. / QEMU (Unikraft) 50 0.95 ∗∗ 0.69 ∗∗∗ 29.1 ∗∗∗
>
> — [arxiv.org/html/2609.37531v1](https://arxiv.org/html/2609.37531v1)

> For latency, only the boot matters, and Firecracker wins clearly on both unikernels. For energy, the teardown also counts: Firecracker still saves 18% on Nanos, but only 5% on Unikraft, several times less than the boot alone suggests.
>
> — [arxiv.org/html/2609.37531v1](https://arxiv.org/html/2609.37531v1)

> Because unikernels require hardware virtualization, we evaluated two hypervisors : QEMU with KVM, representing traditional hardware virtualization, and Firecracker, which implements a minimalist microVM model designed for serverless environments.
>
> — [arxiv.org/html/2609.37531v1](https://arxiv.org/html/2609.37531v1)

> The node is equipped with two Intel Xeon Gold 6126 processors (12 cores each, x86_64) and 192 GB of RAM, and runs Debian 12.11 (kernel 6.1.0-44)
>
> — [arxiv.org/html/2609.37531v1](https://arxiv.org/html/2609.37531v1)

> Firecracker 1055.05 1097.50 37.76x Cloud Hypervisor 1047.55 1069.77 37.49x
>
> — [arxiv.org/html/2604.11669v1](https://arxiv.org/html/2604.11669v1)

> Firecracker v1.12.0 (FC), CloudHypervisor v45.0 (CLH)
>
> — [arxiv.org/html/2604.11669v1](https://arxiv.org/html/2604.11669v1)

> Our server has 32 GiB of memory, two NUMA regions, and runs Ubuntu 24.04 with the 6.8.0-90-generic kernel.
>
> — [arxiv.org/html/2604.11669v1](https://arxiv.org/html/2604.11669v1)

</details>
