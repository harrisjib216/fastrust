# Arc Gateway (io_uring reverse proxy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> io_uring thread-per-core reverse proxy claiming 2-2.3x NGINX's throughput, from one 2-vCPU WSL2 run with no published raw data.

| | |
|---|---|
| **Beats** | NGINX (version not stated) as an HTTP/1.1 reverse proxy with worker_processes auto |
| **Claimed result** | WSL2 Debian, 2 vCPU: HTTP/1.1 proxy c=256 102,203 vs 49,930 RPS (2.05x); c=512 96,143 vs 41,740 RPS (2.30x); HTTP/2 high concurrency 100% vs 91.5% success; proxy latency overhead +0.82ms vs +1.35ms (39% lower) |
| **Workload** | wrk against a reverse proxy in front of a local backend returning a 2-byte body; h2load for HTTP/2 with TLS termination |
| **Metric** | Requests per second |
| **Hardware** | WSL2 VM with 2 vCPUs (host CPU not stated) |
| **OS** | Debian under WSL2 |
| **Toolchain** | cargo build --release -p arc-gateway |
| **Last commit** | 2026-03-11 |
| **Platforms** | Linux x86_64 and arm64 (io_uring) |
| **Install** | Release binary via the repository's install.sh, or cargo build --release -p arc-gateway |
| **Links** | [repository](https://github.com/shuakami/Arc) · [documentation](https://arc.sdjz.wiki) · [benchmark](https://github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff757/README.md) |

## Verdict

The README's 2.05x and 2.30x (102,203 vs 49,930 and 96,143 vs 41,740 requests per second) come from one WSL2 Debian VM with 2 vCPUs running wrk with 8 threads, both proxies and the backend at once, and no raw results are committed: the results directory is empty and neither the nginx version nor the run date is given. The repository's harness proxies to Python's ThreadingHTTPServer with the default HTTP/1.0 handler, which is an unlikely backend for about 100,000 proxied requests per second, so it is unclear how the published figures were produced. The design (thread-per-core io_uring) can plausibly beat NGINX on a tiny response, but the evidence is too thin to rely on.

**Why tier D:** First-party headline table only, from a shared 2-vCPU WSL2 VM, without raw output, nginx version, date or hardware details.

## Use it when

- Experimenting with io_uring proxies on recent Linux kernels

## Skip it when

- Production traffic: the project says it is still in active testing
- Kernels or environments where io_uring is disabled

## How it is fast

Each worker thread owns an io_uring ring, buffer pool and connection slab, with multishot accept and pooled upstream keep-alive connections, so requests avoid cross-thread locking and most per-request syscalls.

## What it costs

- Linux-only (io_uring)

## Problems with the evidence

- Load generator, proxies and backend share 2 vCPUs in one WSL2 VM
- No raw results, nginx version or date published; the harness's Python backend makes the RPS figures hard to reproduce
- Arc's default benchmark config uses 1 worker against nginx's worker_processes auto

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Arc delivers 2x the throughput of Nginx in HTTP/1.1 proxy scenarios
>
> — [github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff7…](https://github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff757/README.md)

> Benchmarked on WSL2 Debian (2 vCPU):
>
> — [github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff7…](https://github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff757/README.md)

> | HTTP/1.1 proxy (c=256) | 102,203 RPS | 49,930 RPS | **2.05x** | | HTTP/1.1 proxy (c=512) | 96,143 RPS | 41,740 RPS | **2.30x** | | HTTP/2 high concurrency | 100% success | 91.5% success | — | | Proxy latency overhead | +0.82ms | +1.35ms | **39% lower** |
>
> — [github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff7…](https://github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff757/README.md)

> The project is currently in active testing.
>
> — [github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff7…](https://github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff757/README.md)

> worker_processes auto;
>
> — [github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff7…](https://github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff757/benchmark/scripts/run_h1_wrk_vs_nginx.sh)

> "workers": ${ARC_WORKERS},
>
> — [github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff7…](https://github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff757/benchmark/scripts/run_h1_wrk_vs_nginx.sh)

> | `ARC_WORKERS` | `1` | Arc worker thread count |
>
> — [github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff7…](https://github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff757/docs/benchmarks/index.mdx)

> | `THREADS` | `8` | wrk thread count |
>
> — [github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff7…](https://github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff757/docs/benchmarks/index.mdx)

> "$PYTHON_BIN" "$ROOT/benchmark/backends/http_ok_backend.py" \   --port "$BACKEND_PORT" \   --name "python-backend" \   --payload-bytes 2
>
> — [github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff7…](https://github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff757/benchmark/scripts/run_h1_wrk_vs_nginx.sh)

> from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
>
> — [github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff7…](https://github.com/shuakami/Arc/blob/60f1aa953b680d307b36198d0ed9eb5f682ff757/benchmark/backends/http_ok_backend.py)

</details>
