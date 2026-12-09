# connectrpc (connect-rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Protocol Buffers and RPC](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> ConnectRPC (Connect, gRPC and gRPC-Web) for Rust on hyper and Tower; matches tonic on ordinary RPCs and beats it on decode-heavy messages thanks to buffa's zero-copy protobuf.

| | |
|---|---|
| **Beats** | tonic with prost (the default Rust gRPC stack), plus tonic over Google's protobuf v4 (upb) via grpc-rust |
| **Claimed result** | Same server host, client fixed: unary_small 79.7 vs tonic 78.8 μs; 64-byte echo at c=256 271,985 vs 264,772 req/s; 50-record log batch 218.5 vs 303.1 μs at concurrency 1 ('39% longer with prost') and 138,599 vs 120,011 req/s at c=256 ('13% fewer'); tonic over upb is within 4% on log ingest |
| **Workload** | Unary, streaming, echo and log-ingest RPCs between client and server on one host over loopback, Criterion at concurrency 1 and closed-loop load at c=16 to 256 |
| **Metric** | latency per request (μs) and throughput (req/s) |
| **Hardware** | AWS c7i.metal-24xl (Intel Xeon Platinum 8488C, turbo disabled), bare metal |
| **Measured** | 2026-09 |
| **Last commit** | 2026-10-22 |
| **Platforms** | portable; Tower-based servers and clients, with a browser/wasm example |
| **Install** | cargo add connectrpc |
| **Links** | [repository](https://github.com/connectrpc/connect-rust) · [documentation](https://docs.rs/connectrpc) · [benchmark](https://github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e4808c8d56b6a458/README.md) |

## Verdict

On the same hyper/h2 stack the framework itself is at parity with tonic: small unary calls, echo throughput and streams are within 3%. The real gains on decode-heavy log batches (tonic takes 39% longer per request and serves 13% fewer at c=256) come from the buffa protobuf library rather than the RPC layer, and tonic over upb gets within 4% of them.

**Why tier C:** Detailed first-party benchmarks with raw tables, hardware (bare-metal c7i.metal-24xl, turbo off) and run commands, but no rustc version or build profile stated.

## Use it when

- You want Connect or gRPC-Web alongside gRPC from one Rust server
- Your messages are large or field-heavy, where buffa's zero-copy decoding cuts per-request CPU

## Skip it when

- You only need small gRPC calls on an existing tonic service: the measured difference is within 3%

## How it is fast

It uses buffa, whose message views borrow string data from the request buffer, where prost allocates a String per field and a HashMap per map; the RPC dispatch and framing cost about the same as tonic's.

## What it costs

- Ties you to buffa-generated types rather than prost's

## Problems with the evidence

- First-party; client and servers ran on the same host over loopback
- The tonic-protobuf arm's log-ingest c=256 cell measured 23% lower on a second pass
- The unary_large row depends on what the bench process ran before it (4,486 μs in the full suite, 3,298 μs filtered)

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Unless a subsection says otherwise, the numbers were measured 2026-09 on a bare-metal AWS c7i.metal-24xl (Intel Xeon Platinum 8488C, turbo disabled), with client and servers on the same host over loopback.
>
> — [github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e48…](https://github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e4808c8d56b6a458/README.md)

> The short version: on small unary calls, echo throughput, and 10-message client and server streams, the two tonic configurations are within 3% of connectrpc-rs. The differences on log batches and large payloads come from the proto library. At concurrency 1, a 50-record log-batch request takes 39% longer with prost than with buffa's zero-copy views, and 16% longer with upb. Under load, tonic serves…
>
> — [github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e48…](https://github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e4808c8d56b6a458/README.md)

> | unary_small (1 int32 + nested msg) | 79.7 | 78.8 (−1%) | 78.4 (−2%) |
>
> — [github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e48…](https://github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e4808c8d56b6a458/README.md)

> | unary_logs_50 (50 log records, ~22 KB) | 218.5 | 303.1 (+39%) | 253.5 (+16%) |
>
> — [github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e48…](https://github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e4808c8d56b6a458/README.md)

> 64-byte string echo, 8 h2 connections (to avoid single-connection mutex
>
> — [github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e48…](https://github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e4808c8d56b6a458/README.md)

> | c=256 | 271,985 | 264,772 (−3%) | 262,920 (−3%) |
>
> — [github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e48…](https://github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e4808c8d56b6a458/README.md)

> | c=256 | 138,599 | 120,011 (−13%) | 133,558 (−4%) |
>
> — [github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e48…](https://github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e4808c8d56b6a458/README.md)

> This is where the proto library matters: buffa's views borrow string data from
>
> — [github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e48…](https://github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e4808c8d56b6a458/README.md)

> Identical binaries on the same instance type and kernel measured the connectrpc-rs arm at 4,486 μs in the full suite and at 3,298 μs
>
> — [github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e48…](https://github.com/connectrpc/connect-rust/blob/bd2ab674786971ca10cc2c23e4808c8d56b6a458/README.md)

</details>
