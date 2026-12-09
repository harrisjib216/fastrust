# Itsi (Rust-based Rack server for Ruby, against Puma)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (hyper, Tokio) with a Ruby gem interface` · `LGPL-3.0` · 🟢 active

> Rust HTTP server, proxy and gRPC server for Rack apps; several times Puma's throughput on trivial endpoints with one worker, slower with many workers on large responses.

| | |
|---|---|
| **Beats** | Puma 6.6.0 |
| **Claimed result** | Requests/s, Ryzen 5600, HTTP/2 off: hello_world 1 thread 1 worker concurrency 100: Itsi 67222.67 vs Puma 9819.0; cpu_heavy 1 thread 1 worker: 1145.33 vs 969.33; hello_world 5 threads 12 workers concurrency 10: 47707.33 vs 60006.33; sinatra_get 12 workers concurrency 100: 70175.67 vs 41286.0; response_size_large 12 workers concurrency 100: 578.67 vs 1641.0 |
| **Workload** | Rack apps (hello world, CPU-heavy, Sinatra GET, large response bodies) served over loopback, sweeping threads, workers and concurrency, 3 seconds per point |
| **Metric** | requests per second |
| **Hardware** | AMD Ryzen 5 5600X (6 cores / 12 threads); also Apple M1 Pro and Intel N97 in the suite |
| **Toolchain** | Ruby 3.4.3 with YJIT; Itsi 0.2.17 |
| **Measured** | 2025-05-29 |
| **Last commit** | 2026-06-20 |
| **Platforms** | Linux and macOS (x86_64, arm64); Ruby 3 |
| **Install** | gem install itsi |
| **Links** | [repository](https://github.com/wouterken/itsi) · [documentation](https://itsi.fyi) · [benchmark](https://itsi.fyi/benchmarks) |

## Verdict

The author's published results on a Ryzen 5600X favour Itsi most on trivial endpoints with a single worker: hello_world at 67222.67 vs 9819.0 requests/s (about 6.8x, derived from page data). The lead shrinks or reverses as the app does real work or Puma gets processes: a CPU-heavy endpoint is about 1.18x, hello_world with 12 workers at concurrency 10 is slower than Puma (47707.33 vs 60006.33), and large responses with 12 workers run at about a third of Puma's rate (578.67 vs 1641.0). The author's own caveats apply: 3-second runs, load generator on the same machine, no isolation.

**Why tier C:** First-party but unusually open: harness and raw JSON results are public, with server versions, Ruby 3.4.3 with YJIT and three machines; short unisolated runs, and the summary page is chart-only.

## Use it when

- Ruby apps with many light or I/O-bound endpoints, or where you want static files, proxying and gRPC in the app server
- Single-process deployments where Puma's per-request overhead shows

## Skip it when

- CPU-bound handlers: the measured gain was about 1.2x
- Large response bodies with many workers, where Puma was faster

## How it is fast

Connection handling, HTTP parsing, static files and middleware run in Rust on hyper and Tokio outside the GVL, and blocking Ruby handlers can run under a fiber scheduler, so less of each request is spent in Ruby.

## What it costs

- LGPL-3.0
- Native extension: needs a Rust toolchain if no prebuilt gem matches

## Problems with the evidence

- 3-second runs with the load generator on the same host
- Itsi's author ran the suite; summary on the site is charts only
- Itsi also has HTTP/2 rows; Puma does not, so only HTTP/2-off rows are compared here

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> "threads": 1, "workers": 1, "http2": false, "concurrency": 100, "rss_mb": 0.02, "results": { "successRate": 1.0, "total": 3.0, "slowest": 0.07, "fastest": 0.0, "average": 0.0, "requestsPerSec": 67222.67
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/hello_world/itsi.json)

> "threads": 1, "workers": 1, "http2": false, "concurrency": 100, "rss_mb": 0.01, "results": { "successRate": 1.0, "total": 3.04, "slowest": 0.12, "fastest": 0.0, "average": 0.01, "requestsPerSec": 9819.0
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/hello_world/puma.json)

> "version": "puma version 6.6.0"
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/hello_world/puma.json)

> "version": "Itsi version 0.2.17"
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/hello_world/itsi.json)

> "timestamp": "2025-05-29T08:38:37Z"
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/hello_world/itsi.json)

> "threads": 1, "workers": 1, "http2": false, "concurrency": 10, "rss_mb": 0.01, "results": { "successRate": 1.0, "total": 3.0, "slowest": 0.04, "fastest": 0.01, "average": 0.01, "requestsPerSec": 1145.33
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/cpu_heavy/itsi.json)

> "threads": 1, "workers": 1, "http2": false, "concurrency": 10, "rss_mb": 0.0, "results": { "successRate": 1.0, "total": 3.0, "slowest": 0.1, "fastest": 0.0, "average": 0.01, "requestsPerSec": 969.33
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/cpu_heavy/puma.json)

> "threads": 5, "workers": 12, "http2": false, "concurrency": 10, "results": { "successRate": 1.0, "total": 3.0, "slowest": 0.01, "fastest": 0.0, "average": 0.0, "requestsPerSec": 47707.33
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/hello_world/itsi.json)

> "threads": 5, "workers": 12, "http2": false, "concurrency": 10, "results": { "successRate": 1.0, "total": 3.0, "slowest": 0.0, "fastest": 0.0, "average": 0.0, "requestsPerSec": 60006.33
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/hello_world/puma.json)

> "threads": 1, "workers": 12, "http2": false, "concurrency": 100, "results": { "successRate": 1.0, "total": 3.0, "slowest": 0.01, "fastest": 0.0, "average": 0.0, "requestsPerSec": 70175.67
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/sinatra_get/itsi.json)

> "threads": 1, "workers": 12, "http2": false, "concurrency": 100, "results": { "successRate": 1.0, "total": 3.0, "slowest": 2.69, "fastest": 0.0, "average": 0.0, "requestsPerSec": 41286.0
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/sinatra_get/puma.json)

> "threads": 1, "workers": 12, "http2": false, "concurrency": 100, "results": { "successRate": 1.0, "total": 3.05, "slowest": 0.54, "fastest": 0.02, "average": 0.17, "requestsPerSec": 578.67
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/response_size_large/itsi.json)

> "threads": 1, "workers": 12, "http2": false, "concurrency": 100, "results": { "successRate": 1.0, "total": 3.01, "slowest": 2.7, "fastest": 0.0, "average": 0.05, "requestsPerSec": 1641.0
>
> — [github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f1812…](https://github.com/wouterken/itsi-server-benchmarks/blob/8828bffe8f404f181281d29b03838b6824f52f30/results/amd_ryzen_5_5600x_6_core_processor/rack/response_size_large/puma.json)

> All tests were run on Ruby 3.4.3 with YJIT enabled.
>
> — [github.com/wouterken/itsi/blob/8c7889d71ae5f4d5d8aa0012e1984b9e4d6e…](https://github.com/wouterken/itsi/blob/8c7889d71ae5f4d5d8aa0012e1984b9e4d6e89f3/docs/content/benchmarks/index.md)

> * AMD Ryzen 5600 (6 Core / 12 Thread). AMD64
>
> — [github.com/wouterken/itsi/blob/8c7889d71ae5f4d5d8aa0012e1984b9e4d6e…](https://github.com/wouterken/itsi/blob/8c7889d71ae5f4d5d8aa0012e1984b9e4d6e89f3/docs/content/benchmarks/index.md)

> **Short test duration**: Each benchmark ran for only 3 seconds.
>
> — [github.com/wouterken/itsi/blob/8c7889d71ae5f4d5d8aa0012e1984b9e4d6e…](https://github.com/wouterken/itsi/blob/8c7889d71ae5f4d5d8aa0012e1984b9e4d6e89f3/docs/content/benchmarks/index.md)

> **Test clients and server were run on the same device**
>
> — [github.com/wouterken/itsi/blob/8c7889d71ae5f4d5d8aa0012e1984b9e4d6e…](https://github.com/wouterken/itsi/blob/8c7889d71ae5f4d5d8aa0012e1984b9e4d6e89f3/docs/content/benchmarks/index.md)

> All tests were run on Ruby 3.4.3 with YJIT enabled.
>
> — [itsi.fyi/benchmarks](https://itsi.fyi/benchmarks)

</details>
