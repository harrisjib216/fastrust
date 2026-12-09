# shoop (scp-like file transfer over UDT)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Reliable UDP transports (RakNet, KCP, ENet)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> scp-style transfer tool that bootstraps over SSH and moves data over UDT; one README run is about 1.7x faster than scp.

| | |
|---|---|
| **Beats** | scp (OpenSSH, over TCP) |
| **Claimed result** | One 125mb file from a host in Germany: shoop 1:18.53 total vs scp 2:15.39 total. That is about 1.7x faster (derived from page data); the author says it typically speeds up his downloads from Vietnam by about 2x. |
| **Workload** | Downloading a 125 MB file from a remote host in Germany with scp and with shoop (SSH for authentication and key exchange, then UDT over UDP) |
| **Metric** | wall-clock time for one download |
| **Measured** | 2016-07 |
| **Last commit** | 2019-06-07 |
| **Platforms** | macOS and Linux (no Windows) |
| **Install** | cargo install shoop (on both client and server) |
| **Links** | [repository](https://github.com/mcginty/shoop) · [benchmark](https://github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afeb2e/README.md) |

## Verdict

A single README timing shows a 125 MB download from a host in Germany taking 1:18.53 with shoop against 2:15.39 with scp, about 1.7x faster, and the author reports about 2x from Vietnam. Nothing else is measured, the README calls it pre-alpha and not for security-sensitive material, and the project was last touched in 2019.

**Why tier D:** One first-party wall-clock run over the internet, with no repetitions, network conditions or versions.

## Use it when

- Bulk downloads over a lossy long-distance link where scp stalls, and the data is not sensitive

## Skip it when

- Security matters: the README says not to use it for security-sensitive material
- Clean, low-latency links, where TCP is unlikely to be the bottleneck

## How it is fast

SSH is used only to start the remote side and exchange keys; the data then moves over UDT, a reliable UDP-based protocol whose congestion control copes better than TCP with lossy, bursty, high-latency links.

## What it costs

- Needs shoop installed on the server and a UDP port range opened in the firewall

## Problems with the evidence

- One timed run; no repetitions or network details
- Pre-alpha protocol: client and server must run the same revision

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> time scp host-in-germany:~/125mb.file .
>
> — [github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afe…](https://github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afeb2e/README.md)

> 1.65s user 2.20s system 2% cpu 2:15.39 total
>
> — [github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afe…](https://github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afeb2e/README.md)

> time shoop host-in-germany:~/125mb.file
>
> — [github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afe…](https://github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afeb2e/README.md)

> 2.39s user 4.53s system 8% cpu 1:18.53 total
>
> — [github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afe…](https://github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afeb2e/README.md)

> From Vietnam, for example, it typically speeds up my downloads by about 2x, if not more for larger files.
>
> — [github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afe…](https://github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afeb2e/README.md)

> It uses SSH to bootstrap authentication and encryption, then uses UDT (a reliable protocol from the 2000s) instead of TCP (a reliable protocol from the 1970s).
>
> — [github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afe…](https://github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afeb2e/README.md)

> **DO NOT USE THIS FOR SECURITY SENSITIVE MATERIAL.**
>
> — [github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afe…](https://github.com/mcginty/shoop/blob/b263bb1ee3e27122ce94cc1fe450cda313afeb2e/README.md)

</details>
