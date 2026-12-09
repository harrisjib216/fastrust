# smoltcp (no_std TCP/IP stack, against lwIP on microcontrollers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Embedded TCP/IP stacks](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `0BSD` · 🟢 active

> no_std, heap-free TCP/IP stack; used 4.4x less networking RAM than lwIP in one MCU firmware study but 73 KiB more static RAM in an ESP-IDF port.

| | |
|---|---|
| **Beats** | lwIP (C), the default TCP/IP stack under FreeRTOS and ESP-IDF: lwIP 2.1.3 on FreeRTOS 10.4.6 with riscv-none-embed-gcc 8.2.0 -Os in the CH32V203 study; ESP-IDF's bundled lwIP in the ESP32-C3 footprint table |
| **Claimed result** | README: 'does not need heap allocation at all' and '~Gbps of throughput' against the Linux stack in loopback. CH32V203 study: 'the absolute cost differs by 4.4 times: 40,719 bytes for lwIP against 9,316 bytes for smoltcp', and lwIP required 'a 20 KB arena that smoltcp does not'. ESP-IDF on ESP32-C3 (idf.py size-components): smoltcp total ~85.6 KiB flash and ~74.5 KiB static RAM vs liblwip.a 47.4 KiB and ~1 KiB, 'about 38 KiB more flash, and on paper ~73 KiB more RAM'; smoltcp sustained 91.15 Mbit/s on an ESP32-P4 100 Mbit/s link, with no lwIP figure from the same setup |
| **Workload** | Static RAM attribution of firmware built in eight milestones up to DHCP, DNS, NTP and an MQTT QoS 0 client over the on-chip Ethernet (CH32V203); size-components of an ESP-IDF build with the Rust stack plugged in through a BSD-sockets shim (ESP32-C3), and a 200 MB HTTP download (ESP32-P4). |
| **Metric** | static RAM and flash bytes; throughput (Mbit/s) |
| **Hardware** | WCH CH32V203RBT6 (QingKe V4B RISC-V, 120 MHz, 64 KB SRAM, 10BASE-T MAC/PHY); ESP32-C3 build for sizes; Waveshare ESP32-P4-Nano for throughput |
| **OS** | Embassy (embassy-net) vs FreeRTOS + lwIP; ESP-IDF v6.0 with esp-smoltcp vs ESP-IDF lwIP |
| **Toolchain** | Study: stable Rust, opt-level z, LTO, codegen-units 1, embassy-net 0.7 with smoltcp 0.12, against riscv-none-embed-gcc 8.2.0 -Os (from the paper's PDF); blog: ESP-IDF v6.0 with a pinned Rust toolchain |
| **Measured** | 2026-10-15 |
| **Last commit** | 2026-11-24 |
| **Platforms** | no_std on any target; used through embassy-net on Cortex-M, RISC-V and Xtensa MCUs, and on std with tap/raw sockets |
| **Install** | cargo add smoltcp (or embassy-net, which wraps it for Embassy) |
| **Links** | [repository](https://github.com/smoltcp-rs/smoltcp) · [documentation](https://docs.rs/smoltcp) · [benchmark](https://arxiv.org/abs/2610.21064v1) |

## Verdict

The README makes no microcontroller footprint claim, and the two published comparisons with lwIP point in opposite directions. In a full MQTT-over-Ethernet firmware on a 64 KB RISC-V MCU, the networking RAM was 9,316 bytes with smoltcp against 40,719 with lwIP (4.4x less), and lwIP needed a 20 KB heap arena. In ESP-IDF, smoltcp's static RAM was ~74.5 KiB against ~1 KiB for lwIP, and flash ~85.6 vs 47.4 KiB. The difference is mostly buffer configuration: lwIP's static size excludes its heap, and the ESP-IDF port pre-allocates large RX/TX pools. Neither study compares throughput.

**Why tier B:** Both measurements are independent of the smoltcp maintainers: a university study with toolchains, versions and a reconciled per-symbol method, and an Espressif blog post (footprint measured by an Espressif engineer). Neither publishes a same-load heap watermark for lwIP.

## Use it when

- Small MCUs with a handful of sockets, where RAM sized to the application beats lwIP's pre-committed pools: 9,316 vs 40,719 bytes of networking RAM in the CH32V203 study
- Firmware that must allocate everything statically: lwIP needed a 20 KB heap arena there, smoltcp none

## Skip it when

- Inside ESP-IDF or another C SDK whose drivers and libraries expect lwIP: the ESP-IDF port cost about 38 KiB more flash and pre-paid ~74.5 KiB of static RAM
- You need features the README lists as unsupported (802.1Q VLAN frames, jumbo frames, IPv4 options) or a measured throughput comparison with lwIP

## How it is fast

smoltcp is a single-threaded, poll-driven stack with no heap: the application hands it fixed socket buffers (const-generic sizes in embassy-net), so RAM is exactly what the declared sockets need. lwIP pre-allocates pools sized for peak load from its configuration and also allocates mailboxes and pbufs at run time, which is why the comparison depends so much on how each side is configured.

## What it costs

- Polling model: someone must call poll often enough (the ESP-IDF port needed a 1 kHz tick to reach line rate)
- Fixed buffers mean drops instead of growth under bursts

## Problems with the evidence

- The two footprint comparisons disagree by more than an order of magnitude, because RAM is mostly socket and frame buffers whose sizes each port chose; neither measures lwIP's run-time heap peak under the same load
- The CH32V203 study compares whole stacks (Embassy vs FreeRTOS) at 10BASE-T; the smoltcp/lwIP split comes from its per-symbol attribution
- No published throughput or latency comparison with lwIP on the same board; the README's Gbps figure is Linux loopback

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> _smoltcp_ does not need heap allocation *at all*, is [extensively documented][docs],
>
> — [github.com/smoltcp-rs/smoltcp/blob/7de37764f793ad70c44096d746f9f871…](https://github.com/smoltcp-rs/smoltcp/blob/7de37764f793ad70c44096d746f9f8715496709b/README.md)

> _smoltcp_ achieves [~Gbps of throughput](#examplesbenchmarkrs) when tested against the Linux TCP stack in loopback mode.
>
> — [github.com/smoltcp-rs/smoltcp/blob/7de37764f793ad70c44096d746f9f871…](https://github.com/smoltcp-rs/smoltcp/blob/7de37764f793ad70c44096d746f9f8715496709b/README.md)

> implemented twice, in FreeRTOS-C and in Embassy-Rust, on the CH32V203RBT6, a RISC-V microcontroller with 64 KB SRAM and an on-chip Ethernet MAC and PHY
>
> — [arxiv.org/abs/2610.21064v1](https://arxiv.org/abs/2610.21064v1)

> The decomposition shows that both stacks spend a nearly identical share of their RAM on networking (63.8% versus 63.9%), yet the absolute cost differs by 4.4 times: 40,719 bytes for lwIP against 9,316 bytes for smoltcp.
>
> — [arxiv.org/abs/2610.21064v1](https://arxiv.org/abs/2610.21064v1)

> We also report that lwIP could not be integrated under an all-static discipline on this platform, requiring a 20 KB arena that smoltcp does not.
>
> — [arxiv.org/abs/2610.21064v1](https://arxiv.org/abs/2610.21064v1)

> numbers below are from idf.py size-components on an ESP32-C3 build with default config
>
> — [developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for…](https://developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for-esp-idf/)

> smoltcp total ~85.6 KiB ~74.5 KiB liblwip.a 47.4 KiB ~1 KiB So smoltcp costs about 38 KiB more flash, and on paper ~73 KiB more RAM.
>
> — [developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for…](https://developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for-esp-idf/)

> static figure excludes everything it allocates from the heap at runtime (pbufs, PCBs, socket buffers), so its real RAM use under load is well above 1 KiB and varies with traffic.
>
> — [developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for…](https://developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for-esp-idf/)

> Waveshare ESP32-P4-Nano with the built-in 100 Mbit/s EMAC, ESP-IDF v6.0, MTU 1500.
>
> — [developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for…](https://developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for-esp-idf/)

> I ( ... ) app: dl: 200000000 bytes in 17552922 us = 91.15 Mbit/s
>
> — [developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for…](https://developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for-esp-idf/)

> Getting there took a 1 kHz FreeRTOS tick so the poll loop is serviced often enough
>
> — [developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for…](https://developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for-esp-idf/)

</details>
