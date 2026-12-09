# tun-rs (TUN/TAP interfaces)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [VPNs and tunnels](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Cross-platform TUN/TAP library with Linux GSO/GRO offload; 1.04x to 1.51x faster than a matched Go forwarder; the 2.3x pits its dual-threaded mode against single-threaded Go.

| | |
|---|---|
| **Beats** | A Go TUN forwarder from the same authors (tun-rs/go_tun_test) built on songgao/water with GSO/GRO offload through golang.org/x/sys; wireguard-go's TUN layer was not measured |
| **Claimed result** | iperf3 through two TUN devices, Gbps: Go 8.29 without offload, 28.8 with offload, 30.1 with offload + BytesPool; tun-rs Async 8.84, Sync 10.0, Async + offload 35.7, Sync + offload 36.4, Async + offload + BytesPool 31.4, and 70.6 for Sync + offload with dual-threaded concurrent I/O. The README's 2.3x compares that last mode with the Go + BytesPool run; matched configurations are 1.04x to 1.51x apart, 1.04x to 1.26x with offload (derived from page data). |
| **Workload** | iperf3 from 10.0.1.1 via tun11 to 10.0.2.1 via tun22, with packets forwarded between the two TUN devices by a userspace program in Rust (async or sync, with or without a channel, offload and buffer pool) or Go |
| **Metric** | throughput (Gbps), CPU (%), memory (MB), retransmissions |
| **Hardware** | Intel Core i7-13700K, 32 GB DDR5-4800 |
| **OS** | Ubuntu 20.04.6 LTS, kernel 6.14.0-24 |
| **Toolchain** | cargo build --release, tun-rs 2.5.1 (rustc version not stated); Go 1.24.1 |
| **Measured** | 2025-07 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Linux, Windows (Wintun), macOS, FreeBSD, OpenBSD, NetBSD, Android, iOS, tvOS, OpenHarmony, illumos; offload and multi-queue on Linux only |
| **Install** | cargo add tun-rs |
| **Links** | [repository](https://github.com/tun-rs/tun-rs) · [documentation](https://docs.rs/tun-rs) · [benchmark](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md) |

## Verdict

The headline 2.3x pits a dual-threaded concurrent Rust mode (70.6 Gbps, with 2748 retransmissions) against a single-threaded Go run; Go had no concurrent configuration. Matched configurations differ by 1.04x to 1.51x in tun-rs's favour, and by 1.04x to 1.26x with offload on.

**Why tier A:** Public harness (tun-benchmark2 and go_tun_test) with the CPU, memory, kernel and iperf3 method stated; Go version in go.mod, rustc version not stated; first-party.

## Use it when

- You build a userspace VPN or tunnel in Rust and need one TUN/TAP API across desktop and mobile platforms
- On Linux, you can use offload, which raised throughput 3.6x to 4x over plain reads and writes in this benchmark

## Skip it when

- You expect 2x over a Go stack: with the same configuration on both sides the gap was 4% to 51%, and 4% to 26% with offload
- Throughput is bound by encryption or the network rather than TUN I/O

## How it is fast

On Linux it enables the TUN device's virtio-net header so the kernel hands over and accepts large GSO super-packets, coalescing and segmenting in software instead of moving one MTU-sized packet per syscall; the concurrent mode reads and writes on separate threads.

## What it costs

- Offload and multi-queue are Linux-only
- The fastest mode costs more CPU (124% average vs 64% for async + offload)

## Problems with the evidence

- The Go baseline is the authors' own songgao/water program, not wireguard-go's TUN code
- The 70.6 Gbps mode had 2748 retransmissions while the offload runs it is compared with had none
- The numbers are from tun-rs 2.5.1; the harness notes that later versions were not re-measured on bare metal
- Loopback-style test between two TUN devices on one host; no encryption or real network

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> - **Rust vs Go**: Peak-to-peak, tun-rs achieves **2.3x higher throughput** (70.6 vs 30.1 Gbps)
>
> — [github.com/tun-rs/tun-rs/blob/a34a1c256cc05a6427bce1c8085df858fe37b…](https://github.com/tun-rs/tun-rs/blob/a34a1c256cc05a6427bce1c8085df858fe37b898/README.md)

> - **OS:** Ubuntu 20.04.6 LTS(6.14.0-24-generic) - **CPU:** i7-13700K - **Memory:** DDR5 32GB（2×16GB, 4800 MT/s） - **Benchmark Tool:** iperf3
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> Each test uses `iperf3` to send traffic from `10.0.1.1` (via `tun11`) to `10.0.2.1` (via `tun22`).
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> > **Note**: The benchmark results below are from the previous version (tun-rs 2.5.1).
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> | 1   | Async                                                       | ❌       | ❌       | 8.84 | 326  | 87.61   | 131.00  | 3.71    | 3.71    |
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> | 2   | Async                                                       | ❌       | ✅       | 12.1 | 3513 | 126.87  | 190.00  | 10.04   | 11.44   |
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> | 9   | Sync                                                        | ❌       | ✅       | 13.0 | 5585 | 136.90  | 205.00  | 3.97    | 4.23    |
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> | 14  | [Golang](https://github.com/tun-rs/go_tun_test)             | ❌       | ✅       | 8.61 | 4436 | 158.77  | 239.00  | 7.85    | 8.58    |
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> | 4   | Async                                                       | ✅       | ❌       | 35.7 | 0    | 64.89   | 97.70   | 7.44    | 7.44    |
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> | 6   | Async + BytesPool                                           | ✅       | ✅       | 31.4 | 0    | 92.97   | 139.00  | 15.95   | 16.05   |
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> | 8   | Sync                                                        | ❌       | ❌       | 10.0 | 804  | 79.74   | 119.00  | 2.21    | 2.21    |
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> | 10  | Sync                                                        | ✅       | ❌       | 36.4 | 0    | 57.90   | 86.90   | 6.80    | 6.80    |
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> | 12* | Sync (Concurrent)                                           | ✅       | ❌       | 70.6 | 2748 | 124.49  | 185.00  | 10.65   | 10.65   |
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> | 13  | [Golang](https://github.com/tun-rs/go_tun_test)             | ❌       | ❌       | 8.29 | 541  | 84.95   | 127.00  | 2.46    | 2.46    |
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> | 15  | [Golang](https://github.com/tun-rs/go_tun_test)             | ✅       | ❌       | 28.8 | 0    | 64.14   | 96.20   | 4.15    | 4.15    |
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> | 17  | [Golang + BytesPool](https://github.com/tun-rs/go_tun_test) | ✅       | ✅       | 30.1 | 0    | 101.62  | 152.00  | 39.53   | 43.15   |
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> \* Test 12 uses dual-threaded concurrent I/O with GSO enabled (no channel), yielding peak throughput.
>
> — [github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97ac…](https://github.com/tun-rs/tun-benchmark2/blob/e65a9ff57a3b6565215f83d2b97accda00ca7b3d/README.md)

> github.com/songgao/water v0.0.0-20200317203138-2b4b6d7c09d8
>
> — [github.com/tun-rs/go_tun_test/blob/16d452c73e3bfe5991c3e66eaa8562f2…](https://github.com/tun-rs/go_tun_test/blob/16d452c73e3bfe5991c3e66eaa8562f251d10343/go.mod)

</details>
