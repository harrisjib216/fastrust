# drpc (async RPC framework on Tokio)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Protocol Buffers and RPC](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Small Tokio RPC framework with a tag-length-value frame and pluggable serde codecs, measured at twice tarpc's sequential call rate in a benchmark that gives tarpc JSON and drpc bincode.

| | |
|---|---|
| **Beats** | tarpc 0.33 over its serde TCP transport with the JSON codec |
| **Claimed result** | remote_method(i32)->i32, 1 server and 1 client: drpc 49213 ns/op, 20317 QPS vs tarpc 105644 ns/op, 9465 QPS; described as double the QPS of tarpc. |
| **Workload** | 100,000 sequential calls of a method that adds 1 to an i32, client and server in one process over loopback TCP |
| **Metric** | latency per call (ns/op) and calls per second |
| **Hardware** | AMD Ryzen 9 5950X (16 cores), 32 GB RAM |
| **Last commit** | 2023-12-29 |
| **Platforms** | Any Tokio target |
| **Install** | cargo add drpc |
| **Links** | [repository](https://github.com/darkrpc/drpc) · [documentation](https://docs.rs/drpc) · [benchmark](https://github.com/darkrpc/drpc/blob/7d62ca18711c1ef83084960d4909049a52570879/README.md) |

## Verdict

The published run shows 49,213 ns per call against 105,644 ns for tarpc, about 2.1x. In the linked benchmark repository the tarpc side encodes with JSON while drpc uses bincode, and both send one sequential request at a time over loopback, so the gap mixes codec and framework cost and says nothing about concurrent load. The project has had no commits since December 2023.

**Why tier C:** First-party numbers with the CPU stated and the benchmark code public in a separate repository; no rustc version, and the two sides use different serialization formats.

## Use it when

- Simple internal RPC between Rust services where a string-keyed method registry is enough

## Skip it when

- You need schemas, cross-language clients or streaming: tonic/gRPC
- Comparing against tarpc: rerun with tarpc's bincode transport first

## How it is fast

Requests are framed as a fixed 17-byte header (id, ok flag, length) plus payload, the method name is sent as a string prefix, and the payload is serialized once with the chosen serde codec; there is no context propagation or tracing layer.

## What it costs

- Methods are dispatched by string name, without compile-time-checked service traits

## Problems with the evidence

- tarpc was benchmarked with the JSON codec and drpc with bincode
- Single client making sequential calls; no concurrency or payload-size sweep
- Unmaintained since December 2023

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> * Super high performance, double performance(qps) as fast as Tarpc (Google)
>
> — [github.com/darkrpc/drpc/blob/7d62ca18711c1ef83084960d4909049a525708…](https://github.com/darkrpc/drpc/blob/7d62ca18711c1ef83084960d4909049a52570879/README.md)

> | drpc/tokio  | AMD 5950x-16 CPU, 32G mem   |  49213 ns/op   |  20317 QPS/s  |
>
> — [github.com/darkrpc/drpc/blob/7d62ca18711c1ef83084960d4909049a525708…](https://github.com/darkrpc/drpc/blob/7d62ca18711c1ef83084960d4909049a52570879/README.md)

> | tarpc/tokio | AMD 5950x-16 CPU, 32G mem   |  105644 ns/op  |  9465 QPS/s  |
>
> — [github.com/darkrpc/drpc/blob/7d62ca18711c1ef83084960d4909049a525708…](https://github.com/darkrpc/drpc/blob/7d62ca18711c1ef83084960d4909049a52570879/README.md)

> let mut transport = tarpc::serde_transport::tcp::connect("127.0.0.1:10000", Json::default);
>
> — [github.com/darkrpc/bench_rpc/blob/151a2a3912e14dd17a461bab5cca1f045…](https://github.com/darkrpc/bench_rpc/blob/151a2a3912e14dd17a461bab5cca1f0459868ed8/tarpc-server/src/main.rs)

> let c = Client::<BinCodec>::dial("127.0.0.1:10000").await.unwrap();
>
> — [github.com/darkrpc/bench_rpc/blob/151a2a3912e14dd17a461bab5cca1f045…](https://github.com/darkrpc/bench_rpc/blob/151a2a3912e14dd17a461bab5cca1f0459868ed8/drpc-server/src/main.rs)

</details>
