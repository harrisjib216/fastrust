# Embedded TCP/IP stacks

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** lwIP (C), usually under FreeRTOS or ESP-IDF.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**smoltcp (no_std TCP/IP stack, against lwIP on microcontrollers)**](smoltcp-rs-smoltcp.md) | no_std, heap-free TCP/IP stack; used 4.4x less networking RAM than lwIP in one MCU firmware study but 73 KiB more static RAM in an ESP-IDF port. | B | 🟡 Holds up in part |
| [**esp-smoltcp (smoltcp as an ESP-IDF component with an lwIP socket shim)**](datanoisetv-esp-smoltcp.md) | Swaps ESP-IDF's lwIP for Rust smoltcp behind the BSD-socket API; reached 91 Mbit/s on 100 Mbit Ethernet but uses more flash and static RAM, and lwIP wasn't measured alongside. | C | 🟡 Holds up in part |
