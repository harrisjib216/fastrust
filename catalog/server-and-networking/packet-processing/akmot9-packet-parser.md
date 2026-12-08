# packet_parser (Ethernet-to-application packet parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Packet parsing, capture and eBPF](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Zero-copy parser from Ethernet up to the application layer; far faster than etherparse's PacketHeaders, but pnet_packet's views still decode layers 2-4 in about half the time.

| | |
|---|---|
| **Beats** | pnet_packet 0.35.0 (one view per header, every field read through its accessors, with a walk written by the packet_parser authors) and etherparse 0.21.0 (PacketHeaders::from_ethernet_slice, and SlicedPacket followed by to_header on each view) |
| **Claimed result** | packet_parser's L2-L4 comparison (27 November 2026, 13.4.0 plus #393, released as 13.4.1). On frames with no payload, parse takes 35 to 58 ns: 0.6 to 0.9 times the cost of etherparse's views (59 to 68 ns), 1.1 to 2 times the cost of pnet_packet reading every field (29 to 44 ns), and 4.8 to 7.5 times faster than etherparse::PacketHeaders (198 to 430 ns). On whole captures parse takes 69 to 143 ns, 2 to 4 times pnet_packet, because it also decodes layer 7. Corpus 4sics (239,267 frames), ns per frame: slicing etherparse 16.9, pnet_packet 9.1; full decode etherparse PacketHeaders 184.6, etherparse SlicedPacket + to_header 57.5, pnet_packet 32.3, packet_parser 69.0. Before #393, 13.4.0 took 73 to 86 ns on payload-less frames and 158 to 382 ns on whole captures |
| **Workload** | Decoding Ethernet frames already loaded in memory, from layer 2 to TCP, UDP or ICMP, at two levels: slicing (headers located and lengths checked, fields not read) and full decode (every field from Ethernet to layer 4 read and stored). Frames come from three versioned captures (the 4SICS ICS capture, The Ultimate PCAP, and the crate's own 12-capture subset); a frame is timed only if all six readings agree on addresses, layer-4 protocol, ports and payload length. packet_parser has no slicing level and its parse also identifies and decodes the application protocol and follows tunnels. |
| **Metric** | time per frame |
| **Hardware** | Intel Xeon processor @ 2.10GHz, one core of a shared virtual machine (process pinned with taskset -c 3), governor not exposed |
| **OS** | Linux 6.18.44 |
| **Toolchain** | rustc 1.97.0 (2026-07-07), opt-level 3, lto fat, codegen-units 1 for all three crates; criterion 0.8.2 |
| **Measured** | 2026-11-27 |
| **Last commit** | 2026-11-27 |
| **Platforms** | Pure Rust with no system dependency, tested on Linux and macOS. MSRV 1.88 |
| **Install** | cargo add packet_parser |
| **Links** | [repository](https://github.com/Akmot9/Packet-parser) · [documentation](https://docs.rs/packet_parser) · [benchmark](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/docs/benchmark-l2-l4.md) |

## Verdict

The headline holds only against etherparse's PacketHeaders, whose 9,504-byte result is written for every frame: there packet_parser is 4.8 to 7.5 times faster. On frames with no payload it is also a bit cheaper than etherparse's view-based decode, but reading every field through pnet_packet costs 1.1 to 2 times less, and when only the payload is wanted both other crates slice a frame in 5 to 28 ns while parse takes 35 ns or more. On whole captures parse costs 2 to 4 times pnet_packet, though it also decodes the application layer.

**Why tier A:** The harness (tools/compare, criterion with 100 samples of 5 s, pinned to one core, frames checked for identical readings across crates before timing) and the run commands are public, with the CPU, kernel, rustc version and profile stated. It is first-party: packet_parser's authors wrote the benchmark, the pnet_packet walk and the report, on a shared virtual machine.

## Use it when

- You want one call that decodes a frame through the application protocol, including tunnels such as VXLAN, GRE and PPPoE, and would otherwise chain etherparse or pnet_packet with your own L7 code
- You are using etherparse::PacketHeaders to read every header; parse was 4.8 to 7.5 times faster on payload-less frames in this comparison

## Skip it when

- You only need layers 2 to 4: pnet_packet's views read every field in 29 to 44 ns per frame against 35 to 58 ns for parse on payload-less frames
- You only need to locate the payload: etherparse and pnet_packet slice a frame in 5 to 28 ns, and packet_parser has no slicing mode
- You need TCP or IP reassembly, which packet_parser does not do

## How it is fast

parse walks the frame once and returns a PacketFlow that borrows the packet's bytes (zero-copy), stopping at the first layer it cannot decode instead of failing. Against etherparse::PacketHeaders it wins mainly by not building a large value per frame: etherparse stores IPv6 extension headers inline, so its result is 9,504 bytes and is written for every frame. The 13.4.1 performance review (#393) roughly tripled parse speed on the corpus, mostly in the application-layer step.

## What it costs

- No slicing level: every call reads and stores every field, even when only the payload offset is wanted
- Application-protocol detection is heuristic and best-effort
- Parsing is fail-soft above the link layer: an unknown or damaged layer leaves the following layers empty rather than returning an error

## Problems with the evidence

- First-party benchmark: the packet_parser authors wrote the harness and the pnet_packet walk, which they note someone else would write differently
- A shared virtual machine; the median absolute deviation is often 10% of the value and reaches 20%, so the authors say the ratios hold better than the absolute figures
- Measured on 13.4.0 plus the unreleased #393 changes, which were then released as 13.4.1 the same day
- On whole captures the jobs differ: packet_parser also decodes the application layer and inner tunnel flows, which the other two crates do not, so the 2 to 4 times gap to pnet_packet is not like for like
- Frames only packet_parser can read (PPPoE under a VLAN tag, ARP, LLDP and other non-L4 frames) are excluded from the timing; no crate verifies checksums

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> > Measured on 27 November 2026, on `packet_parser` 13.4.0 plus the
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/docs/benchmark-l2-l4.md)

> - **On frames with no payload, `parse` takes 35 to 58 ns.** That is the   comparison on equal scope, since there is no layer 7 to read. It is 0.6   to 0.9 times the cost of reading every header through the views of   `etherparse` (59 to 68 ns), 1.1 to 2 times the cost of reading every field   through `pnet_packet` (29 to 44 ns), and 4.8 to 7.5 times **faster** than   `etherparse::PacketHeaders` (1…
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/docs/benchmark-l2-l4.md)

> - **On whole captures, `parse` takes 69 to 143 ns**, because it then also   names the application protocol and decodes its header, which the two other   crates do not do. That figure is the price of the whole job, not of   layers 2 to 4: the ratio to `pnet_packet` on these tables (2 to 4) compares   two different jobs.
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/docs/benchmark-l2-l4.md)

> - **Before the performance review of #393**, 13.4.0 as published took 73 to   86 ns on the frames with no payload and 158 to 382 ns on whole captures,   on the same machine and with the same bench: above the view-based decode   of `etherparse`, where `parse` is now below it.
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/docs/benchmark-l2-l4.md)

> - **`packet_parser` has no slicing level.** A program that only needs to   find the transport payload, and reads no field, pays 5 to 28 ns with the   other two crates and 35 ns or more with `parse`.
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/docs/benchmark-l2-l4.md)

> - `etherparse::PacketHeaders` is slow for a reason that has nothing to do   with parsing: the value it returns weighs 9,504 bytes (its IPv6 extension   headers are stored inline), and it is written for every frame. Reading the
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/docs/benchmark-l2-l4.md)

> ## Corpus `4sics`: 239,267 frames  | Crate | Call | Level | ns per frame | ± | M frames/s | Gbit/s | packet_parser = 1 | |---|---|---|---:|---:|---:|---:|---:| | etherparse | `SlicedPacket::from_ethernet` | slicing | 16.9 | 0.97 | 59.3 | 42.3 | 0.24 | | pnet_packet | views, fields not read | slicing | 9.1 | 1.18 | 110.2 | 78.6 | 0.13 | | etherparse | `PacketHeaders::from_ethernet_slice` | full dec…
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/docs/benchmark-l2-l4.md)

> - CPU: Intel(R) Xeon(R) Processor @ 2.10GHz, one core of a virtual machine, governor not exposed - OS: Linux 6.18.44-fc-v880 - Compiler: rustc 1.97.0 (2d8144b78 2026-07-07), profile `opt-level = 3`, `lto = "fat"`, `codegen-units = 1` - Crates: packet_parser 13.4.0 plus #393 (this repository), etherparse 0.21.0, pnet_packet 0.35.0, criterion 0.8.2
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/docs/benchmark-l2-l4.md)

> taskset -c 3 cargo bench --manifest-path tools/compare/Cargo.toml
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/docs/benchmark-l2-l4.md)

> - **The `pnet_packet` walk is ours** (`tools/compare/src/lib.rs`),   since the crate has none. It does the checks without which it would read   outside the frame, and no more. Someone else would write it differently.
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/docs/benchmark-l2-l4.md)

> - **One machine, a shared virtual machine**: the ratios hold better than the   absolute figures. The median absolute deviation given in the tables is   often 10 % of the value and reaches 20 %: a figure moves by as much from   one run to the next.
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/docs/benchmark-l2-l4.md)

> Correctif, sans rupture : `parse` est environ trois fois plus rapide sur le corpus, a comportement constant (#393)
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/CHANGELOG.md)

> Next to `etherparse` and `pnet_packet`, on the same frames from Ethernet to TCP, UDP and ICMP: docs/benchmark-l2-l4.md.
>
> — [github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c3…](https://github.com/Akmot9/Packet-parser/blob/e8577fb9a375378b7a412e4727c0c347a3a17886/README.md)

</details>
