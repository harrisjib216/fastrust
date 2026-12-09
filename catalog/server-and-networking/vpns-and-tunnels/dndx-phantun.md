# Phantun (UDP over fake-TCP obfuscator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [VPNs and tunnels](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Rust UDP-over-fake-TCP obfuscator that delivered 1.7-3.1x udp2raw's throughput in its author's 2022 AWS test, using more cores to do it.

| | |
|---|---|
| **Beats** | udp2raw (C++), the usual tool for carrying UDP such as WireGuard over fake TCP, run with encryption, authentication and anti-replay off |
| **Claimed result** | Received bitrate through the tunnel, 1 stream: Phantun 1.20 Gbits/sec, udp2raw 715 Mbits/sec, direct 2.37 Gbits/sec; 5 streams: Phantun 2.38 Gbits/sec, udp2raw 770 Mbits/sec, direct 3.64 Gbits/sec; send speed was 1.30 Gbits/sec for both tunnels with 1 stream and 5.00 Gbits/sec with 5. Phantun 1.7x udp2raw with one stream and 3.1x with five, using 60% vs 40% and 95% vs 50% of the 4 vCPUs (derived from page data) |
| **Workload** | iperf3 UDP in reverse mode (1,400-byte datagrams, 1 Gbit/s offered per stream, 30 s, 1 or 5 streams) redirected by nftables through a Phantun or udp2raw tunnel between two instances on the same LAN, MTU tuned to avoid fragmentation; udp2raw with cipher-mode none, auth-mode none and anti-replay disabled. |
| **Metric** | throughput (received UDP bitrate) and CPU use |
| **Hardware** | 2x AWS t4g.xlarge (4 vCPU Graviton2, 5 Gb/s NIC) over LAN |
| **Toolchain** | Phantun v0.3.2; udp2raw_arm_asm_aes 20200818.0; Rust toolchain not stated |
| **Measured** | 2022-04 |
| **Last commit** | 2026-08-21 |
| **Platforms** | Linux (needs a TUN device, IP forwarding and iptables or nftables NAT rules); release binaries for x86, ARM and MIPS |
| **Install** | Release binaries (Linux on x86, ARM and MIPS), or cargo install phantun; the fake-tcp library crate for embedding |
| **Links** | [repository](https://github.com/dndx/phantun) · [documentation](https://docs.rs/fake-tcp) · [benchmark](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md#performance) |

## Verdict

In the author's April 2022 iperf3 test between two AWS Graviton2 instances, Phantun delivered 1.7x udp2raw's received UDP bitrate with one stream and 3.1x with five, at equal send rates (derived from page data). The gap follows from design: Phantun spreads work over all cores and adds 12 bytes per packet, while udp2raw's packet path is single-threaded. The numbers are first-party, from 2022, and Phantun used more CPU to get them.

**Why tier C:** First-party, with the instance type, both versions, the iperf3 command and the udp2raw options stated; no Rust toolchain, kernel or OS, one run per mode, and no published scripts for the nftables setup.

## Use it when

- UDP traffic such as WireGuard is blocked or throttled on a path that allows TCP, and you need more throughput than udp2raw gives on a multi-core box
- The link is fast enough that the obfuscator, not the network, is the bottleneck, as on the 5 Gb/s LAN in the test

## Skip it when

- You need the obfuscator itself to encrypt, authenticate or block replays, or to use ICMP or UDP as the cover protocol: Phantun does none of these and udp2raw does
- The path goes through an L7 proxy, which Phantun's fake TCP cannot pass
- You are CPU-limited rather than throughput-limited: Phantun used more CPU than udp2raw in every mode tested

## How it is fast

Phantun turns UDP datagrams into packets that look like a TCP connection to firewalls and NAT, through a TUN interface and its own minimal TCP state machine, without retransmission, flow control or ordering, so UDP semantics survive. It adds only a 12-byte header against udp2raw's 44, and runs one Tokio task per core over multi-queue TUN, while udp2raw handles packets on one thread through raw sockets and BPF.

## What it costs

- No encryption, authentication or anti-replay: run something like WireGuard inside it
- Linux only, and needs root-level setup of a TUN interface, IP forwarding and NAT rules on both ends

## Problems with the evidence

- Measured in April 2022 with Phantun v0.3.2 and udp2raw 20200818.0; both have released since, and no newer comparison has been published
- First-party numbers from single runs, with no OS, kernel or Rust version stated
- Even with five streams Phantun received 2.38 Gbits/sec against 3.64 for a direct connection, so both tunnels cost throughput on this hardware
- udp2raw was run with its encryption and authentication off to match Phantun, which has none; with them on, udp2raw would be slower still, but the comparison would no longer be like for like

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Performance was tested on 2 AWS `t4g.xlarge` instances with 4 vCPUs and 5 Gb/s NIC over LAN. `nftables` was used to redirect UDP stream of `iperf3` to go through the Phantun/udp2raw tunnel between two test instances and MTU has been tuned to avoid fragmentation.
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

> Phantun `v0.3.2` and `udp2raw_arm_asm_aes` `20200818.0` was used. These were the latest release of both projects as of Apr 2022.
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

> Test command: `iperf3 -c <IP> -p <PORT> -R -u -l 1400 -b 1000m -t 30 -P 5`
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

> | Direct (1 stream)                                                               | 3.00 Gbits/sec | 2.37 Gbits/sec | 25% (1 core at 100%)                                |
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

> | Phantun (1 stream)                                                              | 1.30 Gbits/sec | 1.20 Gbits/sec | 60% (1 core at 100%, 3 cores at 50%)                |
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

> | udp2raw (`cipher-mode=none` `auth-mode=none` `disable-anti-replay`) (1 stream)  | 1.30 Gbits/sec | 715 Mbits/sec  | 40% (1 core at 100%, 1 core at 50%, 2 cores idling) |
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

> | Direct connection (5 streams)                                                   | 5.00 Gbits/sec | 3.64 Gbits/sec | 25% (1 core at 100%)                                |
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

> | Phantun (5 streams)                                                             | 5.00 Gbits/sec | 2.38 Gbits/sec | 95% (all cores utilized)                            |
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

> | udp2raw (`cipher-mode=none` `auth-mode=none` `disable-anti-replay`) (5 streams) | 5.00 Gbits/sec | 770 Mbits/sec  | 50% (2 cores at 100%)                               |
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

> The biggest reason for developing Phantun is because of lack of performance when running udp2raw (especially on multi-core systems such as Raspberry Pi).
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

> | Multi-threaded                                   |       ✅       |         ❌         |
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

> | Tunneling MTU overhead                           |    12 bytes   |      44 bytes     |
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

> | Anti-replay, encryption                          |       ❌       |         ✅         |
>
> — [github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a4…](https://github.com/dndx/phantun/blob/6256f630a1e6f91489805669afc9700c1289a48e/README.md)

</details>
