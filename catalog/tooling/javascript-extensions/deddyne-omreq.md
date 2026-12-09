# omreq (Chrome-fingerprint HTTP client for Node.js and Bun on Rust wreq + BoringSSL)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (wreq on BoringSSL, via napi) with a TypeScript API` · `MIT` · 🟢 active

> An HTTP client for Node.js and Bun that impersonates Chrome's TLS/HTTP2/QUIC fingerprint from Rust, measured at about 2.4-3.3x the requests per second of built-in fetch on loopback HTTP/1.1.

| | |
|---|---|
| **Beats** | The runtime's built-in fetch (undici in Node.js) for plain HTTP/1.1; wreq-js 3.2.0, another wreq-based napi client, for the TLS HTTP/2 rows |
| **Claimed result** | README: 'up to 43% faster than wreq-js and up to 3× faster than fetch'; Node 26, Apple M4, req/s omreq / wreq-js / fetch: GET 2 B c=20 101.4k / 94.4k / 36.6k; GET 4 KiB c=20 97.3k / 91.0k / 39.8k; POST 32 B c=20 93.6k / 88.9k / 28.8k; TLS HTTP/2 GET 2 B c=20 86.1k / 60.4k / not measured. About 2.8x, 2.4x and 3.3x fetch (derived from page data). |
| **Workload** | Loopback requests per second from one client process against a separate Node.js bench server (scripts/compare/server.mjs) mirroring wreq-js's routes: small GET, 4 KiB GET and small POST over plain HTTP/1.1, plus TLS HTTP/2 GETs, at 20 concurrent requests. |
| **Metric** | throughput (requests per second) |
| **Hardware** | Apple M4 |
| **OS** | macOS |
| **Toolchain** | Node.js 26 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Node.js 22+ and Bun on macOS 26+ arm64, Linux x64 (glibc 2.35+) and Windows x64 (prebuilt binaries) |
| **Install** | npm install omreq |
| **Links** | [repository](https://github.com/Deddyne/omreq) · [documentation](https://www.npmjs.com/package/omreq) · [benchmark](https://github.com/Deddyne/omreq/blob/5a2c5877107ed63196e27630e28d815167773e55/README.md) |

## Verdict

On loopback plain HTTP/1.1 at 20 concurrent requests the author measured 101.4k vs 36.6k req/s for a 2-byte GET, 97.3k vs 39.8k for 4 KiB and 93.6k vs 28.8k for a 32-byte POST, about 2.4-3.3x the built-in fetch (derived from page data), which supports the 'up to 3x' headline. The harness is in the repository; the TLS HTTP/2 rows only compare it with wreq-js, since fetch was not measured there.

**Why tier C:** First-party numbers with the harness (scripts/compare) in the repository and the machine and runtime stated (Apple M4, Node 26), but no raw result file, sample counts or Rust toolchain in the README.

## Use it when

- You need Chrome's TLS/HTTP2/HTTP3 fingerprint from Node.js or Bun and want high request rates
- You make many small requests where client-side per-request overhead in fetch is the bottleneck

## Skip it when

- You don't need browser impersonation: fetch or undici's own Client/Pool APIs avoid a native dependency
- Your requests are dominated by network latency or large transfers, where client overhead matters little
- You need a platform without a prebuilt binary (e.g. Linux arm64, Intel macOS)

## How it is fast

Connection pooling, HTTP parsing, TLS and decompression run in Rust (wreq/BoringSSL on Tokio) with one native call per request, and small response bodies come back together with the headers, so less per-request work runs on the JavaScript event loop than in undici's JavaScript HTTP stack.

## What it costs

- Native addon with prebuilt binaries for three platforms only
- Different API from fetch (createClient, explicit dispose/close)

## Problems with the evidence

- Loopback micro-benchmark on one machine; the README gives no sample counts or variance even though the harness computes confidence intervals
- fetch was only measured on plain HTTP/1.1; the TLS HTTP/2 rows compare omreq with wreq-js only
- The bench server is a single Node.js process, which may cap the highest rates

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Rust + BoringSSL in-process: up to **43% faster than wreq-js** and **up to 3× faster than `fetch`**.
>
> — [github.com/Deddyne/omreq/blob/5a2c5877107ed63196e27630e28d815167773…](https://github.com/Deddyne/omreq/blob/5a2c5877107ed63196e27630e28d815167773e55/README.md)

> Against [wreq-js](https://github.com/sqdshguy/wreq-js) 3.2.0 (same `wreq` engine) and built-in `fetch`. Node 26, Apple M4, requests per second:
>
> — [github.com/Deddyne/omreq/blob/5a2c5877107ed63196e27630e28d815167773…](https://github.com/Deddyne/omreq/blob/5a2c5877107ed63196e27630e28d815167773e55/README.md)

> | GET 2 B, c=20 | **101.4k** | 94.4k | 36.6k | | GET 4 KiB, c=20 | **97.3k** | 91.0k | 39.8k | | POST 32 B, c=20 | **93.6k** | 88.9k | 28.8k | | TLS HTTP/2 GET 2 B, c=20 | **86.1k** | 60.4k | — |
>
> — [github.com/Deddyne/omreq/blob/5a2c5877107ed63196e27630e28d815167773…](https://github.com/Deddyne/omreq/blob/5a2c5877107ed63196e27630e28d815167773e55/README.md)

> const engines = target === 'plain' ? ['omreq', 'wreq-js', 'fetch'] : ['omreq', 'wreq-js'];
>
> — [github.com/Deddyne/omreq/blob/5a2c5877107ed63196e27630e28d815167773…](https://github.com/Deddyne/omreq/blob/5a2c5877107ed63196e27630e28d815167773e55/scripts/compare/wreq-js.mjs)

</details>
