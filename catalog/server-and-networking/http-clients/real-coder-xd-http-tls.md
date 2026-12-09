# http_tls (Rust BoringSSL browser-impersonating HTTP client for Python)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP clients](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, BoringSSL, Tokio, html5ever)` · `MIT` · 🟢 active

> Browser-impersonating Rust HTTP client; its 1.2-2.4x over curl_cffi comes from a handful of live-internet requests, and its 21x parse figure is against BeautifulSoup's pure-Python parser.

| | |
|---|---|
| **Beats** | curl_cffi (the common TLS-fingerprinting client); BeautifulSoup for the bundled HTML extraction |
| **Claimed result** | Cloudflare trace endpoint: sync median 38.0 ms vs curl_cffi 47.2 ms (1.24x); sync throughput 24.4 vs 10.4 req/s (2.35x); 30 concurrent async 346.0 vs 211.4 req/s (1.64x). HTML parse + CSS (500 hrefs) 2.87 ms vs BeautifulSoup html.parser 60.23 ms (21.0x); cached-DOM CSS 0.093 vs 7.05 ms (75.6x); JSON path 10.1x-16.6x vs json.loads + list comprehension |
| **Workload** | HTTPS GET of cloudflare.com/cdn-cgi/trace over a warm connection (15 sequential, 30 concurrent); extraction from a 105.7 KB HTML page with 500 product cards and a 33.5 KB JSON document |
| **Metric** | median latency and req/s over the live network; median of 30 runs for extraction |
| **Last commit** | 2026-12-08 |
| **Platforms** | CPython 3.8+ abi3 wheels for Windows x86_64, Linux x86_64/aarch64, macOS x86_64/arm64; C ABI library |
| **Install** | pip install http-tls |
| **Links** | [repository](https://github.com/real-coder-xD/http_tls) · [documentation](https://pypi.org/project/http-tls/) · [benchmark](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/benchmarks/bench_vs_competitors.py) |

## Verdict

The client numbers come from 15 sequential requests and one batch of 30 concurrent requests to a live Cloudflare endpoint (cloudflare.com/cdn-cgi/trace) from an unstated location, so they mostly measure network round trips. They are internally uneven: curl_cffi's 47.2 ms median latency implies about 21 req/s, but its throughput is reported as 10.4 req/s, so the 2.35x throughput figure is driven by a few slow outlier requests rather than client overhead. The async figure is a single gather of 30 requests with no repetition. The 21x and 75.6x extraction figures are against BeautifulSoup with the pure-Python html.parser backend. The benchmark script also times selectolax and lxml, but the README does not show those results.

**Why tier C:** First-party; the harness is public, but the README gives no machine, network location, versions or run count, and the network results depend on a remote server.

## Use it when

- You need browser TLS/HTTP2 fingerprint impersonation and want built-in Rust-side HTML/JSON extraction in one wheel

## Skip it when

- Choosing on speed alone: the network results are within the noise of live internet requests
- Your HTML parsing already uses selectolax or lxml: the published comparison is only against BeautifulSoup with html.parser

## How it is fast

Requests run in a native Tokio/BoringSSL stack with HTTP/2 and HTTP/3, releasing the GIL. Responses can be queried in Rust (html5ever DOM with CSS/XPath, serde_json paths, DFA regex) without building Python objects.

## What it costs

- Bundles BoringSSL, an HTTP stack and a parser into one large native wheel

## Problems with the evidence

- Network benchmark hits a remote Cloudflare endpoint with n=15 and one batch of 30; no location or machine given
- curl_cffi's median latency and throughput rows are inconsistent with each other (outliers)
- Extraction baseline is the slowest BeautifulSoup backend; the selectolax and lxml timings from the same script are not published

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> ### 2. Throughput, Latency & Python Heap Usage (`https://www.cloudflare.com/cdn-cgi/trace`)
>
> — [github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c64…](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/README.md)

> **Sequential Synchronous Benchmark (15 requests, warm connection):**
>
> — [github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c64…](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/README.md)

> | `▸` `http_tls` (Rust BoringSSL) | 38.0 ms | 24.4 req/s | 16.4 KB | | `▸` `curl_cffi` | 47.2 ms | 10.4 req/s | 19.2 KB |
>
> — [github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c64…](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/README.md)

> **Concurrent Asynchronous Benchmark (30 simultaneous requests):**
>
> — [github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c64…](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/README.md)

> | `▸` `http_tls.AsyncSession` (Native Tokio) | 2.9 ms | 346.0 req/s | 200.0 KB | | `▸` `curl_cffi.AsyncSession` | 4.7 ms | 211.4 req/s | 234.6 KB |
>
> — [github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c64…](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/README.md)

> Against `curl_cffi`, the most widely used fingerprinting client, `http_tls` delivers **1.24x faster median sync latency**, **2.35x higher sync throughput**, and **1.64x higher async throughput** at 30-way concurrency while allocating less Python heap memory.
>
> — [github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c64…](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/README.md)

> Reproduce locally with `python benchmarks/bench_extraction.py` (105.7 KB HTML / 500 product cards, 33.5 KB JSON / 500 items, median of 30 runs):
>
> — [github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c64…](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/README.md)

> | Full HTML5 parse + CSS3 (`500 hrefs`) | **2.87 ms** | `BeautifulSoup (html.parser)`: 60.23 ms | **21.0x faster** |
>
> — [github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c64…](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/README.md)

> | Cached DOM CSS3 (`:not(.sold-out) a::attr(href)`) | **0.093 ms** | `BeautifulSoup .select()`: 7.05 ms | **75.6x faster** |
>
> — [github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c64…](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/README.md)

> | Cached JSON Path `items[*].price` / `$..price` | **0.017 ms** / **0.028 ms** | `json.loads()` + listcomp: 0.283 ms | **10.1x–16.6x faster** |
>
> — [github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c64…](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/README.md)

> parser.add_argument("--n", type=int, default=15, help="Sequential requests count")
>
> — [github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c64…](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/benchmarks/bench_vs_competitors.py)

> for mod in ("bs4", "lxml.html", "parsel", "selectolax.parser"):
>
> — [github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c64…](https://github.com/real-coder-xD/http_tls/blob/efdbe3b5af6ea6129312df405c6486e3ee07aea7/benchmarks/bench_extraction.py)

</details>
