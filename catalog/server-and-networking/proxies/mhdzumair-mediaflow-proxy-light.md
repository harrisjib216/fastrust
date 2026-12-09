# MediaFlow Proxy Light (Rust rewrite of the MediaFlow streaming proxy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust drop-in for the Python MediaFlow streaming proxy; 1.3-4x the throughput at a seventh of the memory in its author's nginx-upstream benchmark.

| | |
|---|---|
| **Beats** | mediaflow-proxy, the same author's Python (uvicorn, uvloop, aiohttp) streaming proxy, 8 workers |
| **Claimed result** | Throughput (Rust vs Python): c=10 1489 vs 368 MB/s (4.04×); c=20 1489 vs 611 (2.44×); c=30 1479 vs 925 (1.60×); c=50 1452 vs 1155 (1.26×); c=100 1222 vs 763 (1.60×). Latency c=10 45 vs 186 ms ('+313%'). Memory 195 vs 1461 MB at c=10 (7.5× less). AES-128-CTR ~19 GB/s vs PyCryptodome ~460 MB/s (~41×), OpenSSL 19.0 GB/s |
| **Workload** | Proxying a 7 MB random file from a local nginx 1.29 at 10-100 concurrent requests, driven by a Go client; separately AES-128-CTR and CENC segment decryption |
| **Metric** | Throughput (MB/s), average latency, summed CPU and RSS (median of 5 timed rounds) |
| **Hardware** | Apple Silicon (ARM64), 8 cores (model not named) |
| **OS** | macOS |
| **Toolchain** | Release build with lto=fat, codegen-units=1; 8 actix-web workers vs 8 uvicorn workers; Go 1.25 client |
| **Last commit** | 2026-06-03 |
| **Platforms** | Linux (release binaries and Docker images); macOS for development |
| **Install** | Release binary from GitHub releases, or the Docker image |
| **Links** | [repository](https://github.com/mhdzumair/mediaflow-proxy-light) · [documentation](https://mhdzumair.github.io/mediaflow-proxy-light/) · [benchmark](https://github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d8610781d1c070a4d142781aa3f/docs/benchmark.md) |

## Verdict

Proxying a 7 MB file from a native nginx 1.29 upstream on an 8-core Apple Silicon machine, the Rust proxy delivered 1489 vs 368 MB/s at 10 concurrent clients (4.04x) narrowing to 1.26x at 50, with about 200 MB of memory against roughly 1.5 GB for Python's eight workers, and medians of five timed rounds. Two framings overstate it: '+313% faster' latency is 45 vs 186 ms, about 4.1x lower (derived from page data), and the ~41x AES-CTR gain compares the Rust aes crate with PyCryptodome while OpenSSL on the same machine matched Rust at 19.0 GB/s, so a Python build using OpenSSL would close most of that gap.

**Why tier C:** First-party, with a committed Go load client, nginx config and step-by-step reproduction; the machine is only 'Apple Silicon (ARM64), 8-core' and no run date is given.

## Use it when

- Self-hosting MediaFlow-style HLS/DASH proxying on small VPS instances where Python's per-worker memory is the limit

## Skip it when

- You depend on Python-side MediaFlow extensions or plugins that the Rust reimplementation does not cover

## How it is fast

One multi-threaded actix-web process streams upstream bodies through without buffering them whole and reuses upstream connections through a per-host limiter, instead of eight forked Python workers each holding its own interpreter and connection pools; DRM segments are decrypted with the RustCrypto aes crate using ARMv8 crypto instructions.

## What it costs

- A separate codebase that must track the Python project's features

## Problems with the evidence

- Percentage latency figures ('+313% faster') overstate the ratio; it is about 4x lower
- The AES comparison is against PyCryptodome; OpenSSL matched the Rust throughput
- Both proxies, the client and nginx share one unnamed Apple Silicon machine; Python throughput fell again at c=100

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> A lightweight, drop-in-compatible reimplementation of [MediaFlow Proxy](https://github.com/mhdzumair/mediaflow-proxy), optimised for throughput and low latency.
>
> — [github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d86107…](https://github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d8610781d1c070a4d142781aa3f/README.md)

> | **Machine**         | Apple Silicon (ARM64), 8-core |
>
> — [github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d86107…](https://github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d8610781d1c070a4d142781aa3f/docs/benchmark.md)

> | **Rust proxy**      | mediaflow-proxy-light, 8 actix-web workers, release build (`lto=fat`, `codegen-units=1`) | | **Python proxy**    | mediaflow-proxy, 8 uvicorn workers (uvloop + aiohttp) | | **Benchmark client**| Go 1.25 HTTP client — compiled, goroutine-per-request, no GIL | | **Upstream server** | **nginx 1.29** native build — industry-standard C server | | **Methodology**     | 5 global w…
>
> — [github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d86107…](https://github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d8610781d1c070a4d142781aa3f/docs/benchmark.md)

> | 10  | **45 ms** | 186 ms     | **+313%**    | **1489 MB/s**| 368 MB/s    | **4.04×**  | **195 MB** | 1461 MB |
>
> — [github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d86107…](https://github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d8610781d1c070a4d142781aa3f/docs/benchmark.md)

> | 20          | **1489 MB/s** | 611 MB/s   | **2.44×**    | | 30          | **1479 MB/s** | 925 MB/s   | **1.60×**    | | 50          | **1452 MB/s** | 1155 MB/s  | **1.26×**    | | 100         | **1222 MB/s** | 763 MB/s   | **1.60×**    |
>
> — [github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d86107…](https://github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d8610781d1c070a4d142781aa3f/docs/benchmark.md)

> | 10          | **195 MB** | 1461 MB   | **7.5× less**  |
>
> — [github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d86107…](https://github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d8610781d1c070a4d142781aa3f/docs/benchmark.md)

> | **Rust** (`aes` crate, ARMv8 CE)               | **~19 GB/s**  | | OpenSSL `aes-128-ctr` (verification baseline)  | 19.0 GB/s    | | **Python** (PyCryptodome)                      | ~460 MB/s     | | **Speedup**                                    | **~41×**      |
>
> — [github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d86107…](https://github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d8610781d1c070a4d142781aa3f/docs/benchmark.md)

> dd if=/dev/urandom of=/tmp/test.bin bs=1M count=7
>
> — [github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d86107…](https://github.com/mhdzumair/mediaflow-proxy-light/blob/a50f1a254bbc7d8610781d1c070a4d142781aa3f/tools/benchmark/README.md)

</details>
