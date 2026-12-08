# boring (BoringSSL bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [TLS](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust bindings over C + assembly (BoringSSL)` · `Apache-2.0` · 🟢 active

> rust-openssl-style bindings to BoringSSL, which beats OpenSSL 3.6 by 1.3-2.1x on ECDSA handshakes and resumption but is 24-31% slower on RSA server handshakes.

| | |
|---|---|
| **Beats** | OpenSSL 3.6.1 on x86_64 (2026) and OpenSSL 3.3.2 on arm64 (2024), both built from source and driven from C through openssl-bench. Not native-tls over a distribution's OpenSSL, and BoringSSL was measured as a C library, not through the boring crate. |
| **Claimed result** | Xeon E-2386G, BoringSSL 30cd935 vs OpenSSL 3.6.1: TLS 1.2 AES-128-GCM sending 8291.9 vs 6610.19 MB/s and TLS 1.3 AES-256-GCM sending 7564.71 vs 5844.35; TLS 1.3 receiving 6217.68 vs 6237.52 and TLS 1.2 receiving 6722.26 vs 7129.43 (BoringSSL slower); TLS 1.3 ECDSA server full handshakes 4981.38 vs 3176.58 per second; TLS 1.3 RSA server full handshakes 1302.03 vs 1712.64 and TLS 1.2 1476.66 vs 2154.41 (BoringSSL slower); TLS 1.2 resumed server handshakes 44,429 vs 22,647.1. rustls 0.23.37 in the same run: 6786.26 ECDSA and 2357.36 RSA server handshakes. Ampere Altra, BoringSSL 76968bb3 vs OpenSSL 3.3.2: TLS 1.3 RSA server handshakes 330.484 vs 312.446, TLS 1.2 resumed server handshakes 43356.5 vs 20426.4. Ratios: 1.25x and 1.29x sending, 1.57x ECDSA and 0.76x and 0.69x RSA server handshakes, 1.96x resumption on x86_64; 1.06x and 2.12x on arm64 (derived from page data) |
| **Workload** | openssl-bench (for BoringSSL and OpenSSL) and rustls-bench: a client and server in one process connected through memory buffers (no network or system calls), single-threaded. Bulk transfer with TLS 1.2 AES-128-GCM and TLS 1.3 AES-256-GCM; full handshakes with RSA and ECDSA certificates; resumed handshakes, client and server sides measured separately. |
| **Metric** | throughput |
| **Hardware** | Intel Xeon E-2386G (AVX-512), 32 GB, hyper-threading and frequency scaling disabled (2026); Ampere Altra Q80-30, 80 cores (2024 arm64 rows) |
| **OS** | Debian 12 (Bookworm) |
| **Toolchain** | BoringSSL built with CC=clang CXX=clang++ cmake -DCMAKE_BUILD_TYPE=Release; OpenSSL with ./Configure; make; GCC 12.2.0 / Clang 14.0.6; openssl-bench 82b86b22 |
| **Measured** | 2026-03-07 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Linux, macOS, Windows, Android and iOS where BoringSSL builds; needs CMake and a C/C++ compiler |
| **Install** | cargo add boring (tokio-boring and hyper-boring for async and hyper) |
| **Links** | [repository](https://github.com/cloudflare/boring) · [documentation](https://docs.rs/boring) · [benchmark](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md) |

## Verdict

In the rustls project's March 2026 run on a Xeon E-2386G, BoringSSL beats OpenSSL 3.6.1 in 12 of 16 rows: 1.25-1.29x the sending throughput, 1.4-1.8x the full-handshake rates other than RSA on the server, and 1.3-2.1x the resumption rates. But it accepts RSA full handshakes on the server 24-31% slower than OpenSSL, receives at the same speed or slower, and rustls with aws-lc-rs beats it in 14 of the 16 rows. The numbers are for the C library, so they say what boring can reach, not what the crate was measured at.

**Why tier B:** Independent of boring's and BoringSSL's authors: run by the rustls maintainers with public benchmark code (ctz/openssl-bench), build commands, compilers, CPU and OS stated. Graded B rather than A because it measures BoringSSL's C API, not the boring crate, and the publisher maintains a competing TLS stack.

## Use it when

- You use the openssl crate (or native-tls on Linux) and serve ECDSA certificates or many resumed sessions: boring keeps a rust-openssl-like API, and BoringSSL roughly doubled OpenSSL's TLS 1.2 resumption rate
- You need BoringSSL features such as its FIPS build, post-quantum key exchange or fine control over the ClientHello (wreq builds its browser emulation on it)

## Skip it when

- Servers with RSA certificates: BoringSSL completed RSA server handshakes 24-31% slower than OpenSSL 3.6.1 on x86_64
- You can switch to rustls: with aws-lc-rs it beat BoringSSL in 14 of the 16 rows of the same run, including 1.81x the RSA and 1.36x the ECDSA server handshake rate
- You need a stable API and ABI underneath: BoringSSL's README says third parties should not depend on it

## How it is fast

BoringSSL is Google's trimmed fork of OpenSSL, without OpenSSL 3's provider architecture or much of its legacy code, so less work sits on the handshake and session-resumption paths. The AES-GCM assembly shares ancestry with OpenSSL's, and on arm64 the libraries' own speed tools measured BoringSSL, AWS-LC and OpenSSL within 0.2% of each other, so bulk transfer is close and the gaps are in handshakes. boring itself is a thin FFI layer forked from rust-openssl.

## What it costs

- Builds BoringSSL from source: needs CMake and a C/C++ compiler, and adds build time
- Linking it next to openssl-sys can cause symbol conflicts
- BoringSSL makes no API or ABI stability promises, so boring's major versions follow its changes

## Problems with the evidence

- BoringSSL was measured through openssl-bench in C, not through the boring crate or tokio-boring; the crate's FFI and async adapters were not benchmarked
- boring 5.6.1 bundles BoringSSL d3bf479 (2026-10-20), newer than the 30cd935 (2026-03-06) in the x86_64 run
- Run by the rustls maintainers, whose own library is in the comparison
- The baseline is a freshly built OpenSSL 3.6.1, not the OpenSSL 3.0 that Debian 12 ships, which the rustls threading report shows scaling worse
- Client and server share one process over memory buffers, so network and system-call costs are excluded; single-threaded only
- The arm64 numbers are from October 2024 (BoringSSL 76968bb3, OpenSSL 3.3.2)

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-05</summary>

> - CPU: [Xeon E-2386G]
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> - OS: Debian 12 (Bookworm).
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> - C/C++ toolchains: GCC 12.2.0 and Clang 14.0.6.
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> The benchmarking tool used for both OpenSSL and BoringSSL was [openssl-bench 82b86b22](https://github.com/ctz/openssl-bench/tree/82b86b22).
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> BoringSSL was built from source with `CC=clang CXX=clang++ cmake -DCMAKE_BUILD_TYPE=Release`.
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> OpenSSL was built from source with `./Configure ; make -j12`.
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> $ BENCH_MULTIPLIER=16 setarch -R make measure BORINGSSL=1
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> |  | BoringSSL 30cd935 | OpenSSL 3.6.1 | rustls 0.23.37 |
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> Transfer measurements are in megabytes per second.
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> transfer, 1.2, aes-128-gcm, sending   | 8291.9  | 6610.19 | 8133.85 |
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> transfer, 1.2, aes-128-gcm, receiving | 6722.26 | 7129.43 | 7946.96 |
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> transfer, 1.3, aes-256-gcm, sending   | 7564.71 | 5844.35 | 7421.02 |
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> transfer, 1.3, aes-256-gcm, receiving | 6217.68 | 6237.52 | 7332.91 |
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> full handshakes, 1.2, rsa, server   | 1476.66 | 2154.41 | 2835.45
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> full handshakes, 1.3, rsa, server   | 1302.03 | 1712.64 | 2357.36
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> full handshakes, 1.3, ecdsa, server | 4981.38 | 3176.58 | 6786.26
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> resumed handshakes, 1.2, server | 44,429   | 22,647.1 | 72,480.52
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2026-03-07-report.md)

> - CPU: Ampere Altra Q80-30, 80 cores.
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-10-31-arm64.md)

> |  | BoringSSL 76968bb3 | OpenSSL 3.3.2 | rustls 0.23.15
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-10-31-arm64.md)

> full handshakes, 1.3, rsa, server | 330.484 | 312.446 | 599.39
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-10-31-arm64.md)

> resumed handshakes, 1.2, server | 43356.5 | 20426.4 | 65313.22
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-10-31-arm64.md)

> That is 2268, 2267 and 2264 MB/s for BoringSSL, aws-lc and OpenSSL respectively.
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-10-31-arm64.md)

> We also include measurements using OpenSSL 3.0.14, as packaged by Debian
>
> — [github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09…](https://github.com/rustls/rustls/blob/1a35084b8b47ec0a5fb8b9575fcef90d8ec09059/website/content/perf/2024-11-28-threading/index.md)

> This crate provides safe bindings for the Rust programming language and TLS adapters for [tokio](https://github.com/tokio-rs/tokio) and [hyper](https://github.com/hyperium/hyper) built on top of it.
>
> — [github.com/cloudflare/boring/blob/a366543ca58517398a4b5d632b481a502…](https://github.com/cloudflare/boring/blob/a366543ca58517398a4b5d632b481a5026639fe3/README.md)

> The project is based on a fork of [rust-openssl](https://github.com/sfackler/rust-openssl).
>
> — [github.com/cloudflare/boring/blob/a366543ca58517398a4b5d632b481a502…](https://github.com/cloudflare/boring/blob/a366543ca58517398a4b5d632b481a5026639fe3/README.md)

> cmake = { workspace = true }
>
> — [github.com/cloudflare/boring/blob/a366543ca58517398a4b5d632b481a502…](https://github.com/cloudflare/boring/blob/a366543ca58517398a4b5d632b481a5026639fe3/boring-sys/Cargo.toml)

> Although BoringSSL is an open source project, it is not intended for general use, as OpenSSL is. We don't recommend that third parties depend upon it.
>
> — [github.com/google/boringssl/blob/d3bf4795ad5b79d646cddf2fec687da5b9…](https://github.com/google/boringssl/blob/d3bf4795ad5b79d646cddf2fec687da5b9b502db/README.md)

> Compiling alongside **openssl-sys** can cause symbol conflicts with **boringssl**
>
> — [github.com/0x676e67/wreq/blob/67a4205e3103fdc369ef84c4f4a35cc315c23…](https://github.com/0x676e67/wreq/blob/67a4205e3103fdc369ef84c4f4a35cc315c23949/README.md)

</details>
