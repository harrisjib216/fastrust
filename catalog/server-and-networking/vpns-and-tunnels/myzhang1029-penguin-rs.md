# Rusty Penguin (TCP/UDP tunnel over WebSocket)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [VPNs and tunnels](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR GPL-3.0-or-later` · 🟢 active

> Rust rewrite of the chisel WebSocket tunnel that pushed 29.2 Gbit/s over loopback against chisel's 6.07 (15.4 vs 5.00 with TLS) in the author's iperf3 test.

| | |
|---|---|
| **Beats** | chisel (Go TCP/UDP-over-HTTP tunnel, jpillora/chisel at commit 927abde999 from June 2026) |
| **Claimed result** | iperf3 over loopback through the tunnel: without TLS, chisel 6.07 Gbits/sec vs penguin 29.2 Gbits/sec; with TLS, 5.00 vs 15.4 Gbits/sec; README: "about 3-4x faster". That is 4.8x without TLS and 3.1x with TLS (derived from page data) |
| **Workload** | A single 10-second iperf3 TCP stream to 127.0.0.1 forwarded through each tunnel client and server on the same machine, with and without TLS |
| **Metric** | throughput (Gbit/s) |
| **Measured** | 2026-07 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Linux, macOS, Windows, BSD (prebuilt nightly binaries) |
| **Install** | cargo install rusty-penguin |
| **Links** | [repository](https://github.com/myzhang1029/penguin-rs) · [documentation](https://docs.rs/rusty-penguin) · [benchmark](https://github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd22247883acc800af/README.md) |

## Verdict

The author's July 2026 iperf3 runs against a current chisel commit show 29.2 vs 6.07 Gbit/s without TLS and 15.4 vs 5.00 Gbit/s with TLS, 4.8x and 3.1x, which matches or exceeds the stated 3-4x. It is a single loopback throughput test on an unnamed machine, so it says little about latency or real networks.

**Why tier C:** First-party "crude testing" with commits of both tools pinned and raw iperf3 output shown, but no hardware, OS or build settings and a single 10-second run each.

## Use it when

- You tunnel TCP/UDP through HTTP(S)/WebSocket where only web traffic is allowed and throughput matters
- You want PSK or mutual-TLS authentication, unix sockets, HTTP or transparent proxy modes

## Skip it when

- You need chisel's SSH-based user/password authentication or its exact protocol
- You need a real VPN (layer 3); this forwards individual ports

## How it is fast

Streams are multiplexed directly over a WebSocket with its own lightweight framing (penguin-mux) on Tokio, without chisel's inner SSH layer, so each byte is framed and encrypted once (by TLS) instead of twice.

## What it costs

- No SSH layer: security rests on TLS plus a WebSocket PSK or mTLS
- Different wire protocol, so penguin clients cannot talk to chisel servers

## Problems with the evidence

- Single 10-second loopback runs on an unnamed machine; latency, many connections and real WAN paths are not measured
- Part of the gap comes from features penguin drops (no inner SSH encryption), so it is not like-for-like with chisel's security model

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Higher performance: my crude testing on my machine reveals that `penguin` is   about 3-4x faster than `chisel` on my machine (`penguin` commit `b423b18ab5` vs   `chisel` commit `927abde999`).
>
> — [github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd2224…](https://github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd22247883acc800af/README.md)

> $ iperf3 -c 127.0.0.1 # chisel without TLS [ ID] Interval           Transfer     Bitrate         Retr [  5]   0.00-10.00  sec  7.06 GBytes  6.07 Gbits/sec    0            sender
>
> — [github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd2224…](https://github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd22247883acc800af/README.md)

> $ iperf3 -c 127.0.0.1 # penguin without TLS [ ID] Interval           Transfer     Bitrate         Retr [  5]   0.00-10.01  sec  34.0 GBytes  29.2 Gbits/sec    0            sender
>
> — [github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd2224…](https://github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd22247883acc800af/README.md)

> $ iperf3 -c 127.0.0.1 # chisel with TLS [ ID] Interval           Transfer     Bitrate         Retr [  5]   0.00-10.00  sec  5.82 GBytes  5.00 Gbits/sec    0            sender
>
> — [github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd2224…](https://github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd22247883acc800af/README.md)

> $ iperf3 -c 127.0.0.1 # penguin with TLS [ ID] Interval           Transfer     Bitrate         Retr [  5]   0.00-10.01  sec  18.0 GBytes  15.4 Gbits/sec    0            sender
>
> — [github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd2224…](https://github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd22247883acc800af/README.md)

> There is no internal SSH tunnels because it results in double encapsulation   when used with HTTPS/WSS.
>
> — [github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd2224…](https://github.com/myzhang1029/penguin-rs/blob/a07e7faa9bc1f85728d8afbd22247883acc800af/README.md)

</details>
