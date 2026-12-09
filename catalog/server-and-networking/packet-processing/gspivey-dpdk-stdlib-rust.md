# dpdk-stdlib-udp (DPDK kernel-bypass drop-in for std::net::UdpSocket)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Packet parsing, capture and eBPF](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> std::net-compatible UdpSocket over DPDK kernel bypass: about 2x the kernel socket's receive rate at 700K PPS on an AWS c5n with near-zero drops at 350K.

| | |
|---|---|
| **Beats** | std::net::UdpSocket on the Linux kernel network stack, receiving the same TRex-generated traffic on the same instance |
| **Claimed result** | AWS c5n.2xlarge, TRex, 30 s per step. 64-byte packets at 700K PPS target: rust-dpdk 678,563 RX (3.1% drop) vs kernel 342,265 (51.1%); 350K: 349,903 vs 327,975 (6.3% drop). 512-byte at 700K: 638,416 vs 324,749. 1400-byte at 350K: 350,000 (0%) vs 283,868 (18.9%); README: ~2x higher packet throughput at saturation |
| **Workload** | Receiving UDP datagrams of 64, 512 and 1400 bytes at 70K-700K packets per second from a TRex generator on a second instance |
| **Metric** | received packets per second and drop rate per 30-second rate step |
| **Hardware** | AWS c5n.2xlarge (8 vCPU, 25 Gbps ENA); TRex sender on a separate instance |
| **OS** | Linux |
| **Last commit** | 2026-11-17 |
| **Platforms** | Linux x86-64 and aarch64 (Graviton) with DPDK 23.11-25.11; AF_PACKET and std fallbacks elsewhere |
| **Install** | cargo add dpdk-stdlib-udp (requires DPDK installed and a DPDK-bound NIC for the fast path) |
| **Links** | [repository](https://github.com/gspivey/dpdk-stdlib-rust) · [documentation](https://docs.rs/dpdk-stdlib-udp) · [benchmark](https://github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da237203a0624ff7/README.md) |

## Verdict

Driven by TRex on an AWS c5n.2xlarge (25 Gbps ENA), the DPDK-backed socket received 678,563 of 700K 64-byte packets per second against 342,265 for the kernel socket (about 2x, derived from page data), and dropped almost nothing at 350K PPS where the kernel dropped 6-19%. Kernel bypass beating the kernel stack is expected; the caveats are that the kernel receiver's tuning (receive buffer size, recvmmsg/GRO, multiple sockets) is not described in the README, it already drops about 1,000 packets per second at 70K PPS, and the DPDK side busy-polls a dedicated core. The project's own log says the Rust layer matches native DPDK throughput but with about twice native DPDK's latency (243-267 µs vs 119-129 µs).

**Why tier C:** First-party; TRex profiles, CDK deployment and perf-test workflows are in the repository and the instance type and NIC are stated, but the kernel receiver's configuration, the DPDK and toolchain versions for this table, and run counts are not in the README.

## Use it when

- High-packet-rate UDP endpoints (DNS, telemetry collectors, game servers, feed handlers) on hosts where you can dedicate a NIC and a core to DPDK

## Skip it when

- Ordinary services: DPDK needs hugepages, a dedicated NIC and a spinning core
- You need kernel features (netfilter, namespaces, connection tracking), which the README says it does not replace
- Latency-critical paths where raw DPDK was about 2x lower latency than this wrapper

## How it is fast

Packets go from the NIC to user space through DPDK's poll-mode driver and hugepage buffers, with no syscalls, interrupts or kernel UDP/IP processing; a busy-polling run-to-completion loop feeds the std-like socket API.

## What it costs

- Operational complexity of DPDK (hugepages, NIC binding, root privileges)

## Problems with the evidence

- Kernel baseline configuration is not described and drops packets even at 70K PPS
- DPDK side burns a polling core, which the kernel side does not
- One instance type; numbers from one benchmark run

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Benchmarked on AWS c5n.2xlarge (8 vCPU, 25 Gbps ENA) using TRex traffic generator. Each test runs 30 seconds per rate step. "rust-dpdk" is this library with the DPDK backend; "kernel" is `std::net::UdpSocket`.
>
> — [github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da…](https://github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da237203a0624ff7/README.md)

> | 70,000 | 70,000 | 0% | 69,000 | 1.4% | | 140,000 | 140,000 | 0% | 138,996 | 0.7% | | 350,000 | 349,903 | 0.03% | 327,975 | 6.3% | | 700,000 | 678,563 | 3.1% | 342,265 | 51.1% |
>
> — [github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da…](https://github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da237203a0624ff7/README.md)

> ### 512-byte packets
>
> — [github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da…](https://github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da237203a0624ff7/README.md)

> ### 1400-byte packets (near MTU)
>
> — [github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da…](https://github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da237203a0624ff7/README.md)

> | 700,000 | 638,416 | 8.8% | 324,749 | 53.6% |
>
> — [github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da…](https://github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da237203a0624ff7/README.md)

> | 350,000 | 350,000 | 0% | 283,868 | 18.9% |
>
> — [github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da…](https://github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da237203a0624ff7/README.md)

> - **~2x higher packet throughput** at saturation (700K PPS: DPDK delivers ~640-680K RX while kernel delivers ~310-340K)
>
> — [github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da…](https://github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da237203a0624ff7/README.md)

> The gap is latency: rust-dpdk averages 243-267us vs native's 119-129us at sub-saturation rates.
>
> — [github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da…](https://github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da237203a0624ff7/docs/perf-test-log.md)

> It does not replace the Linux kernel's networking subsystem.
>
> — [github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da…](https://github.com/gspivey/dpdk-stdlib-rust/blob/a551f0dd98c2aa147b797375da237203a0624ff7/README.md)

</details>
