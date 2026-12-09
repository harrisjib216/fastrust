# zap (minihttp-based web framework)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Tiny 2017 web framework on tokio-minihttp that served 2.96x Iron's hello-world requests per second; abandoned along with its tokio-proto base.

| | |
|---|---|
| **Beats** | Iron (the synchronous hyper-based framework of 2017), hello-world handler |
| **Claimed result** | Hello world, wrk -t16 -c500 -d10s on an Intel Core i7-6700K: zap 912832.31 requests/s vs Iron 307581.17 requests/s, 2.96 times faster; transfer 40.90MB/s vs 33.44MB/s. |
| **Workload** | Plain-text 'Hello World!' response to GET /, 16 wrk threads with 500 connections for 10 seconds; zap on 8 server threads |
| **Metric** | throughput (requests/s) |
| **Hardware** | Intel Core i7-6700K, 16 GB DDR4-2400 |
| **Toolchain** | cargo run --release (rustc version not stated) |
| **Measured** | 2017-11 |
| **Last commit** | 2018-04-13 |
| **Platforms** | Unix and Windows via tokio 0.1 (tokio-proto) |
| **Install** | cargo add zap@0.0.4 |
| **Links** | [repository](https://github.com/oltdaniel/zap) · [documentation](https://docs.rs/zap) · [benchmark](https://github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230ddee1/Readme.md) |

## Verdict

The README's wrk run shows 912,832 requests/s against Iron's 307,582 (2.96x) for a hello-world handler, which is plausible for a pipelined tokio-minihttp server against Iron's thread pool. But it is a single hello-world test whose responses carry far fewer bytes than Iron's, and both frameworks and zap's tokio-proto foundation have been abandoned for years, so the number says nothing about choosing a framework today.

**Why tier C:** First-party wrk numbers with the command, server code and CPU stated; no rustc version, Iron version or full wrk output in the README.

## Use it when

- Studying how a minimal pipelined HTTP server on futures 0.1 was put together

## Skip it when

- Any production use: it predates async/await and depends on deprecated tokio-proto; use axum or actix-web

## How it is fast

It is a thin layer over tokio's minihttp example: a hand-written HTTP/1.1 codec on tokio-proto's pipelined server, one event loop per thread, and minimal response headers, where Iron ran on synchronous hyper 0.10 with blocking worker threads.

## What it costs

- No URL or body parsing at the time of the benchmark (listed as to-do)
- Futures 0.1 API

## Problems with the evidence

- Hello-world only; zap's responses averaged far fewer bytes than Iron's (40.90MB/s at 912,832 requests/s against 33.44MB/s at 307,581), so less work per response
- Iron and zap are both abandoned, and neither is a current default
- Detailed results were on a GitHub wiki page that was not checked

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> So `zap` is not only fast, it is wapping **2.96** times faster than [iron](https://github.com/iron/iron), which is based on [hyper](https://github.com/hyperium/hyper).
>
> — [github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230dd…](https://github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230ddee1/Readme.md)

> The benchmark results have been computed with this command: `wrk -t16 -c500 -d10s http://127.0.0.1:8080 --latency`
>
> — [github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230dd…](https://github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230ddee1/Readme.md)

> - Intel Core I7-6700K, hyper-threaded
>
> — [github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230dd…](https://github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230ddee1/Readme.md)

> Requests/sec: 307581.17 Transfer/sec:     33.44MB
>
> — [github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230dd…](https://github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230ddee1/Readme.md)

> Requests/sec: 912832.31 Transfer/sec:     40.90MB
>
> — [github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230dd…](https://github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230ddee1/Readme.md)

> **This code is based on tokio's minihttp project, so a big thanks to them.**
>
> — [github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230dd…](https://github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230ddee1/Readme.md)

> server.threads(8);
>
> — [github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230dd…](https://github.com/oltdaniel/zap/blob/ad2e5e4e0829b8ec9e8622f9e3a3561e230ddee1/Readme.md)

</details>
