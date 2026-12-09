# rhttp (Dart/Flutter HTTP client on reqwest)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Dart and Flutter packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (reqwest, called from Dart through flutter_rust_bridge)` · `MIT` · 🟢 active

> A Flutter HTTP client on Rust's reqwest; about 2x faster than package:http for many small downloads and 5x for large ones in the author's 2024 run.

| | |
|---|---|
| **Beats** | package:http 1.2.2 (on dart:io HttpClient), and dio 5.5.0+1 |
| **Claimed result** | Total time, Flutter release build against a local Node.js server: 1 KB x 10000: rhttp 1010 ms, http 2174 ms, dio 2758 ms; 10 MB x 100: rhttp 2394 ms, http 12527 ms, dio 13091 ms. About 2.2x (small) and 5.2x (large) faster than package:http (derived from page data) |
| **Workload** | Sequential GET requests from a Flutter release build to a local Node.js server: 10,000 1 KB responses and 100 10 MB responses. |
| **Metric** | time (total) |
| **Toolchain** | rhttp 0.3.0 (flutter_rust_bridge over reqwest), http 1.2.2, dio 5.5.0+1; Flutter version not stated |
| **Measured** | 2024 |
| **Last commit** | 2026-09-20 |
| **Platforms** | Flutter on Android, iOS, macOS, Windows and Linux; no web |
| **Install** | flutter pub add rhttp (RhttpCompatibleClient plugs into package:http code) |
| **Links** | [repository](https://codeberg.org/Tienisto/rhttp) · [documentation](https://pub.dev/packages/rhttp) · [benchmark](https://github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff4ff1/benchmark/README.md) |

## Verdict

In the author's run against a local Node.js server, 10,000 1 KB downloads took 1010 ms with rhttp against 2174 ms with package:http and 2758 ms with dio, and 100 10 MB downloads 2394 ms against 12527 and 13091 ms: about 2.2x and 5.2x faster than package:http (derived from page data). The README undersells the small-file case as 'a bit faster'. The numbers are from rhttp 0.3.0 in 2024 and have not been rerun.

**Why tier C:** First-party; benchmark app and server are in the repository and package versions are stated, but the device, Flutter version and run count are not.

## Use it when

- Flutter apps that download large files or make many requests and want HTTP/2 or HTTP/3
- Desktop and mobile targets that need one client with certificate pinning, proxies and custom DNS

## Skip it when

- Flutter web, which is not supported
- App size matters more than throughput: it adds about 2 MB per architecture

## How it is fast

dart:io's HttpClient parses HTTP and delivers the body as a Dart stream of chunks; rhttp does connection handling, TLS and body reading in reqwest on a Rust runtime and passes complete buffers to Dart over FFI, which pays off most on large bodies. It also brings HTTP/2 and HTTP/3, which dart:io lacks by default.

## What it costs

- Native libraries in the app bundle (2 MB on arm64, 6 MB for all architectures)
- A different API from dart:io, with compatibility adapters for http and dio

## Problems with the evidence

- Numbers are from rhttp 0.3.0 (2024) with no device or Flutter version stated
- Local loopback server; real networks shrink the gap for small requests

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> This package is a Dart wrapper around the [reqwest](https://crates.io/crates/reqwest) crate, which is a fast and reliable HTTP client for Rust.
>
> — [github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff…](https://github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff4ff1/rhttp/README.md)

> **ARCHIVE NOTICE:** This repository has been archived. Follow development on [Codeberg](https://codeberg.org/Tienisto/rhttp).
>
> — [github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff…](https://github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff4ff1/rhttp/README.md)

> rhttp is much faster at downloading large files and a bit faster at downloading small files compared to the default HTTP client in Dart.
>
> — [github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff…](https://github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff4ff1/rhttp/README.md)

> Referred packages: [dio](https://pub.dev/packages/dio) (5.5.0+1), [http](https://pub.dev/packages/http) (1.2.2), [rhttp](https://pub.dev/packages/rhttp) (0.3.0)
>
> — [github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff…](https://github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff4ff1/rhttp/README.md)

> The APK size will increase by 2 MB on arm64 and 6 MB if compiled for all architectures (x64, arm32, arm64).
>
> — [github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff…](https://github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff4ff1/rhttp/README.md)

> ## 1 KB x 10000 - rhttp: 1010 ms - http: 2174 ms - dio: 2758 ms
>
> — [github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff…](https://github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff4ff1/benchmark/README.md)

> ## 10 MB x 100 - rhttp: 2394 ms - http: 12527 ms - dio: 13091 ms
>
> — [github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff…](https://github.com/Tienisto/rhttp/blob/89621bfbcc67e8d370920fb73467bfbce3ff4ff1/benchmark/README.md)

</details>
