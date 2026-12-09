# Prns (personal-rns: a Rust reimplementation of the Reticulum network stack, no_std core, with TypeScript and other SDKs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [DNS, time and routing daemons](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (no_std core)` · `MIT OR Apache-2.0` · 🟢 active

> A Rust reimplementation of Reticulum that moves a median 9.6x (1.0-110x) the throughput of stock Python RNS 1.5.4 across 30 published loopback comparisons.

| | |
|---|---|
| **Beats** | Stock interpreted Reticulum (RNS) 1.5.4 in Python with PyCA cryptography / OpenSSL, no compiled RNS modules |
| **Claimed result** | benchmarks/README.md: up to 110.22× (single-packet, Apple M4); middle half 5.42×–24.29× across 30 host/scenario ratios, median 9.62×; full range 1.02×–110.22×. Apple M4 (Prns vs RNS 1.5.4): single-packet 43.8k/s vs 398/s; request/response 30.8k/s vs 1.1k/s (28.15×); maximum resource segment 330.36 vs 99.98 MB/s (3.30×); 64-segment stream 680.01 vs 123.44 MB/s (5.51×). |
| **Workload** | Loopback Reticulum traffic between endpoints or through a relay: single packets, link messages, request/response, resource segments and streams, raw and transported relay throughput; 30-second samples, three per cell, default and policy-matched (10 Mbps / 16 KiB) profiles. |
| **Metric** | median throughput (packets/s or MB/s); also peak RSS and processor energy |
| **Hardware** | Apple M4 (10 cores, 16 GiB); AMD Ryzen 5 5600X; Intel Core i7-1260P |
| **OS** | macOS 26.4; Windows; Linux |
| **Toolchain** | Rust 1.96.0 (pinned); RNS 1.5.4 with PyCA cryptography / OpenSSL |
| **Measured** | 2026 |
| **Last commit** | 2026-10-16 |
| **Platforms** | Linux, macOS, Windows, microcontrollers, browsers (Wasm); Rust and TypeScript SDKs, preview bindings for Python, .NET, Go, Swift, Kotlin |
| **Install** | Build from the repository (npm package personal-rns; registry packaging still in progress) |
| **Links** | [repository](https://github.com/kenakafrosty/prns) · [documentation](https://reticulum.rs) · [benchmark](https://github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba329935828c6c/benchmarks/README.md) |

## Verdict

Across 30 host/scenario loopback comparisons on an Apple M4, a Ryzen 5 5600X (Windows) and a Core i7-1260P (Linux), Prns delivered 1.02x-110.22x the throughput of stock Python RNS with a median of 9.62x and a middle half of 5.42x-24.29x, using conformance-checked samples and policy-matched profiles. The 110x headline is the single-packet row on the M4; bulk resource transfers are closer to 3x on Linux and macOS and near parity in one Windows row, which the README spells out.

**Why tier A:** Generated results per host with machine specs, OS, exact source commit, three 30-second samples per cell and conformance checks; pinned Rust 1.96.0 toolchain; first-party.

## Use it when

- You run Reticulum nodes or relays on constrained hardware or need higher packet rates
- You want an RNS-compatible stack embeddable in Rust, browsers or microcontrollers

## Skip it when

- Your links are radio-limited: loopback speedups are not promised over real radio links
- You need packaged releases on language registries today

## How it is fast

Packet handling, cryptography and transport run in compiled Rust on a no_std engine instead of interpreted Python per packet, which matters most for small packets and request/response and least for bulk resource transfers already bounded by bitrate policy.

## What it costs

- Independent implementation that must track the Python reference protocol

## Problems with the evidence

- Loopback only; the authors note these are not radio or application speedups
- Compared against interpreted RNS; compiled RNS modules are excluded from the published claims

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | Up to 110× throughput | **110.22×**, single-packet delivery on the Apple M4. | | Middle half roughly 5×–25× | **5.42×–24.29×**, across the 30 host/scenario throughput ratios in the three at-a-glance tables; median **9.62×**. | | Full throughput range | **1.02×–110.22×**. The low end is default-policy transported resources on [Windows](RESULTS-x86_64-pc-windows-…
>
> — [github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba32993…](https://github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba329935828c6c/benchmarks/README.md)

> compare Prns with **stock interpreted RNS 1.5.4**, using PyCA cryptography / OpenSSL.
>
> — [github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba32993…](https://github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba329935828c6c/benchmarks/README.md)

> Apple M4; 10 physical / 10 logical; 16.0 GiB; macOS 26.4.
>
> — [github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba32993…](https://github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba329935828c6c/benchmarks/RESULTS-aarch64-apple-darwin.md)

> | Single-packet throughput | 43.8k/s | 398/s | 110.22× |
>
> — [github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba32993…](https://github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba329935828c6c/benchmarks/RESULTS-aarch64-apple-darwin.md)

> | Request/response | 30.8k/s | 1.1k/s | 28.15× | | Maximum resource segment | 330.36 MB/s | 99.98 MB/s | 3.30× |
>
> — [github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba32993…](https://github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba329935828c6c/benchmarks/RESULTS-aarch64-apple-darwin.md)

> | 64-segment resource stream | 680.01 MB/s | 123.44 MB/s | 5.51× |
>
> — [github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba32993…](https://github.com/kenakafrosty/prns/blob/04ecaef60a90e9a12aea252a76ba329935828c6c/benchmarks/RESULTS-aarch64-apple-darwin.md)

</details>
