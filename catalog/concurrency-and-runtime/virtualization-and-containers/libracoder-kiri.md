# Kiri (container runtime with a Docker Engine API)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Virtual machine monitors and container runtimes](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A Docker-API-compatible container engine whose own benchmarks start a container 3.7x faster than Docker Engine on Linux and 80x faster than Docker Desktop on a Mac.

| | |
|---|---|
| **Beats** | Docker Engine 29.9.2 (containerd + runc) on Linux, and Docker Desktop 29.8.2 on macOS and Windows; Podman 4.9.3, nerdctl 2.4.1, Colima 0.10.3 and OrbStack also measured |
| **Claimed result** | Linux (Ubuntu 24.04.4 under WSL 2), docker run --rm alpine true: 188 ms vs 697 ms for Docker Engine and 1105 ms for Podman; container to host 209 vs 56 MB/s; 1 GB bind-mount read 3851 vs 1307 MB/s; build 1113 vs 1723 ms. Published-port throughput is slower: 10.3 vs 100.7 Gbit/s. The write-up says 3.4× faster start than Docker Engine and 5.9× than Podman; from its table the Docker Engine ratio is 3.7x (derived from page data). macOS, median through the Docker Engine API: 2.55 ms vs 213 ms for Docker Desktop (around 80 times faster); through the docker CLI 14.2 vs 243 ms. Windows (WSL 2): 78 ms vs 491 ms for Docker Desktop. |
| **Workload** | Create, run and remove an alpine container running true (30 runs, medians), exec into a running container, stream 200 MB between container and host, write and read 1 GB through a bind mount, build a three-layer image without cache, and push iperf3 traffic through a published port. |
| **Metric** | latency (median) and throughput |
| **Hardware** | Linux: a 16-core x86-64 PC with 32 GB; macOS: an Apple silicon Mac; Windows: a 16-core x86-64 PC |
| **OS** | Ubuntu 24.04.4 as a WSL 2 distro (kernel 6.6.87); macOS; Windows 11 with WSL 2 |
| **Toolchain** | docker CLI 29.8.2 for every engine, hyperfine medians (30 runs for latencies, 5 for transfers, 3 warm-ups); Kiri at main @ 181dde4 |
| **Measured** | 2026-10-26 |
| **Last commit** | 2026-12-07 |
| **Platforms** | macOS 14+ (Apple silicon or Intel) through a small Linux VM; Linux directly on the kernel; Windows through WSL 2 |
| **Install** | brew install libracoder/kiri/kiri && brew services start kiri && kiri setup (macOS); release packages for Linux and Windows |
| **Links** | [repository](https://github.com/libracoder/kiri) · [benchmark](https://github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d4031bb12/bench/ubuntu-2026-10-26.md) |

## Verdict

In the authors' runs Kiri starts a throwaway container several times faster than every other engine (188 ms vs 697 ms for Docker Engine on Linux; 2.55 ms vs 213 ms for Docker Desktop through the Docker API on a Mac) and moves data through bind mounts and docker cp faster. The same write-up shows where it loses: published-port throughput is about a tenth of Docker Engine's, exec is barely faster, and one host-to-container test could not be measured.

**Why tier C:** First-party. The scripts (bench/suite.sh, bench/report.sh) and a per-run write-up with engine versions are in the repository, but the Linux machine is described only as a 16-core x86-64 PC running Ubuntu under WSL 2, not bare metal, and the raw hyperfine JSON is kept outside the repository.

## Use it when

- Workflows that start many short-lived containers (tests, CI steps, dev loops) through docker or Compose
- Bind-mount-heavy development on macOS or Windows, where Docker Desktop's file sharing is slow

## Skip it when

- Bulk traffic through published ports: Kiri relays them in user space at about 10 Gbit/s against 100 Gbit/s for Docker Engine's iptables DNAT
- Production Linux hosts that already run Docker Engine or containerd and need their maturity and ecosystem

## How it is fast

There is no dockerd, runc or per-container shim: one small Rust daemon speaks the Docker Engine API and a sub-1 MB guest agent, running as PID 1 in a minimal VM (or directly on the Linux kernel), creates and supervises containers itself. That removes several process hops and RPC layers from each container start, and the VM is kept small enough to boot in about 112 ms.

## What it costs

- A young engine (crate version 0.0.0 in the workspace) replacing the dockerd/containerd/runc stack, with less production history
- Published ports are relayed in user space, so bulk network throughput is lower
- Containers run in Kiri's own guest kernel on macOS and Windows

## Problems with the evidence

- All numbers are from the Kiri authors; no independent comparison was found
- The Linux comparison ran inside WSL 2, not on bare metal, and the CPU model is not named
- The README's 3.4x start-up figure for Docker Engine does not match its own table (697/188 is 3.7x); 3.4x is the nerdctl ratio
- Host-to-container streaming could not be measured: the agent capped pending input at 4 MiB and dropped the rest
- The macOS figure compares Docker Engine API calls; through the docker CLI the gap is 14.2 ms vs 243 ms

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> a container starts and exits in about 2.5 ms through the Docker API. That's around 80 times faster than Docker Desktop.
>
> — [github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d403…](https://github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d4031bb12/README.md)

> | **Kiri** | **2.55 ms** | **4.72 ms** | **14.2 ms** | **17.4 ms** |
>
> — [github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d403…](https://github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d4031bb12/README.md)

> | Docker Desktop | 213 ms | 774 ms | 243 ms | 351 ms |
>
> — [github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d403…](https://github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d4031bb12/README.md)

> | `docker run --rm alpine true` | **78 ms** | 491 ms |
>
> — [github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d403…](https://github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d4031bb12/README.md)

> Machine: a 16-core x86-64 PC, Ubuntu 24.04.4 as a WSL 2 distro (kernel 6.6.87, 32 GB), nothing else running. Not bare metal
>
> — [github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d403…](https://github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d4031bb12/bench/ubuntu-2026-10-26.md)

> | **Kiri** | **188 ms** | 187 ms | **209 MB/s** | not valid (1) | **1467 MB/s** | **3851 MB/s** | 10.3 Gbit/s | **1113 ms** | 2862 ms |
>
> — [github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d403…](https://github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d4031bb12/bench/ubuntu-2026-10-26.md)

> | Docker Engine | 697 ms | 224 ms | 56 MB/s | 129 MB/s | 819 MB/s | 1307 MB/s | **100.7 Gbit/s** | 1723 ms | 2239 ms |
>
> — [github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d403…](https://github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d4031bb12/bench/ubuntu-2026-10-26.md)

> | Podman | 1105 ms | 274 ms | 70 MB/s | 121 MB/s | 593 MB/s | 907 MB/s | 51.9 Gbit/s | 1148 ms | 4921 ms |
>
> — [github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d403…](https://github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d4031bb12/bench/ubuntu-2026-10-26.md)

> Container start is 3.4× faster than Docker Engine, 5.9× faster than Podman
>
> — [github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d403…](https://github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d4031bb12/bench/ubuntu-2026-10-26.md)

> Published-port throughput is where Kiri loses: 10 Gbit/s against 100 for Docker Engine's iptables DNAT.
>
> — [github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d403…](https://github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d4031bb12/bench/ubuntu-2026-10-26.md)

> Every timing is a hyperfine median (30 runs for latencies, 5 for transfers, 3 warm-ups)
>
> — [github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d403…](https://github.com/libracoder/kiri/blob/c5d1349f3fd6ad56810bca302d7f3c8d4031bb12/bench/ubuntu-2026-10-26.md)

</details>
