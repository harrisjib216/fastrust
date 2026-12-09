# litep2p (libp2p-compatible networking library, Polkadot's network backend)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Peer-to-peer networking](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A libp2p-compatible P2P stack that runs Polkadot's networking on about half the CPU of rust-libp2p and warp-syncs a node about a third faster.

| | |
|---|---|
| **Beats** | rust-libp2p, the network backend of Polkadot SDK nodes before release 2503-7 |
| **Claimed result** | Stabilization post: networking task on a live Kusama validator about 1.3 CPUs vs 2.9-3 CPUs for libp2p; 1000 authority records discovered in 2 minutes vs 10 minutes; litep2p-perf upload ~24% faster (up to 608.78 Mbit/s) and download ~26% faster (615.73 Mbit/s). Earlier side-by-side Kusama nodes: CPU time 0.203 vs 0.568 (2.78 times more resource-efficient); warp sync 526 seconds vs 803 seconds; inbound traffic 761 GiB vs 828 GiB (libp2p an 8% edge), outbound 76.9 GiB vs 71.5 GiB; 500 peers located in 12-14 seconds vs 3-6 seconds for libp2p |
| **Workload** | Polkadot/Kusama nodes run with each network backend: CPU time of the networking task on a validator, warp sync to the chain tip, authority discovery through the Kademlia DHT, and point-to-point transfer speed in the litep2p-perf tool |
| **Metric** | CPU usage, sync time, discovery time and transfer throughput |
| **Hardware** | Live Kusama validator and nodes; machines not stated |
| **Measured** | 2025-07 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows with Tokio; TCP by default, QUIC, WebSocket and WebRTC behind features |
| **Install** | cargo add litep2p |
| **Links** | [repository](https://github.com/paritytech/litep2p) · [documentation](https://docs.rs/litep2p) · [benchmark](https://forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2p-network-backend/13712) |

## Verdict

Parity's measurements on Kusama show litep2p using about half the networking CPU of rust-libp2p (1.3 vs 2.9-3 CPUs on a live validator in 2025; 0.203 vs 0.568 in a 2024 side-by-side), warp-syncing in 526 s instead of 803 s, and moving data about a quarter faster in its perf tool; Polkadot made it the default backend. The 2024 run also found libp2p ahead on Kademlia lookups, inbound traffic and request-response success, and the 2025 post reports the discovery gap reversed.

**Why tier C:** First-party measurements from live Kusama nodes and Parity's litep2p-perf tool, reported in forum posts with charts; hardware, versions and run counts are not given.

## Use it when

- Running Polkadot SDK nodes, where it is now the default network backend
- Building a libp2p-wire-compatible node that only needs the protocols litep2p ships

## Skip it when

- You need rust-libp2p's wider protocol set (gossipsub, relay and hole punching, rendezvous) or its composable behaviours
- Your workload is dominated by request-response success rates, where the 2024 comparison favoured libp2p

## How it is fast

Instead of rust-libp2p's composable NetworkBehaviour/Swarm state machines polled together, each litep2p protocol runs on its own and talks to the transport manager through a per-protocol TransportService over channels, with a narrower feature set chosen for Polkadot (TCP, QUIC, WebSocket and WebRTC; ping, identify, Kademlia, bitswap, mDNS, notifications and request-response).

## What it costs

- Not a drop-in replacement for rust-libp2p: a different API and a smaller set of protocols

## Problems with the evidence

- All numbers are Parity's own, from single live-network runs on unstated hardware where peer churn adds noise, as the 2024 post says
- Throughput figures come from Parity's own perf tool, not an independent harness
- The 2024 run predates the stabilization work; its Kademlia and request-response deficits may no longer apply

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

> LiteP2P consumes approximately half the CPU resources of libp2p
>
> — [forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2…](https://forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2p-network-backend/13712)

> The graph below, taken from a live Kusama validator, illustrates the CPU time spent on the networking task. LiteP2P (left) uses about 1.3 CPUs, while libp2p (right) requires 2.9-3 CPUs.
>
> — [forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2…](https://forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2p-network-backend/13712)

> For instance, LiteP2P discovers 1000 authority records in just 2 minutes, compared to the 10 minutes required by libp2p.
>
> — [forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2…](https://forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2p-network-backend/13712)

> Upload Speeds: LiteP2P is ~24% faster, reaching up to 608.78 Mbit/s.
>
> — [forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2…](https://forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2p-network-backend/13712)

> Download Speeds: LiteP2P is ~26% faster, with a top speed of 615.73 Mbit/s.
>
> — [forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2…](https://forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2p-network-backend/13712)

> This lightweight and efficient alternative to libp2p is now production-ready and is the default network backend in the 2503-7 release.
>
> — [forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2…](https://forum.polkadot.network/t/announcing-the-stabilization-of-the-litep2p-network-backend/13712)

> One of litep2p’s key advantages is its lower CPU consumption, using 0.203 CPU time compared to libp2p’s 0.568, making it 2.78 times more resource-efficient.
>
> — [forum.polkadot.network/t/litep2p-network-backend-updates/9973](https://forum.polkadot.network/t/litep2p-network-backend-updates/9973)

> Litep2p handled 761 GiB of inbound traffic, while libp2p processed 828 GiB, giving libp2p an 8% edge in this category. However, litep2p outperformed libp2p in outbound traffic, handling 76.9 GiB versus libp2p’s 71.5 GiB, providing litep2p a 7% advantage for outbound requests.
>
> — [forum.polkadot.network/t/litep2p-network-backend-updates/9973](https://forum.polkadot.network/t/litep2p-network-backend-updates/9973)

> The warp sync process saw litep2p completing in 526 seconds, compared to libp2p’s 803 seconds, indicating a significant performance gain for litep2p.
>
> — [forum.polkadot.network/t/litep2p-network-backend-updates/9973](https://forum.polkadot.network/t/litep2p-network-backend-updates/9973)

> litep2p located 500 peers (about 25% of the Kusama network) in 12-14 seconds, while libp2p completed the same task in 3-6 seconds.
>
> — [forum.polkadot.network/t/litep2p-network-backend-updates/9973](https://forum.polkadot.network/t/litep2p-network-backend-updates/9973)

> While both backends showed similar numbers of successful request responses, libp2p outperformed litep2p in this area.
>
> — [forum.polkadot.network/t/litep2p-network-backend-updates/9973](https://forum.polkadot.network/t/litep2p-network-backend-updates/9973)

</details>
