# phpack (Rust HPACK encoder/decoder, drop-in for Python's hpack)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (PyO3, abi3)` · `MIT` · 🟢 active

> HPACK header compression for Python's HTTP/2 stack in Rust, about 6-7x faster than the pure-Python hpack package.

| | |
|---|---|
| **Beats** | hpack (pure Python, used by h2/httpx/hypercorn; version not stated) |
| **Claimed result** | x86-64: 4 headers x 10k 89.65 ms vs 14.75 ms (6.08x); 10 headers x 5k 130.76 vs 17.65 ms (7.41x); 40 headers x 1k 99.21 vs 15.18 ms (6.54x); Apple M4: 5.21x-5.60x |
| **Workload** | Encoding and decoding fixed HTTP/2 header lists of 4, 10 and 40 headers in a loop |
| **Metric** | total time for the loop |
| **Hardware** | Unnamed x86-64 machine (AVX2); Apple M4 |
| **Last commit** | 2026-11-28 |
| **Platforms** | cp39-abi3 wheels for Linux, macOS and Windows |
| **Install** | pip install phpack |
| **Links** | [repository](https://github.com/gatewaytofredom/phpack) · [documentation](https://pypi.org/project/phpack/) · [benchmark](https://github.com/gatewaytofredom/phpack/blob/cb3e9f2dda8456ce880a062956efae78cef5f3db/README.md#performance) |

## Verdict

A modest, plausible claim: 6.1x-7.4x faster encode+decode round trips than pure-Python hpack on x86-64 (5.2-5.6x on Apple M4), from a simple single-threaded loop over fixed header lists. No machine details or hpack version are given, and HPACK is usually a small share of an HTTP/2 request's cost.

**Why tier C:** First-party; the benchmark script is public but the x86-64 CPU, Python and hpack versions are not stated.

## Use it when

- HTTP/2 servers or clients in Python handling many small requests where header coding shows in profiles

## Skip it when

- Header coding is a negligible share of request time, as in most applications

## How it is fast

Huffman coding, integer encoding and dynamic-table lookups run in Rust instead of Python loops over bytes and header tuples.

## What it costs

- Native dependency in an otherwise pure-Python HTTP/2 stack

## Problems with the evidence

- No hardware or library versions stated
- Fixed header sets; real traffic hits the dynamic table differently

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> delivering 6.1x–7.4x faster header encoding and decoding than pure-Python `hpack` with zero API changes
>
> — [github.com/gatewaytofredom/phpack/blob/cb3e9f2dda8456ce880a062956ef…](https://github.com/gatewaytofredom/phpack/blob/cb3e9f2dda8456ce880a062956efae78cef5f3db/README.md)

> | Workload | `hpack` (x86-64) | `phpack` (x86-64 AVX2) | `phpack` (Apple M4 NEON) |
>
> — [github.com/gatewaytofredom/phpack/blob/cb3e9f2dda8456ce880a062956ef…](https://github.com/gatewaytofredom/phpack/blob/cb3e9f2dda8456ce880a062956efae78cef5f3db/README.md)

> | Small (4 headers, 10k iters) | 89.65 ms | 14.75 ms (6.08x) | 11.53 ms (5.21x vs M4 `hpack`) | | Medium (10 headers, 5k iters) | 130.76 ms | 17.65 ms (7.41x) | 14.78 ms (5.24x vs M4 `hpack`) | | Large (40 headers, 1k iters) | 99.21 ms | 15.18 ms (6.54x) | 11.85 ms (5.60x vs M4 `hpack`) |
>
> — [github.com/gatewaytofredom/phpack/blob/cb3e9f2dda8456ce880a062956ef…](https://github.com/gatewaytofredom/phpack/blob/cb3e9f2dda8456ce880a062956efae78cef5f3db/README.md)

</details>
