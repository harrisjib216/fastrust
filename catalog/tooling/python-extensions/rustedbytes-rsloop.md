# rsloop (asyncio event loop)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust core (PyO3, on an io_uring/IOCP/kqueue runtime) with a Python API` · `Apache-2.0` · 🟢 active

> asyncio event loop in Rust on io_uring; by its own benchmarks 1.3x-3x stock asyncio and level with uvloop overall, behind it on TLS.

| | |
|---|---|
| **Beats** | The standard library's asyncio event loop on CPython 3.14.7, with uvloop 0.23.0 (and the Zig-based zuvloop 0.0.21) measured alongside |
| **Claimed result** | One core, GIL enabled, time in ms (asyncio, uvloop, zuvloop, rsloop): 1,000,000 callbacks 329.50, 154.31, 105.77, 110.01; 200,000 tasks 411.15, 228.04, 215.31, 210.26; 20,000 TCP round trips 224.60, 168.09, 153.95, 169.34. Network workloads: HTTP keep-alive 120.49, 108.42, 76.52, 79.77; TLS HTTP 222.44, 169.87, 191.16, 207.09; Raw TLS WebSocket 1125.71, 1070.71, 1113.07, 1180.05; 8,000 short TCP connections 594.54, 352.42, 430.53, 407.07. Against asyncio: 3.0x callbacks, 1.96x tasks, 1.33x TCP, 1.51x HTTP keep-alive, 1.07x TLS HTTP, 0.95x TLS WebSocket, 1.46x short connections; against uvloop: 1.40x callbacks, 1.08x tasks, 0.99x TCP, 1.36x HTTP keep-alive, 0.82x TLS HTTP, 0.87x short connections (derived from page data) |
| **Workload** | Fresh processes with GC disabled running 1,000,000 callbacks, 200,000 tasks awaiting asyncio.sleep(0), and 20,000 1,024-byte TCP round trips (rsloop with its native fast streams, the others with asyncio streams); HTTP, TLS HTTP and WebSocket servers with 16 connections and 500 operations each; 8,000 short TCP connections at concurrency 16. Medians of seven runs after two warmups, pinned to one core. |
| **Metric** | time |
| **Hardware** | AMD Ryzen AI 7 350 laptop CPU |
| **OS** | Linux 6.6.87.2 under WSL2 (x86_64) |
| **Toolchain** | CPython 3.14.7 (3.14.3t for free-threaded runs); rsloop 0.1.69 release build with io_uring, uvloop 0.23.0, zuvloop 0.0.21; maturin 1.16.0 |
| **Measured** | 2026-11-23 |
| **Last commit** | 2026-11-24 |
| **Platforms** | Linux 6.1+, macOS 13+ and Windows 10+; CPython 3.10-3.15, including free-threaded 3.14t and 3.15t |
| **Install** | pip install rsloop |
| **Links** | [repository](https://github.com/RustedBytes/rsloop) · [documentation](https://pypi.org/project/rsloop/) · [benchmark](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md) |

## Verdict

rsloop's own benchmark page, which reports its losses too, bears out a gain over stock asyncio: 3.0x on scheduling callbacks, 2.0x on tasks, 1.3x on TCP round trips and 1.5x on an HTTP keep-alive server (derived from page data). Against uvloop it is ahead on callbacks and plain HTTP, even on TCP round trips, and behind on TLS and short-lived connections; it was slightly slower than stock asyncio on TLS WebSockets. The numbers are the authors' own, from a laptop under WSL2, for an alpha project.

**Why tier A:** The page gives the benchmark scripts with exact commands, the CPU, kernel, Python and competitor versions, the commit, CPU pinning and seven-run medians. It is first-party and run under WSL2, and the raw samples were not published.

## Use it when

- An asyncio service is bound by event-loop overhead (many callbacks or tasks, plain-HTTP keep-alive traffic) and you can test an alpha dependency under your own load
- You need a faster loop on Windows, where uvloop does not run (rsloop also supports free-threaded CPython)

## Skip it when

- Most of your traffic is TLS: rsloop was slower than uvloop on TLS HTTP and slower than stock asyncio on TLS WebSockets
- You open many short-lived connections and already use uvloop, which was faster in that test
- You need a mature loop: the project calls itself alpha-stage, with TLS compatibility and transport internals still evolving

## How it is fast

Callback and timer scheduling run in Rust instead of asyncio's BaseEventLoop._run_once, and socket I/O completes on a Rust runtime thread using io_uring on Linux (IOCP on Windows, kqueue on macOS) rather than selector readiness polling plus Python-level recv calls. Its native fast streams skip the asyncio StreamReader/StreamWriter layers. The TLS workloads gain little or nothing over stock asyncio.

## What it costs

- Each loop starts a dedicated Rust runtime thread for coordination and I/O
- Requires Linux 6.1+, macOS 13+ or Windows 10+
- A young project (first PyPI release March 2026) still changing quickly

## Problems with the evidence

- First-party numbers from a laptop CPU under WSL2; no independent measurement of rsloop was found
- The TCP round-trip test uses rsloop's own native fast-streams API while the other loops use asyncio streams, so it is not the same code path
- Raw samples are described as local build artifacts and were not published
- zuvloop, also measured, was as fast or faster than rsloop on callbacks, TCP round trips and HTTP keep-alive

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Measured November 23, 2026 at commit `70419b9` on an AMD Ryzen AI 7 350 running Linux 6.6.87.2 under WSL2 (x86_64). The comparison uses rsloop 0.1.69 (release build with io_uring), uvloop 0.23.0 and zuvloop 0.0.21. GIL-enabled runs use CPython 3.14.7.
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md)

> Results are medians of seven runs after two warmups unless stated otherwise.
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md)

> - TCP: exchange 20,000 1,024-byte messages over one connection. rsloop uses   native fast streams; the other loops use asyncio streams.
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md)

> | Workload | asyncio | uvloop | zuvloop | rsloop |
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md)

> | 1,000,000 callbacks | 329.50 | 154.31 | 105.77 | 110.01 |
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md)

> | 200,000 tasks | 411.15 | 228.04 | 215.31 | 210.26 |
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md)

> | 20,000 TCP round trips | 224.60 | 168.09 | 153.95 | 169.34 |
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md)

> | HTTP keep-alive | 120.49 | 108.42 | 76.52 | 79.77 |
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md)

> | TLS HTTP | 222.44 | 169.87 | 191.16 | 207.09 |
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md)

> | Raw TLS WebSocket | 1125.71 | 1070.71 | 1113.07 | 1180.05 |
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md)

> | 8,000 short TCP connections | 594.54 | 352.42 | 430.53 | 407.07 |
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md)

> Raw samples and logs for this refresh are local build artifacts in `target/benchmarks-2026-11-23/`.
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/benchmarks.md)

> This is still an alpha-stage project.
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/docs/development.md)

> The native runtime requires Linux 6.1+, macOS 13+, or Windows 10+
>
> — [github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758…](https://github.com/RustedBytes/rsloop/blob/720d357e3624c95fcf11379faec88758d1ea9104/README.md)

</details>
