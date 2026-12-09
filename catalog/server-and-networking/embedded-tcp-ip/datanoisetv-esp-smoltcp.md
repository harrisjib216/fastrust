# esp-smoltcp (smoltcp as an ESP-IDF component with an lwIP socket shim)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Embedded TCP/IP stacks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust and C` · `MIT OR Apache-2.0` · 🟢 active

> Swaps ESP-IDF's lwIP for Rust smoltcp behind the BSD-socket API; reached 91 Mbit/s on 100 Mbit Ethernet but uses more flash and static RAM, and lwIP wasn't measured alongside.

| | |
|---|---|
| **Beats** | lwIP, ESP-IDF's default TCP/IP stack, on the same chip |
| **Claimed result** | README: 'Hardware-verified at 91.15 Mbit/s sustained HTTP throughput on a 100 Mbit/s wired Ethernet link'; table 'Throughput on 100 Mbit ETH \| ~70–90 Mbit/s typical \| ~91 Mbit/s' and code size '+~80 KiB'. Blog: 200 MB in 17552922 us = 91.15 Mbit/s, about 96% of the ~94.85 Mbit/s practical ceiling. Footprint on ESP32-C3: smoltcp ~85.6 KiB flash, ~74.5 KiB static RAM vs liblwip.a 47.4 KiB, ~1 KiB |
| **Workload** | 200 MB HTTP download from esp_http_server over the shim, pulled with curl over 100 Mbit/s Ethernet; idf.py size-components on a default ESP32-C3 build. |
| **Metric** | throughput (Mbit/s); flash and static RAM (KiB) |
| **Hardware** | Waveshare ESP32-P4-Nano, built-in 100 Mbit/s EMAC, MTU 1500 (throughput); ESP32-C3 (footprint) |
| **OS** | ESP-IDF v6.0 (FreeRTOS) |
| **Toolchain** | Rust no_std staticlib with the toolchain pinned in rust-toolchain.toml; ESP-IDF v6.0 |
| **Measured** | 2026-06-19 |
| **Last commit** | 2026-06-11 |
| **Platforms** | ESP-IDF on ESP32-P4 (hardware-verified); other RISC-V ESP32 chips untested |
| **Install** | idf.py add-dependency "datanoisetv/esp_smoltcp_lwip_compat^0.1.0" and set CONFIG_LWIP_COMPAT_ENABLE=y |
| **Links** | [repository](https://github.com/DatanoiseTV/esp-smoltcp) · [documentation](https://components.espressif.com/components/datanoisetv/esp_smoltcp_lwip_compat) · [benchmark](https://developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for-esp-idf/) |

## Verdict

The 91.15 Mbit/s on a 100 Mbit/s link was measured on an ESP32-P4 after tuning, but the README's lwIP column ('~70-90 Mbit/s typical') was not measured on the same board, so the throughput advantage is unshown. The footprint, which was measured, is worse than lwIP's: ~85.6 KiB flash and ~74.5 KiB static RAM against 47.4 KiB and ~1 KiB, though lwIP's figure leaves out its run-time heap.

**Why tier C:** First-party (the author wrote both the component and the Espressif post); board, ESP-IDF version and test method are stated and the code is public, but there is one throughput run and no lwIP run under the same conditions. The footprint table was measured by an Espressif reviewer.

## Use it when

- You want a memory-safe IP stack in an ESP-IDF product without changing code that uses esp_http_server, esp-tls or esp-mqtt
- You prefer bounded, pre-allocated RAM and explicit drop counters to lwIP's heap use under load

## Skip it when

- You need more speed than lwIP: no same-board comparison shows any
- Flash or RAM is tight: about 38 KiB more flash and ~73 KiB more static RAM than lwIP on the ESP32-C3 build
- Wi-Fi or chips other than the ESP32-P4: only the P4 Ethernet path is hardware-verified (v0.1.0)

## How it is fast

Linker --wrap redirects every lwip_* socket call to a shim over smoltcp, which runs as one poll task fed by a fixed slab of RX frames. Line rate needed tuning outside the stack: a 1 kHz FreeRTOS tick so the poll loop runs often, EMAC hardware flow control, and the hot path in IRAM.

## What it costs

- Static RAM is paid up front whether traffic needs it or not
- Requires a faster FreeRTOS tick and IRAM placement to reach line rate

## Problems with the evidence

- The lwIP throughput figure is described as 'typical', not measured on the same board, firmware and tuning
- lwIP stays compiled into the image because its headers define the socket types
- One 200 MB run; the footprint is from an ESP32-C3 build, the throughput from an ESP32-P4

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Hardware-verified at **91.15 Mbit/s sustained HTTP throughput on a 100 Mbit/s wired Ethernet link** — ~96 % of practical wire-line max
>
> — [github.com/DatanoiseTV/esp-smoltcp/blob/f7952ec240023e7cab3b8976836…](https://github.com/DatanoiseTV/esp-smoltcp/blob/f7952ec240023e7cab3b8976836e6e43e9a1ca89/README.md)

> | Throughput on 100 Mbit ETH | ~70–90 Mbit/s typical | **~91 Mbit/s** |
>
> — [github.com/DatanoiseTV/esp-smoltcp/blob/f7952ec240023e7cab3b8976836…](https://github.com/DatanoiseTV/esp-smoltcp/blob/f7952ec240023e7cab3b8976836e6e43e9a1ca89/README.md)

> | Code size impact | n/a (already in IDF) | +~80 KiB |
>
> — [github.com/DatanoiseTV/esp-smoltcp/blob/f7952ec240023e7cab3b8976836…](https://github.com/DatanoiseTV/esp-smoltcp/blob/f7952ec240023e7cab3b8976836e6e43e9a1ca89/README.md)

> Waveshare ESP32-P4-Nano with the built-in 100 Mbit/s EMAC, ESP-IDF v6.0, MTU 1500.
>
> — [developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for…](https://developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for-esp-idf/)

> I ( ... ) app: dl: 200000000 bytes in 17552922 us = 91.15 Mbit/s
>
> — [developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for…](https://developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for-esp-idf/)

> sustained. The practical ceiling on a 100 Mbit link at MTU 1500, after Ethernet, IP and TCP framing, is about 94.85 Mbit/s, so this is roughly 96% of the realistic maximum
>
> — [developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for…](https://developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for-esp-idf/)

> smoltcp total ~85.6 KiB ~74.5 KiB liblwip.a 47.4 KiB ~1 KiB So smoltcp costs about 38 KiB more flash, and on paper ~73 KiB more RAM.
>
> — [developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for…](https://developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for-esp-idf/)

> A proper apples-to-apples comparison needs runtime heap watermarks under identical load
>
> — [developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for…](https://developer.espressif.com/blog/2026/06/rust-smoltcp-network-stack-for-esp-idf/)

</details>
