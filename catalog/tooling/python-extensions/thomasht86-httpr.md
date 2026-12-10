# httpr (HTTP client for Python on reqwest)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust core (PyO3, reqwest) with a Python API` · `MIT` · 🟢 active

> requests/httpx-style HTTP client on Rust's reqwest; 1.6-2.4x faster than requests sync and 15x faster than httpx async in its weekly benchmark, about level with pycurl.

| | |
|---|---|
| **Beats** | requests 2.34.2 (sync) and httpx 0.29.0 (sync and async); also aiohttp, pycurl and curl_cffi |
| **Claimed result** | Seconds for 400 requests, sync with a reused client (200k / 5k responses): httpr 0.63 / 0.18, pycurl 0.66 / 0.19, httpx 0.92 / 0.35, requests 1 / 0.44. Async: httpr 0.28, aiohttp 0.62, httpx 4.19 (200k); small uncompressed JSON httpr 0.44 vs aiohttp 0.3. 32 threads: httpr 0.24 vs requests 0.98 |
| **Workload** | 400 GET requests against a local uvicorn server returning 5 KB, 50 KB or 200 KB gzip-compressed bodies (and small JSON), sync with a reused or fresh client, async, and from 32 threads; wall-clock and CPU seconds. |
| **Metric** | time |
| **Hardware** | GitHub-hosted runner (unspecified) |
| **Toolchain** | httpr 0.7.8, requests 2.34.2, httpx 0.29.0, aiohttp 3.14.5 |
| **Measured** | 2026-12-07 |
| **Last commit** | 2026-10-21 |
| **Platforms** | CPython wheels for Linux, macOS and Windows |
| **Install** | pip install httpr |
| **Links** | [repository](https://github.com/thomasht86/httpr) · [documentation](https://thomasht86.github.io/httpr/) · [benchmark](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md) |

## Verdict

In the project's weekly comparison (400 requests to a local server), httpr is the fastest sync client: 0.63 s vs 1.00 s for requests and 0.92 s for httpx on 200 KB responses, 2.4x faster than requests on 5 KB responses, and 4.1x faster than requests from 32 threads. Async, it is 15x faster than httpx and 2.2x faster than aiohttp on 200 KB bodies, though aiohttp beat it on small uncompressed JSON (0.30 vs 0.44 s). pycurl is within 5%.

**Why tier B:** Beyond the project's own weekly comparison (public script and raw CSVs, library versions listed, unspecified GitHub runner), an independent local-server benchmark in a competing project's README (httpxr, March 2026, versions pinned in its lockfile, hardware not stated) also measures httpr against httpx and finds it faster sync and async.

## Use it when

- Your service makes many HTTP calls per request and the client shows in CPU profiles
- You want a requests/httpx-like API with sync and async clients from one package

## Skip it when

- Your calls are dominated by network latency to remote hosts, where client overhead is noise
- You rely on httpx/requests transport adapters, auth plugins or event hooks

## How it is fast

Connection handling, TLS, HTTP parsing and gzip decoding run in reqwest on a Rust runtime outside the GIL, and the response is handed to Python in one call; requests and httpx parse headers, manage pools and decompress in Python code on top of urllib3 or h11.

## What it costs

- Drop-in only 'in most cases'; API differences from httpx and requests
- A compiled dependency

## Problems with the evidence

- First-party benchmark against a local server, where client overhead dominates
- aiohttp was faster on small uncompressed JSON responses
- An independent comparison in the README of httpxr, a competing Rust-backed httpx port (commit of March 2026, httpr 0.4.0 and httpx 0.28.1 per its uv.lock, local uvicorn server, medians of 100 rounds, hardware not stated, benchmark script not in the repository at that commit), also found httpr ahead of httpx: 0.15 vs 0.34 ms for a single GET, 6.73 vs 19.13 ms for 50 sequential GETs and 7.40 vs 70.51 ms for 50 concurrent GETs, though pyreqwest edged it on sequential and concurrent runs and aiohttp on concurrent ones.

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-10</summary>

> **Blazing fast http-client** for Python in Rust 🦀 that can be used as drop-in replacement for `httpx` and `requests` in most cases.
>
> — [github.com/thomasht86/httpr/blob/5fcdc28047372f4d2fcb1da114c0415791…](https://github.com/thomasht86/httpr/blob/5fcdc28047372f4d2fcb1da114c041579139045f/README.md)

> Against other clients, `benchmark/benchmark.py` is run every Monday against the latest release of each library (requests, httpx, httpx2, aiohttp, curl_cffi, pycurl, tls_client)
>
> — [github.com/thomasht86/httpr/blob/5fcdc28047372f4d2fcb1da114c0415791…](https://github.com/thomasht86/httpr/blob/5fcdc28047372f4d2fcb1da114c041579139045f/README.md)

> Generated 2026-12-07. Seconds for 400 requests; lower is better.
>
> — [github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619c…](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md)

> | name | wall 200k | wall 50k | wall 5k | cpu 200k | cpu 50k | cpu 5k |
>
> — [github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619c…](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md)

> | httpr 0.7.8 | 0.63 | 0.28 | 0.18 | 0.48 | 0.14 | 0.05 |
>
> — [github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619c…](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md)

> | pycurl 7.49.0 | 0.66 | 0.29 | 0.19 | 0.51 | 0.15 | 0.05 |
>
> — [github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619c…](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md)

> | httpx 0.29.0 | 0.92 | 0.41 | 0.35 | 0.77 | 0.29 | 0.22 |
>
> — [github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619c…](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md)

> | requests 2.34.2 | 1 | 0.57 | 0.44 | 0.85 | 0.43 | 0.29 |
>
> — [github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619c…](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md)

> | httpr 0.7.8 | 0.28 | 0.18 | 0.18 | 0.44 | 0.52 | 0.18 | 0.18 | 0.71 | 0.29 | 0.19 | 0.55 | 0.98 | 0.19 | 0.22 |
>
> — [github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619c…](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md)

> | aiohttp 3.14.5 | 0.62 | 0.31 | 0.24 | 0.3 | 0.51 | 0.28 | 0.27 | 0.61 | 0.29 | 0.16 | 0.24 | 0.49 | 0.18 | 0.21 |
>
> — [github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619c…](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md)

> | httpx 0.29.0 | 4.19 | 3.72 | 3.67 | 4.9 | 5.05 | 3.72 | 3.73 | 4.19 | 3.72 | 3.67 | 4.9 | 5.05 | 3.72 | 3.73 |
>
> — [github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619c…](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md)

> ## 32 threads, one client reused
>
> — [github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619c…](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md)

> | httpr 0.7.8 | 0.24 | 0.16 | 0.15 | 0.63 | 0.21 | 0.09 |
>
> — [github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619c…](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md)

> | requests 2.34.2 | 0.98 | 0.51 | 0.34 | 1.61 | 0.69 | 0.38 |
>
> — [github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619c…](https://github.com/thomasht86/httpr/blob/399554922096fa7952a90d83b92432619ca5bd87/dev/bench/compare/comparison.md)

> All benchmarks run against **10 HTTP libraries** on a local ASGI server (uvicorn), 100 rounds each.
>
> — [raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133…](https://raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/README.md)

> | Scenario | httpxr | httpr | pyreqwest | ry | aiohttp | curl_cffi | urllib3 | rnet | httpx | niquests |
>
> — [raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133…](https://raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/README.md)

> | Single GET | **0.23** | 0.15 | 0.17 | 0.19 | 0.22 | 0.23 | 0.31 | 0.33 | 0.34 | 0.43 |
>
> — [raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133…](https://raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/README.md)

> | 50 Sequential GETs | **7.05** | 6.73 | 6.10 | 9.34 | 9.50 | 12.35 | 13.34 | 15.80 | 19.13 | 19.28 |
>
> — [raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133…](https://raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/README.md)

> | 50 Concurrent GETs | **4.83** | 7.40 | 6.53 | 7.39 | 6.63 | 11.39 | 14.19 | 9.50 | 70.51 | 20.62 |
>
> — [raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133…](https://raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/README.md)

> name = "httpr" version = "0.4.0"
>
> — [raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133…](https://raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/uv.lock)

> name = "httpx" version = "0.28.1"
>
> — [raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133…](https://raw.githubusercontent.com/bmsuisse/httpxr/d53a6fa4458fc6df557cc8133eb6e3e94d01fa11/uv.lock)

</details>
