# ajsonrpc (WebSocket JSON-RPC router for Ethereum nodes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Multiplexed WebSocket JSON-RPC router for Ethereum nodes, about 2x the web3 crate on a million concurrent requests.

| | |
|---|---|
| **Beats** | The web3 crate's WebSocket transport, and plain HTTP JSON-RPC through reqwest |
| **Claimed result** | 1 million concurrent eth_syncing requests: ajsonrpc 36.1s vs web3 72.7s ("2.1x faster"); 100 concurrent requests: ajsonrpc 3.1792ms vs web3 5.5222ms vs http (reqwests) 20.674ms ("8x slower") |
| **Workload** | eth_syncing JSON-RPC calls to a geth node over WebSocket (ajsonrpc, web3) or HTTP (reqwest) |
| **Metric** | total time for the batch of requests |
| **Hardware** | Client on an AMD Ryzen 5 2600X (written "26000x"), geth on a Ryzen 9 5950X |
| **Measured** | 2023 |
| **Last commit** | 2023-12-16 |
| **Platforms** | Any Tokio target |
| **Install** | cargo add ajsonrpc |
| **Links** | [repository](https://github.com/tennisbowling/ajsonrpc) · [documentation](https://docs.rs/ajsonrpc) · [benchmark](https://github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8feb668528bc7ff/README.md) |

## Verdict

The 1-million-request table (36.1 s vs 72.7 s for web3) supports about 2x, close to the stated 2.1x. The second claim does not match its own table: at 100 concurrent requests reqwest HTTP takes 20.674 ms against 3.1792 ms, about 6.5x (derived from page data), not 8x. No benchmark code is published and the client and geth ran on different machines.

**Why tier D:** First-party README numbers from a single setup, with no benchmark code in the repository and no toolchain or repetition count.

## Use it when

- Firing very many concurrent JSON-RPC calls at one node over WebSocket

## Skip it when

- You need typed Ethereum APIs or responses whose id is not a string (the router assumes it)

## How it is fast

One WebSocket connection with responses routed to waiting callers by id through oneshot channels, skipping per-request HTTP connections and full response typing.

## What it costs

- Assumes well-formed responses with string ids; dropping a receiver is not supported

## Problems with the evidence

- No benchmark code published
- web3 has been superseded by ethers-rs and alloy, which were not compared
- The 8x HTTP claim is about 6.5x by the table

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Ran on a Ryzen 5 26000x and `geth` was on a Ryzen 9 5950x. All requests were `eth_syncing` requests.
>
> — [github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8fe…](https://github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8feb668528bc7ff/README.md)

> 1 million requests were made concurrently.
>
> — [github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8fe…](https://github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8feb668528bc7ff/README.md)

> | 36.1s                   |  72.7s               |
>
> — [github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8fe…](https://github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8feb668528bc7ff/README.md)

> `ajsonrpc` is 2.1x faster than `web3` in this case.
>
> — [github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8fe…](https://github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8feb668528bc7ff/README.md)

> 100 concurrent requests:
>
> — [github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8fe…](https://github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8feb668528bc7ff/README.md)

> | 3.1792ms                |   5.5222ms           |  20.674ms                       |
>
> — [github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8fe…](https://github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8feb668528bc7ff/README.md)

> "normal" http requests are 8x slower than `ajsonrpc`
>
> — [github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8fe…](https://github.com/tennisbowling/ajsonrpc/blob/068b593282a4d12482b2509ff8feb668528bc7ff/README.md)

</details>
