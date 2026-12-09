# dw (dw-rs, parallel download accelerator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Parallel HTTP downloader; 5x curl against per-connection-throttled servers, 1.8x on unthrottled loopback, and a tie on a bandwidth-capped real link.

| | |
|---|---|
| **Beats** | curl, one connection |
| **Claimed result** | Unthrottled loopback, 100 MiB: dw 1 conn 509 MiB/s vs curl 286 MiB/s ('~1.8× curl'); 16 conns 329 MiB/s. 16 MiB/s per-connection cap, 64 MiB: dw 8 conns 79.9 MiB/s (5.03×) vs curl 15.9 MiB/s. Real Internet (cachefly 100 MiB): curl 6.8, dw 4 conns 6.7, dw 16 conns 6.0 MiB/s. Work stealing vs coarse pieces on uneven connections: 167.9 vs 64.1 MiB/s (2.6×) |
| **Workload** | Downloading 64-128 MiB files from an in-process HTTP/1.1 loopback server (unthrottled, throttled per connection, or with half the connections 16x slower), plus a 100 MiB file from cachefly over the Internet |
| **Metric** | Throughput (MiB/s, best of N) |
| **Hardware** | Windows host, 4 cores (CPU not named) |
| **OS** | Windows |
| **Toolchain** | cargo build --release |
| **Measured** | 2026-06 |
| **Last commit** | 2026-06-06 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo install dw-rs |
| **Links** | [repository](https://github.com/amirhosseinghanipour/dw) · [benchmark](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md) |

## Verdict

The claims are scoped the way the data supports them. Over unthrottled loopback dw's single stream moved 509 MiB/s against curl's 286 (about 1.8x); with the server capping each connection at 16 MiB/s, eight connections reached 79.9 MiB/s against 15.9 for curl and a single stream (5.03x); over the real Internet to a bandwidth-capped CDN every tool tied at about 6.8 MiB/s, which the page reports as the honest result. The 5x comes from parallel connections against a per-connection limit, as the README says, not from faster code.

**Why tier C:** First-party, with a reproducible cargo bench that runs the server in-process; the host is only 'Windows, 4-core', the numbers are best-of-N, and the server shares the machine with the client.

## Use it when

- Mirrors or paths that throttle each connection, where more connections add bandwidth
- Links where some connections are much slower than others

## Skip it when

- Your link's total bandwidth is the bottleneck: the README's own real-Internet run ties curl, and 16 connections were slower
- Servers that do not support range requests

## How it is fast

It probes the size with a one-byte ranged GET when HEAD is unhelpful, then fetches pieces over several connections, handing out small pieces from an atomic cursor so fast connections take more of the work, and writes them with buffered positioned writes and lock-free progress counters.

## What it costs

- GPL-3.0 licence
- Many connections can trigger server-side rate limits

## Problems with the evidence

- Loopback scenarios run the server on the same 4-core machine
- Best-of-N numbers; the work-stealing multiple varied 2.6-4.1x between runs

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-09</summary>

> `dw` is a blazingly fast, parallel download accelerator written in Rust.
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/README.md)

> - **Scales with connections** where it matters: **~5× faster** than a single   stream at 8 connections on a per-connection-throttled server.
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/README.md)

> Host: Windows, 4-core. Loopback HTTP/1.1. Best-of-N wall-clock.
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> | dw (new)        |     1 | **509** | 1 |
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> | curl            |     1 |   286 | 1 |
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> (509 MiB/s, ~1.8× curl)
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> | dw (new)        |    16 |   329 | 16 |
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> | dw (new)      |     8 |  79.9 | **5.03×** | 8 |
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> | curl          |     1 |  15.9 |   1.00× | 1 |
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> | dw (new), coarse (≈ static)  |  8 MiB | 64.1 | 1.00× | | dw (new), fine (work-steal)  |  1 MiB | **167.9** | **2.6×** |
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> | curl          |     1 |   6.8 |
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> | dw (new)      |     4 |   6.7 | | dw (new)      |    16 |   6.0 |
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> The honest result: this host's path to cachefly is **total-bandwidth-capped at ~6.8 MiB/s**, so no tool — and no number of connections — can go faster.
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> (The exact multiple ranges ~2.6–4.1× across runs depending on how the random slow connections land.)
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> ### A. Unthrottled loopback (100 MiB, raw overhead + disk)
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

> ### D. Real Internet (cachefly 100 MiB, best of 2)
>
> — [github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810a…](https://github.com/amirhosseinghanipour/dw/blob/222baeb95f68abb1ef0a92a810ac5f5c8a7c30d6/BENCHMARKS.md)

</details>
