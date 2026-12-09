# h11r (Sans-I/O HTTP/1.1 protocol library for Python, h11-style, in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PyO3)` · `MIT` · 🟢 active

> A typed Sans-I/O HTTP/1.1 library for Python whose protocol work is 14-19x faster than h11 in requests per second.

| | |
|---|---|
| **Beats** | h11 0.16.0 (pure Python) |
| **Claimed result** | Requests/s, 1 in flight: 331,534 vs 23,164 (14.3×); 16 pipelined: 1,012,693 vs 52,761 (19.2×). P50 latency 3.21 vs 43.9 µs (13.7×). Download 1 MiB in 64 KiB writes: 297 vs 53.8 Gbit/s (5.5×). Memory per idle connection 0.461 vs 0.941 KiB |
| **Workload** | A client and a server of the same library exchanging HTTP/1.1 requests in memory on one core, without sockets, TLS or an event loop: one request in flight, 16 pipelined, new connection each, and 1 MiB bulk transfers |
| **Metric** | requests per second, Gbit/s, latency percentiles, KiB per idle connection |
| **Hardware** | Apple M4 |
| **OS** | Darwin arm64 (macOS) |
| **Toolchain** | CPython 3.13.12; h11r 0.5.0, h11 0.16.0 |
| **Measured** | 2026-12-02 |
| **Last commit** | 2026-12-02 |
| **Platforms** | CPython wheels; also a Rust crate |
| **Install** | pip install h11r |
| **Links** | [repository](https://github.com/cnzakii/h11r) · [documentation](https://h11r.readthedocs.io/) · [benchmark](https://github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d43434332/README.md#performance) |

## Verdict

Running a client and server of the same library in memory on one core, h11r handles 331,534 requests per second against 23,164 for h11 (14.3x) and 19.2x with 16 pipelined requests, with P50 latency 3.21 vs 43.9 µs; bulk transfer gains are 4.6-5.6x. The README itself says these isolate protocol work, so end-to-end servers gain less.

**Why tier A:** First-party, but the harness is committed, timing follows pyperf guidance, and the environment line names h11r and h11 versions, CPython 3.13.12, the Apple M4 machine and the date.

## Use it when

- Building a Python HTTP/1.1 server or client on a Sans-I/O core where h11's parsing shows up in profiles

## Skip it when

- Applications where sockets, TLS and handler code dominate; the README says end-to-end gains depend on that share

## How it is fast

Request and response framing, header parsing and chunked encoding are done in Rust and handed to Python as whole events, instead of h11's per-line Python state machine and regex parsing.

## What it costs

- Native wheels instead of pure Python
- Young project compared with h11

## Problems with the evidence

- Protocol-only, in-memory measurements on one machine
- h11r is not API-identical to h11; it is a separate typed library in the same style

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> runs a client and a server of the same library in memory on one core, so the numbers are what the protocol work costs, without sockets, TLS, or an event loop.
>
> — [github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d434343…](https://github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d43434332/README.md)

> | 1 in flight | 331,534 | 23,164 | 14.3× |
>
> — [github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d434343…](https://github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d43434332/README.md)

> | 16 pipelined | 1,012,693 | 52,761 | 19.2× |
>
> — [github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d434343…](https://github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d43434332/README.md)

> | download, 1 MiB in 64 KiB writes | 297 | 53.8 | 5.5× |
>
> — [github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d434343…](https://github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d43434332/README.md)

> | P50, 1 in flight | 3.21 | 43.9 | 13.7× |
>
> — [github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d434343…](https://github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d43434332/README.md)

> | HTTP/1.1 | 0.461 | 0.941 | 2.0× |
>
> — [github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d434343…](https://github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d43434332/README.md)

> _Environment: h11r 0.5.0 · h11 0.16.0 · CPython 3.13.12 · Apple M4 · Darwin arm64 · 2026-12-02_
>
> — [github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d434343…](https://github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d43434332/README.md)

> End-to-end gains depend on how much of your program's time goes to HTTP/1.1 processing rather than sockets, TLS, and application work.
>
> — [github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d434343…](https://github.com/cnzakii/h11r/blob/d10db1356f3456007f7e896d0ded350d43434332/README.md)

</details>
