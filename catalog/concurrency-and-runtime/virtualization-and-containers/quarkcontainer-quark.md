# Quark (secure container runtime with its own guest kernel and VMM)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Rust secure container runtime (own guest kernel and VMM); 2.4-4.1x Kata's Redis throughput in its paper, but only with its RDMA networking against Kata over TCP.

| | |
|---|---|
| **Beats** | Kata Containers 1.13 (QEMU/KVM with a Linux guest kernel) and runC 1.1.4, both networked through the Flannel CNI plugin over the kernel TCP/IP stack |
| **Claimed result** | Redis P95 latency 79.3% lower and throughput 2.43x vs Kata; Redis SET about 42K RPS, 4.1x Kata; iperf throughput 2.46x Kata; 64-byte TCP latency 9.3 us, 70.9% lower than runC and 86.8% lower than Kata; etcd txn-put RPS 1.49x runC. Sandbox memory for busybox: Quark 11.8 MB vs Kata 184.3 MB |
| **Workload** | Redis 7.0.5 (redis-benchmark SET/GET/INCR), Node.js served documents via ab, etcd 3.0.0, iperf3 and NPtcp between containers on two hosts; container cold start vs hibernation; per-sandbox memory for a busybox container. |
| **Metric** | throughput (requests per second, Gbps) and latency |
| **Hardware** | Two-socket Intel Xeon Gold 5218 servers, 96 GB RAM, 100 Gbps Nvidia ConnectX-6 Dx NICs (RoCEv2) on a 100 Gbps Arista switch |
| **OS** | Ubuntu 20.04, Linux 5.15 |
| **Toolchain** | Kubernetes v1.21, Docker v20.10, runC 1.1.4, Kata 1.13; Rust toolchain not stated |
| **Measured** | 2023-10 |
| **Last commit** | 2026-01-08 |
| **Platforms** | Linux x86-64 hosts with KVM; the TSoR networking path needs RDMA-capable NICs |
| **Install** | Build from source (make) and register as an OCI runtime for Docker or containerd |
| **Links** | [repository](https://github.com/QuarkContainer/Quark) · [benchmark](https://arxiv.org/html/2309.12624v2) |

## Verdict

The paper's headline numbers are real but measure a different network path: Quark sends container TCP traffic over RDMA (its TSoR module), while Kata and runC used Flannel over the host TCP stack, and the authors attribute the Redis gains primarily to TSoR. With that path Quark reaches 4.1x Kata's Redis SET throughput, 2.43x on GET with five connections, 2.46x Kata's iperf throughput, and 1.49x even runC on an etcd test; 64-byte TCP latency is 9.3 us, 70.9% below runC. Without an RDMA NIC those numbers do not apply. The startup result (96.5% lower latency) compares Quark's hibernation mode with its own cold start, not with Kata. The baseline Kata 1.13 was already superseded by Kata 2.x when the paper appeared, and the authors wrote the comparison.

**Why tier C:** First-party (the Quark authors). The paper states the servers, NICs, OS, kernel and the runC, Kata, Kubernetes and Docker versions, but not the Rust toolchain, and the benchmark scripts are only described in a repository document.

## Use it when

- You run sandboxed (VM-isolated) containers on hosts with RDMA NICs and network I/O dominates
- Serverless functions where hibernated containers must wake faster than a cold start

## Skip it when

- Your cluster has no RDMA networking: the largest gains come from TSoR
- You need a mainstream, broadly supported runtime such as Kata, gVisor or Firecracker
- You do not need VM isolation, where runC has less overhead

## How it is fast

QKernel and QVisor are co-designed instead of reusing Linux and QEMU: guest system calls reach the host through a shared-memory queue (QCall) and host I/O goes straight to io_uring, avoiding VM exits; container TCP is carried over RDMA by a host-side service (TSoR); idle containers hibernate by swapping memory to disk and wake on demand.

## What it costs

- QVisor runs only QKernel, a custom guest kernel, so Linux syscall compatibility is whatever QKernel implements
- TSoR adds a host-side RDMA service shared by sandboxes

## Problems with the evidence

- First-party benchmark
- Quark used RDMA networking while the baselines used Flannel over TCP, so the network comparisons are not like for like
- Kata 1.13 baseline; Kata 2.x and 3.x were current by the paper's date
- Startup comparison is Quark hibernation vs Quark cold start, not vs Kata

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> In our practice with real-world apps like Redis, Quark cuts down P95 latency by 79.3% and increases throughput by 2.43x compared to Kata.
>
> — [arxiv.org/html/2309.12624v2](https://arxiv.org/html/2309.12624v2)

> For SET, Quark’s P95 latency is only 23 us, 79.3% percent lower than kata. For all test operations, Quark achieves significantly lower latency than others. This is primarily attributable to Quark’s RDMA-based TSoR networking and its efficient QCall mechanism for I/O operations.
>
> — [arxiv.org/html/2309.12624v2](https://arxiv.org/html/2309.12624v2)

> For SET operation, Quark achieves about 42K RPS, 4.1x times higher than kata, which highlights the effectiveness of both TSoR and QCall mechanisms.
>
> — [arxiv.org/html/2309.12624v2](https://arxiv.org/html/2309.12624v2)

> Quark increases the iperf throughout by 2.46x and reduces the NPtcp latency by 86.6%.
>
> — [arxiv.org/html/2309.12624v2](https://arxiv.org/html/2309.12624v2)

> For 64-byte messages, TSoR achieves 9.3 us latency which is 70.9% lower than runC and 86.8% lower than kata.
>
> — [arxiv.org/html/2309.12624v2](https://arxiv.org/html/2309.12624v2)

> TSoR’s RPS is 1.49x times higher than runC.
>
> — [arxiv.org/html/2309.12624v2](https://arxiv.org/html/2309.12624v2)

> Test Quark runC Kata busybox memory usage (MB) 11.8 N/A 184.3
>
> — [arxiv.org/html/2309.12624v2](https://arxiv.org/html/2309.12624v2)

> Taking the Float-op as the example, the hibernation mode is 19.9 ms, 96.5% lower than the cold mode.
>
> — [arxiv.org/html/2309.12624v2](https://arxiv.org/html/2309.12624v2)

> For container networking, we configure runC with Flannel [ 35 ] , one widely-used Container Networking Interface (CNI) plugin. We use runC version 1.1.4 for experiments.
>
> — [arxiv.org/html/2309.12624v2](https://arxiv.org/html/2309.12624v2)

> Like runC, we configure Kata with Flannel to enable container networking. We use Kata version 1.13.
>
> — [arxiv.org/html/2309.12624v2](https://arxiv.org/html/2309.12624v2)

> Each server is equipped with two Intel Xeon Gold 5218 processors, 96GB memory, and a 100Gbps dual-port Nvidia ConnectX-6 Dx NIC. We run Ubuntu 20.04 with kernel 5.15 and RoCEv2 for RDMA.
>
> — [arxiv.org/html/2309.12624v2](https://arxiv.org/html/2309.12624v2)

> Quark Container supports to transfer the container application's TCP traffic with RDMA connection, i.e. TSoR.
>
> — [github.com/QuarkContainer/Quark/blob/0992988b9753e461a30033f6225fec…](https://github.com/QuarkContainer/Quark/blob/0992988b9753e461a30033f6225fec3d7113f106/README.md)

</details>
