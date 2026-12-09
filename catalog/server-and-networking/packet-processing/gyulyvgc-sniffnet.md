# Sniffnet (PCAP import)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Packet parsing, capture and eBPF](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Rust network-monitoring GUI that imported a 1.6 GB PCAP in about 25 s against Wireshark's 55 s in one run on an old MacBook Air.

| | |
|---|---|
| **Beats** | Wireshark (version not stated) opening the same PCAP file on the same machine |
| **Claimed result** | 1.6 GB PCAP (2.6 million packets): about 25 seconds in Sniffnet vs about 55 seconds in Wireshark, 2.2 times faster, more than 100k packets per second |
| **Workload** | Importing and processing one 1.6 GB PCAP file holding a day of the author's own traffic (2.6 million packets). |
| **Metric** | time to process a capture file |
| **Hardware** | 8-year-old MacBook Air, 1.8 GHz dual-core Intel Core i5 |
| **OS** | macOS |
| **Measured** | 2025-06-27 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Windows, macOS, Linux (GUI, iced) |
| **Install** | cargo install sniffnet --locked (or platform installers) |
| **Links** | [repository](https://github.com/GyulyVGC/sniffnet) · [benchmark](https://sniffnet.net/news/v1.4/) |

## Verdict

The only number is one run: a 1.6 GB, 2.6-million-packet capture took about 25 s in Sniffnet and about 55 s in Wireshark on an 8-year-old dual-core MacBook Air, 2.2x. Wireshark performs full protocol dissection of every packet while Sniffnet aggregates connections, versions are not given, and there is no repeatable benchmark.

**Why tier C:** First-party release announcement with a single timed run on a stated laptop; no benchmark code, Wireshark version or repetition.

## Use it when

- You want an overview of hosts, connections and traffic volumes in a large capture quickly
- You want to start looking at the data before the whole file has been parsed

## Skip it when

- You need per-packet protocol dissection, filters on dissected fields or stream reassembly, which is Wireshark's job and part of why it is slower
- You need a measured, repeatable throughput figure: there is only one anecdotal run

## How it is fast

Sniffnet parses headers (via libpcap and etherparse) and aggregates traffic into connections and hosts instead of building Wireshark's full per-packet dissection tree, and it streams results to the UI while the file is still being read.

## What it costs

- Much shallower analysis than Wireshark

## Problems with the evidence

- One run on one file from one machine, with Wireshark's version and settings not stated
- Not like-for-like: Wireshark fully dissects each packet while Sniffnet computes aggregate statistics
- Measured for v1.4 in June 2025; the current release is 1.6 and the number has not been updated

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-08</summary>

> processing a pcap file of 1.6 gb (2.6 million packets)
>
> — [sniffnet.net/news/v1.4/](https://sniffnet.net/news/v1.4/)

> it takes just about 25 seconds to process the file on an 8-years old MacBook Air (1,8 GHz dual-core Intel Core i5). This corresponds to more than 100k packets per second, making it 2.2 times faster than Wireshark on the same machine, which takes about 55 seconds to process the file.
>
> — [sniffnet.net/news/v1.4/](https://sniffnet.net/news/v1.4/)

> it also allows to preview and interact with the data while it's being processed
>
> — [sniffnet.net/news/v1.4/](https://sniffnet.net/news/v1.4/)

</details>
