# Ferron 3 (web server and reverse proxy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust web server whose own benchmarks show 1.5x NGINX on tiny files and cached pages, while its chart data has NGINX 1.8x faster as a reverse proxy.

| | |
|---|---|
| **Beats** | NGINX built from its master branch with the zstd module, worker_processes = nproc and worker_connections 1024; Caddy, HAProxy (maxconn 1024), Traefik, Apache and OpenLiteSpeed in some scenarios, all on the same server |
| **Claimed result** | Ferron's page, req/s: small (226B) HTML files 133,517 vs NGINX 86,313 and Caddy 74,837; cached WordPress 91,926 vs NGINX fastcgi_cache 60,156 and OpenLiteSpeed 63,730; HTTP/3 114,798. Chart data: HTTP/3 NGINX 12274.63, Caddy 93246.8; JSON logging on, Ferron 3 142120.31 vs NGINX 84744.97; 10KB files Ferron 3 6144.74 vs NGINX 7601.48; reverse proxy at 201 connections Ferron 3 91329.96 vs NGINX 125887.98, at 501 connections 76893.8 vs 162658.75, at 9901 connections 47128.86 vs NGINX 12947.07 and HAProxy 17266.06. Against NGINX that is 1.55x on 226B files, 1.53x on cached WordPress, 9.35x on HTTP/3, 1.68x with JSON logging, 0.81x on 10KB files, 0.56x at each server's reverse-proxy peak and 3.64x at 9,901 connections (derived from page data) |
| **Workload** | Five scenarios over TLS on one server: static files (226 B HTML, 10 KB and 2 MB, with and without on-the-fly zstd) with h2load -n 500000 -c 100 -t 16 -m 8; reverse proxying with round-robin to four Node.js "Hello World" backends over Unix sockets, swept from 1 to 9,901 concurrent connections; a cached WordPress front page with h2load from localhost; a 226 B file over HTTP/3 with tquic_client; and static serving with structured JSON access logging. Each server writes an access log. |
| **Metric** | throughput |
| **Hardware** | Server: AMD Ryzen 7 8700G desktop, 32 GB RAM. Client: laptop with an Intel Core Ultra 7 258V on Wi-Fi, the server on Ethernet (cached WordPress run on the server itself) |
| **OS** | Server: Kubuntu 26.04 live USB, Linux 7.0.0-14-generic. Client: Omarchy (Arch Linux), Linux 7.1.9 |
| **Toolchain** | Ferron 3 built from its develop-3.x branch with cargo build --release (workspace profile: lto = true, codegen-units = 1, panic = abort); NGINX, Caddy, HAProxy and the rest built from their main branches by the harness; rustc version not stated |
| **Measured** | 2026-09-02 |
| **Last commit** | 2026-11-29 |
| **Platforms** | Linux (installer script, packages, Docker images); Windows and Unix archives are built |
| **Install** | Installer script or packages from ferron.sh, or the ferronserver/ferron Docker image (not on crates.io) |
| **Links** | [repository](https://github.com/ferronweb/ferron) · [documentation](https://ferron.sh/docs) · [benchmark](https://ferron.sh/benchmarks) |

## Verdict

Ferron's own page leads with wins of 1.55x on tiny static files, 1.53x on cached WordPress and 9.4x on HTTP/3 (derived from page data), but its chart data shows NGINX ahead on 10 KB files and well ahead as a reverse proxy: NGINX peaked at 162,659 req/s against Ferron 3's 91,330. Ferron leads only past about 2,000 connections, where the NGINX and HAProxy configs hit their 1,024-connection limits, and the HTTP/3 comparison runs NGINX's QUIC listener without reuseport.

**Why tier A:** First-party, but the build-and-run harness and every server config are public, the server and client hardware and kernels are stated, and per-scenario numbers are in the page's chart data. Every server is built from a branch head on the day rather than a pinned version, and no rustc version is given.

## Use it when

- Serving many tiny static responses or cached WordPress pages, where its own numbers put it about 1.5x ahead of NGINX
- You want HTTP/3, automatic TLS and a short configuration without tuning connection limits

## Skip it when

- Reverse proxying at ordinary concurrency: NGINX's chart line is above Ferron 3's at every step from 101 to 1,901 connections, peaking at 162,659 req/s to Ferron's 91,330
- Files of 10 KB and up, where it trails NGINX, Apache and Ferron 2
- You need a long release history: version 3 is still a release candidate

## How it is fast

Ferron is an async Rust server serving HTTP/1, HTTP/2 and HTTP/3 itself, with keep-alive upstream pools for reverse proxying, an in-process cache that speaks WordPress's LSCache conventions, and built-in zstd. Its page does not explain the small-file lead; its steadier behavior at thousands of connections owes at least as much to the competitors' 1,024-connection configs as to Ferron.

## What it costs

- Its configuration language is its own, so moving from NGINX means rewriting configs (a migration guide exists)
- Far smaller ecosystem of modules and operational experience than NGINX or HAProxy
- Release-candidate status: 3.0 changes are still landing

## Problems with the evidence

- First-party benchmark, built from branch heads on the day; nothing in the harness pins a version
- The load generator ran on a laptop over Wi-Fi; the 2 MB results (26 to 37 req/s) and 10 KB results (6,100 to 7,600 req/s) top out near the same 75 MB/s, which looks like the wireless link rather than the servers (derived from page data)
- The reverse-proxy configs give HAProxy a global maxconn of 1024 and NGINX worker_connections 1024, so the 70.2% and 77.8% error rates and NGINX's collapse past about 2,000 connections reflect those limits, not the servers' capacity
- The NGINX HTTP/3 config listens with quic but without reuseport, which NGINX's documentation says QUIC needs to work properly with multiple workers; 12,275 req/s against Caddy's 93,247 suggests the gap is configuration
- Ferron compresses at zstd level 4 because the level is hard-coded, against level 3 for the others; and NGINX's 256-byte zstd_min_length leaves the 226 B file uncompressed
- The page's headline lists only the scenarios Ferron wins; the losses are in the chart data, not the text

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> Small files: Ferron 3 served small (226B) HTML files at 133,517 req/s (compared to NGINX’s 86,313 req/s and Caddy’s 74,837 req/s).
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> It served 114,798 req/s in this test, ahead of NGINX’s QUIC implementation in the same setup.
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> Edge caching: serving cached WordPress pages, Ferron 3 achieved 91,926 req/s , compared to OpenLiteSpeed (63,730 req/s) and NGINX (60,156 req/s).
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> {"name":"Uncompressed HTML (226B)","ferron":133517.77,"competitors":[107110.14,78235.54,74837.39,86313.52]}
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> {"name":"Small file serving (10KB)","ferron":6144.74,"competitors":[7439.09,7599.51,6487.79,7601.48]}],"unit":"req/s","competitors":["Ferron 2","Apache","Caddy","NGINX"],"ferron":"Ferron 3"}
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> {"name":"Cached WordPress front page","ferron":91926.97,"competitors":[6256.34,60156.17,63730.8]}],"unit":"req/s","competitors":["Apache (W3 Total Cache)","NGINX (fastcgi_cache)","OpenLiteSpeed (LSCache)"]
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> {"name":"HTTP/3 (QUIC) throughput","ferron":114798.91,"competitors":[93246.8,12274.63]}],"unit":"req/s","competitors":["Caddy","NGINX"]
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> {"name":"Structured JSON logging enabled","ferron":142120.31,"competitors":[107276.57,72938.82,84744.97]}],"unit":"req/s","competitors":["Ferron 2","Caddy","NGINX"]
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> {"concurrency":"201","ferron":"91329.96","competitors":["105987.33","42895.18","67742.55","61062.44","125887.98"]}
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> {"concurrency":"501","ferron":"76893.8","competitors":["105913.24","39646.31","104854.23","57891.61","162658.75"]}
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> {"concurrency":"9901","ferron":"47128.86","competitors":["15777.82","0.0","17266.06","28195.01","12947.07"]}],"unit":"req/s","competitors":["Ferron 2","Traefik","HAProxy","Caddy","NGINX"],"ferron":"Ferron 3"}
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> NGINX and HAProxy experienced high error rates (up to 77.8% and 70.2% respectively) under high concurrency, while Ferron 3 maintained a 100% success rate with zero errors up to 9,901 concurrent connections.
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> The client was connected via Wi-Fi, while the server was connected via Ethernet.
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> The server was a desktop PC with an AMD Ryzen 7 8700G CPU running Kubuntu 26.04 with Linux kernel version 7.0.0-14-generic.
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> Benchmarks run on AMD Ryzen 7 8700G, 32GB RAM, with the h2load -n 500000 -c 100 -t 16 -m 8 command | Linux kernel version 7.0.0-14-generic | Benchmarks performed on September 2, 2026
>
> — [ferron.sh/benchmarks](https://ferron.sh/benchmarks)

> maxconn ${WORKER_CONNECTIONS:-1024}
>
> — [github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e…](https://github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e51d90ec10ac2/server/scenarios/scenario2-reverse-proxy/haproxy.conf.sh)

> worker_processes ${WORKERS:-$(nproc)}; error_log /dev/null; pid /tmp/bench-nginx.pid;  events {     worker_connections ${WORKER_CONNECTIONS:-1024}; }
>
> — [github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e…](https://github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e51d90ec10ac2/server/scenarios/scenario2-reverse-proxy/nginx.conf.sh)

> listen ${BENCH_PORT:-443} quic;
>
> — [github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e…](https://github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e51d90ec10ac2/server/scenarios/scenario5-http3/nginx.conf.sh)

> # Note: Compression level is hardcoded to 4 in Ferron 3; cannot be set to 3
>
> — [github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e…](https://github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e51d90ec10ac2/server/scenarios/scenario1-zstd/ferron3.conf.sh)

> zstd_min_length 256;
>
> — [github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e…](https://github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e51d90ec10ac2/server/scenarios/scenario1-zstd/nginx.conf.sh)

> REPO_URL[ferron3]="https://github.com/ferronweb/ferron.git" REPO_BRANCH[ferron3]="develop-3.x"
>
> — [github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e…](https://github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e51d90ec10ac2/server/lib/fetch.sh)

> REPO_URL[nginx]="https://github.com/nginx/nginx.git" REPO_BRANCH[nginx]="master"
>
> — [github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e…](https://github.com/ferronweb/benchmarking/blob/60351ddce2bd2ad104ace3fe9e2e51d90ec10ac2/server/lib/fetch.sh)

> [profile.release] strip = true lto = true codegen-units = 1 panic = "abort"
>
> — [github.com/ferronweb/ferron/blob/32be63405c404fb1c0487412d377a0fece…](https://github.com/ferronweb/ferron/blob/32be63405c404fb1c0487412d377a0fece6898a6/Cargo.toml)

> version = "3.0.0-rc.11"
>
> — [github.com/ferronweb/ferron/blob/32be63405c404fb1c0487412d377a0fece…](https://github.com/ferronweb/ferron/blob/32be63405c404fb1c0487412d377a0fece6898a6/bin/Cargo.toml)

</details>
