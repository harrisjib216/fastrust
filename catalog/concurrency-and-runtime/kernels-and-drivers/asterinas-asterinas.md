# Asterinas (Linux ABI-compatible framekernel OS in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Operating-system kernels and drivers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (unsafe code confined to the OSTD framework; the kernel services are safe Rust)` · `MPL-2.0` · 🟢 active

> Linux-compatible OS kernel in Rust with a small unsafe core. It is not faster than Linux overall: level on microbenchmarks, mixed on applications, one vCPU only.

| | |
|---|---|
| **Beats** | Linux, run as the guest kernel in the same single-vCPU QEMU/KVM VM: Linux 5.15 in the USENIX ATC '25 paper and Linux 6.16.0 in the nightly benchmark CI, both with mitigations=off and huge pages disabled |
| **Claimed result** | Paper: "Asterinas delivers performance on par with Linux"; README: "performance that matches Linux—and in some scenarios, exceeds it". Paper, normalized to Linux 5.15 (above 1 = Asterinas better): LMbench geometric mean 1.08, Nginx 1.17 (22,912 vs 19,227 rps at 4096-byte files, 19% higher), Redis 1.31 (GET 218,670 vs 155,994 rps, 40.2% higher), SQLite speedtest1 0.85 with VACUUM at 72% of Linux. Nightly CI against Linux 6.16.0: getppid 0.1353 µs on Asterinas vs 0.0871 µs on Linux; of the 48 LMbench jobs in the latest run, Asterinas ahead on 25 and behind on 23 (derived from page data) |
| **Workload** | LMbench system-call microbenchmarks (process, memory, IPC, file system, network); Nginx 1.26.2 serving 4-64 KB files over virtio-net with vhost; Redis 7.0.15 with redis-benchmark; SQLite 3.46.1 speedtest1 (size 1000) on ext2 over virtio-blk. Each OS is a guest in a QEMU/KVM VM with one vCPU, and LMbench results are averaged over ten runs. |
| **Metric** | normalized performance: throughput as Asterinas/Linux, latency as Linux/Asterinas; per-job latency or bandwidth in the nightly CI |
| **Hardware** | Intel Core i7-10700, 32 GB, Intel SSDPEKNW512G8 (paper); not stated for the nightly CI |
| **OS** | Ubuntu 22.04 host (Linux 6.8.0) with QEMU 9.1.0; guests Asterinas vs Linux 5.15 (paper) or Linux 6.16.0 (nightly CI) |
| **Toolchain** | Rust nightly-2025-02-01 (artifact repository's rust-toolchain.toml) |
| **Measured** | 2025-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | x86-64 (tier 1), x86-64 under Intel TDX and RISC-V 64 (tier 2), LoongArch 64 (tier 3); mainly as a VM guest |
| **Install** | Clone the repository and build inside the project's Docker image with make; it boots in QEMU/KVM and can run unmodified Linux binaries |
| **Links** | [repository](https://github.com/asterinas/asterinas) · [documentation](https://asterinas.github.io/book/) · [benchmark](https://arxiv.org/html/2506.03876v1) |

## Verdict

The paper's own numbers support parity on its setup, not a general claim of matching or beating Linux. Normalized to Linux, LMbench scores 1.08, Nginx 1.17 and Redis 1.31 (GET 40.2% faster), but SQLite speedtest1 scores 0.85, with one test at 72% of Linux. The setup also favours Asterinas. Every run uses one vCPU, and Linux runs with mitigations and huge pages turned off. The baseline is Linux 5.15. The paper says some network wins come from smoltcp, which has no TCP congestion control. The project's nightly CI now runs the same VM setup against Linux 6.16. Its latest LMbench run is evenly split: Asterinas ahead on 25 jobs and behind on 23. getppid takes 0.1353 µs against Linux's 0.0871. A few jobs are extreme outliers in both directions (TCP loopback connect 22x faster, small-packet virtio TCP bandwidth near zero), which look more like missing features or measurement problems than kernel speed.

**Why tier A:** The paper states the host CPU, memory, SSD, host OS, QEMU version, guest VM configuration and Linux baseline version. Its artifact repository publishes the scripts and pins the Rust toolchain (nightly-2025-02-01). The nightly comparison scripts are in the main repository. Both are first-party, and the CI machine's hardware is not stated.

## Use it when

- You want a Linux-ABI kernel whose memory-safety trusted base is a small unsafe framework (about 14% of the code), for example in confidential VMs
- You are researching Rust OS design and want Linux comparisons that are rerun every night

## Skip it when

- You need multi-core scaling or Linux's breadth of drivers and features: every published comparison uses one vCPU
- You are hoping for a faster Linux: across the published results it trades wins and losses

## How it is fast

Where it beats Linux, it usually does so by doing less. It is a young kernel with short code paths, it pools DMA mappings to keep IOMMU overhead low, and its smoltcp network stack has no congestion control, which the paper says makes some TCP tests faster than Linux. It is slower where Linux has years of tuning, such as small pwrite64 calls, filename lookup and the null system call.

## What it costs

- Supports a subset of Linux (240+ system calls), mainly on virtual machines
- Builds on a pinned nightly Rust toolchain

## Problems with the evidence

- All comparisons run both kernels as single-vCPU QEMU/KVM guests, with Linux's CPU mitigations and huge pages turned off
- The paper's baseline is Linux 5.15, and it says some wins come from missing features, such as smoltcp's lack of congestion control
- The nightly CI data changes every day; the 25/23 split and the getppid figure are from the run on the commit of 2026-12-08
- Some nightly jobs show implausible ratios (TCP connect 22x faster, small-packet virtio TCP bandwidth at about 0.3% of Linux), which suggest functional differences rather than speed

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> Asterinas delivers performance on par with Linux
>
> — [arxiv.org/html/2506.03876v1](https://arxiv.org/html/2506.03876v1)

> The experiments are performed on a machine with an Intel i7-10700 processor, 32GB of memory, and an Intel SSDPEKNW512GB solid state drive. The system software on the machine includes Ubuntu 22.04 (Linux version 6.8.0) and QEMU 9.1.0.
>
> — [arxiv.org/html/2506.03876v1](https://arxiv.org/html/2506.03876v1)

> For comparison with Asterinas, we use Linux kernel version 5.15 as the baseline. Some Linux features that are missing in Asterinas, including CPU mitigations (mitigations=off) and huge pages (hugepages=0), are disabled to ensure fairness.
>
> — [arxiv.org/html/2506.03876v1](https://arxiv.org/html/2506.03876v1)

> Both the Linux and Asterinas kernels are tested within QEMU virtual machines (VMs) configured as follows: SMP set to 1
>
> — [arxiv.org/html/2506.03876v1](https://arxiv.org/html/2506.03876v1)

> As shown in Table 7, the geometric mean of the normalized performance is 1.08, which means Asterinas slightly outperforms Linux in more benchmarks.
>
> — [arxiv.org/html/2506.03876v1](https://arxiv.org/html/2506.03876v1)

> Asterinas uses the smoltcp [22] library, which lacks congestion control, enabling TCP to operate at full speed and resulting in faster performance compared to Linux.
>
> — [arxiv.org/html/2506.03876v1](https://arxiv.org/html/2506.03876v1)

> the throughput of Nginx is higher on Asterinas (22,912 rps) than Linux (19,227 rps) when the requested file size is 4096 bytes (19% higher).
>
> — [arxiv.org/html/2506.03876v1](https://arxiv.org/html/2506.03876v1)

> The geometric mean of all the normalized performances (Asterinas/ Linux) is 1.17.
>
> — [arxiv.org/html/2506.03876v1](https://arxiv.org/html/2506.03876v1)

> the throughput for GET operation on Asterinas is 218,670 rps, 40.2% higher compared to 155,994 rps on Linux.
>
> — [arxiv.org/html/2506.03876v1](https://arxiv.org/html/2506.03876v1)

> The geometric mean of all the normalized performance results is 1.31.
>
> — [arxiv.org/html/2506.03876v1](https://arxiv.org/html/2506.03876v1)

> The geometric mean of all the normalized performances (Linux / Asterinas) is 0.85.
>
> — [arxiv.org/html/2506.03876v1](https://arxiv.org/html/2506.03876v1)

> The Vacuum test (200) shows the worst case, reaching only 72% of Linux’s performance with IOMMU enabled.
>
> — [arxiv.org/html/2506.03876v1](https://arxiv.org/html/2506.03876v1)

> with performance that matches Linux—and in some scenarios, exceeds it.
>
> — [github.com/asterinas/asterinas/blob/05670033cf20beea68812dcffc028ce…](https://github.com/asterinas/asterinas/blob/05670033cf20beea68812dcffc028ce80abbe73b/README.md)

> LINUX_KERNEL_VERSION="6.16.0"
>
> — [github.com/asterinas/asterinas/blob/05670033cf20beea68812dcffc028ce…](https://github.com/asterinas/asterinas/blob/05670033cf20beea68812dcffc028ce80abbe73b/test/initramfs/src/benchmark/common/prepare_host.sh)

> linux mitigations=off hugepages=0 transparent_hugepage=never quiet
>
> — [github.com/asterinas/asterinas/blob/05670033cf20beea68812dcffc028ce…](https://github.com/asterinas/asterinas/blob/05670033cf20beea68812dcffc028ce80abbe73b/test/initramfs/src/benchmark/bench_linux_and_aster.sh)

> local smp_val=1
>
> — [github.com/asterinas/asterinas/blob/05670033cf20beea68812dcffc028ce…](https://github.com/asterinas/asterinas/blob/05670033cf20beea68812dcffc028ce80abbe73b/test/initramfs/src/benchmark/bench_linux_and_aster.sh)

> "name": "Average syscall latency on Linux",             "value": "0.0871",
>
> — [asterinas.github.io/benchmark/x86-64/lmbench/data.js](https://asterinas.github.io/benchmark/x86-64/lmbench/data.js)

> "name": "Average syscall latency on Asterinas",             "value": "0.1353",
>
> — [asterinas.github.io/benchmark/x86-64/lmbench/data.js](https://asterinas.github.io/benchmark/x86-64/lmbench/data.js)

> channel = "nightly-2025-02-01"
>
> — [github.com/asterinas/atc25-artifact-evaluation/blob/c4a4747b701ce24…](https://github.com/asterinas/atc25-artifact-evaluation/blob/c4a4747b701ce242ccbb46c9b55615af7da45e2f/rust-toolchain.toml)

> - CPU: Intel I7-10700
>
> — [github.com/asterinas/atc25-artifact-evaluation/blob/c4a4747b701ce24…](https://github.com/asterinas/atc25-artifact-evaluation/blob/c4a4747b701ce242ccbb46c9b55615af7da45e2f/eval/README.md)

</details>
