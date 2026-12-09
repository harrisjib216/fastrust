# RLoop (asyncio event loop)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust core (PyO3, on the mio crate) with a Python API` · `BSD-3-Clause` · 🟢 active

> asyncio event loop in Rust on mio; independently 1.5x-2.9x stock asyncio on loop and echo microbenchmarks but 1.1x-1.2x in real HTTP servers, where uvloop was faster.

| | |
|---|---|
| **Beats** | The standard library's asyncio event loop (CPython 3.14), with uvloop 0.22-0.23, the established faster replacement, measured alongside |
| **Claimed result** | zuvloop README (RLoop 0.5.0, uvloop 0.22.1, CPython 3.14.6): call_soon 3.25M/s vs asyncio 1.12M/s and uvloop 2.00M/s; echo round trips, 1 KiB 116.8k/s vs 79.0k/s and 100.8k/s; uvicorn plaintext 40.5k req/s vs 34.6k and 45.2k req/s; uvicorn 10 KiB body 36.5k vs 32.6k and 44.1k req/s; aiohttp server 28.1k vs 26.0k and 31.0k req/s. RLoop's own raw-socket echo, 1KB: 52502.6 vs asyncio 36844.9 and uvloop 45101.4 requests/s; pipelined 1KB: 269237.9 vs 320305.5 and 381120.3. Ratios against asyncio: 2.9x call_soon, 1.48x echo, 1.17x and 1.12x uvicorn, 1.08x aiohttp server, 1.42x RLoop's raw echo, 0.84x pipelined; against uvloop 0.90x and 0.83x uvicorn, 0.91x aiohttp server (derived from page data) |
| **Workload** | zuvloop's suite: event-loop microbenchmarks (call_soon, timers), a 1 KiB TCP echo, and uvicorn and aiohttp HTTP servers driven by oha with 64 connections. RLoop's suite: a TCP echo server with raw sockets, asyncio streams or asyncio.Protocol and 1KB, 10KB and 100KB messages, one client connection for 10 seconds. |
| **Metric** | throughput |
| **Hardware** | zuvloop: Azure Standard_E104is_v5 (Intel Xeon Platinum 8370C, 104 vCPUs); RLoop: AMD Ryzen 7 5700X (16 CPUs) |
| **OS** | zuvloop: Ubuntu 24.04; RLoop: Gentoo Linux 6.18.43 |
| **Toolchain** | zuvloop: CPython 3.14.6, RLoop 0.5.0, uvloop 0.22.1, uvicorn 0.52.4, aiohttp 3.14.3; RLoop: Python 3.14, RLoop 0.5.0 built with maturin --release |
| **Measured** | 2026-11-16 |
| **Last commit** | 2026-08-30 |
| **Platforms** | Linux and macOS only; CPython 3.10-3.15 (PyPI classifiers also list PyPy); no Windows |
| **Install** | pip install rloop |
| **Links** | [repository](https://github.com/gi0baro/rloop) · [documentation](https://pypi.org/project/rloop/) · [benchmark](https://github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc9856/README.md) |

## Verdict

RLoop publishes no headline claim, only its own tables, which show it 1.2x-1.4x faster than stock asyncio on a raw-socket echo server but slower than asyncio with a pipelined client. zuvloop's author, a competitor, measured it independently: 2.9x asyncio on call_soon and 1.48x on echo round trips, but only 1.08x-1.17x behind real uvicorn and aiohttp servers, where uvloop was faster than RLoop. The project itself says it is not suited for production.

**Why tier B:** zuvloop's maintainer, independent of RLoop, published the benchmark suite, the recorded results file, the VM, CPython, uvloop and RLoop versions; one pass, not pinned to cores. RLoop's own tables are a single 10-second run per case at concurrency 1.

## Use it when

- A Unix asyncio service is bound by event-loop overhead (many small callbacks, timers or raw-socket echo-style traffic) and you can test it under your own load
- You run Granian, whose author maintains RLoop, and want to try its companion loop

## Skip it when

- You need TLS, Unix domain sockets, sendfile or UDP socket methods: the README lists them as unsupported
- You want a production-ready faster loop: the README warns RLoop is not suited for production, and uvloop beat it in zuvloop's uvicorn and aiohttp server benchmarks
- You are on Windows

## How it is fast

The selector loop, callback queue, timer heap and socket readiness handling are Rust code on mio's epoll/kqueue wrapper, so scheduling a callback or completing a read does not go through the interpreter's selectors module and BaseEventLoop._run_once. Once a request reaches application code, the framework's Python work dominates, which is why server benchmarks gain far less than call_soon.

## What it costs

- Missing asyncio features (SSL, Unix sockets, debug mode, several sock_* methods) and different call_later ordering for negative delays
- Alpha status (PyPI 'Development Status :: 3 - Alpha')

## Problems with the evidence

- The independent numbers come from the maintainer of zuvloop, a competing loop, and are one pass on a large NUMA VM without core pinning
- With RLoop, zuvloop's aiohttp server benchmark logged TypeError callback errors when the load generator disconnected; the throughput includes this
- RLoop's own tables are one 10-second run per case with a single client connection; with a pipelined client RLoop was slower than stock asyncio at 1KB and only even with it at 100KB

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-08</summary>

> `benchmarks/` on an Azure `Standard_E104is_v5` VM: an Intel Xeon Platinum 8370C with 104 vCPUs, Ubuntu 24.04, CPython 3.14.6, and libuv 1.53.0. The comparison uses uvloop 0.22.1 and rloop 0.5.0.
>
> — [github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc…](https://github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc9856/README.md)

> | Benchmark | asyncio | uvloop | rloop | zuvloop |
>
> — [github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc…](https://github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc9856/README.md)

> | `call_soon` | 1.12M/s | 2.00M/s | **3.25M/s** | 3.09M/s |
>
> — [github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc…](https://github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc9856/README.md)

> | echo round trips, 1 KiB | 79.0k/s | 100.8k/s | **116.8k/s** | 114.7k/s |
>
> — [github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc…](https://github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc9856/README.md)

> | uvicorn, plaintext | 34.6k req/s | 45.2k req/s | 40.5k req/s | **50.7k req/s** |
>
> — [github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc…](https://github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc9856/README.md)

> | uvicorn, 10 KiB body | 32.6k req/s | 44.1k req/s | 36.5k req/s | **47.7k req/s** |
>
> — [github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc…](https://github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc9856/README.md)

> | aiohttp server | 26.0k req/s | 31.0k req/s | 28.1k req/s | **31.4k req/s** |
>
> — [github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc…](https://github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc9856/README.md)

> With rloop, the aiohttp server benchmark logs `TypeError` callback errors when the load generator disconnects at its deadline.
>
> — [github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc…](https://github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc9856/README.md)

> One pass is reported. The processes were not pinned to cores or to a NUMA node.
>
> — [github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc…](https://github.com/Kludex/zuvloop/blob/4dada7844bfaa07ae43773f09aea8a78d5bc9856/benchmarks/results/readme-2026-11-16.txt)

> Environment: AMD Ryzen 7 5700X @ Gentoo Linux 6.18.43 (CPUs: 16)
>
> — [github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a82…](https://github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a821e5/benchmarks/README.md)

> | asyncio | 36844.9 (70.2%) | 32188.1 (76.5%) | 18876.7 (81.4%) |
>
> — [github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a82…](https://github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a821e5/benchmarks/README.md)

> | rloop | 52502.6 (100.0%) | 42068.1 (100.0%) | 23188.7 (100.0%) |
>
> — [github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a82…](https://github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a821e5/benchmarks/README.md)

> | uvloop | 45101.4 (85.9%) | 38301.5 (91.0%) | 15883.5 (68.5%) |
>
> — [github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a82…](https://github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a821e5/benchmarks/README.md)

> | asyncio | 320305.5 (119.0%) | 182514.9 (88.6%) | 35445.2 (97.8%) |
>
> — [github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a82…](https://github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a821e5/benchmarks/README.md)

> | rloop | 269237.9 (100.0%) | 205992.1 (100.0%) | 36260.7 (100.0%) |
>
> — [github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a82…](https://github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a821e5/benchmarks/README.md)

> | uvloop | 381120.3 (141.6%) | 193388.8 (93.9%) | 24244.0 (66.9%) |
>
> — [github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a82…](https://github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a821e5/benchmarks/README.md)

> > **Warning**: RLoop is currently a work in progress and definitely not suited for *production usage*.
>
> — [github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a82…](https://github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a821e5/README.md)

> - Unix Domain Sockets - SSL - debugging
>
> — [github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a82…](https://github.com/gi0baro/rloop/blob/0eb8a93911b6c84b393ae0c073208c07b2a821e5/README.md)

</details>
