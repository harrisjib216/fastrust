# Aralez (Pingora-based reverse proxy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Pingora-based Rust reverse proxy whose README chart beats NGINX, while its own fuller benchmark has NGINX ahead 1.7-1.9x until NGINX starts failing.

| | |
|---|---|
| **Beats** | NGINX and HAProxy as HTTP/1.1 and TLS reverse proxies, with Envoy, Traefik and Caddy in the same runs |
| **Claimed result** | README chart (three batches at 800 concurrent users: plain HTTP/1.1, HTTP/2 over TLS, mixed): Aralez peaks near 108K requests a second on HTTP/1.1 against NGINX's 45K to 76K and Traefik's 52K to 58K, and stays ahead of both in the TLS and mixed batches (read from the chart image, derived from page data); aralez.rs benchmark, successful responses counted by 1 of 4 oha instances: at 1024 connections Aralez Glibc 1693385, Nginx 2927406, HAProxy 1575185, Envoy 867123, Traefik 900769, Caddy 624070; at 2048 connections Aralez Glibc 1552145, Nginx 2919024, HAProxy 1461844; at 8192 connections Aralez Glibc 1510144, Nginx 1379515 with 1753253 5xx; at 16384 connections Aralez Glibc 1974545, Nginx 748877 with 1523376 5xx, HAProxy 1353680; NGINX 1.73x and 1.88x Aralez at 1,024 and 2,048 connections, Aralez 1.07x HAProxy at 1,024, 1.9x Traefik and 2.0x Envoy at 1,024, and 2.6x NGINX at 16,384 (derived from page data) |
| **Workload** | aralez.rs run: each proxy on the same 8-thread host on its own port, proxying 60 URLs (mostly HTTPS, deep paths) to 3 upstream machines serving a sample JSON file, mixed GET and POST with JSON bodies, 4 oha instances each holding 1,024 to 32,768 connections, over 10 Gbit networking; results are from one of the four oha instances. README run: Aralez, NGINX and Traefik on one server proxying to 3 NGINX upstreams returning hardcoded JSON, 800 concurrent users, over 1 Gbit switch ports. |
| **Metric** | throughput (successful responses and requests per second) |
| **Hardware** | aralez.rs run: 4-core (8 threads) Intel Xeon E5-2699C v4 @ 2.20GHz for every machine. README run: Intel Xeon E-2174G @ 3.80GHz, 64 GB RAM |
| **OS** | Linux with tuned kernel parameters (sysctl.conf published); distribution not stated |
| **Toolchain** | aralez-x86_64-glibc and musl release binaries, Aralez with 8 threads, NGINX with 8 workers and an upstream keepalive pool of 512, HAProxy with nbthread 16; versions of the proxies and oha not stated |
| **Measured** | 2026-03 |
| **Last commit** | 2026-12-03 |
| **Platforms** | Linux x86_64 and aarch64 release binaries (glibc and musl), Docker images |
| **Install** | Release binaries, the sadoyan/aralez Docker image, or cargo install aralez |
| **Links** | [repository](https://github.com/sadoyan/aralez) · [documentation](https://aralez.rs) · [benchmark](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md) |

## Verdict

The README's 2025 chart shows Aralez serving well above NGINX and Traefik, but the author's fuller 2026 benchmark, with configs and raw output published, has NGINX completing 1.73x as many successful requests as Aralez at 1,024 connections and 1.88x at 2,048, with Aralez level with HAProxy (1.07x) and ahead of Envoy, Traefik and Caddy (derived from page data). Aralez comes out on top only from 8,192 connections, where NGINX answers about half its requests with 502s.

**Why tier C:** First-party. The 2026 run publishes every proxy's config, the oha output and the CPU, but no versions of Aralez, NGINX, HAProxy or oha, no build flags, and one run per point; the README comparison is a Grafana screenshot with no configs.

## Use it when

- You want a Pingora-based proxy without writing Rust: YAML upstreams that reload without a restart, Consul or Kubernetes discovery, ACME certificates and built-in JWT or API-key auth
- You run at very high connection counts per instance, where the author's run had Aralez still returning mostly 200s while NGINX returned large numbers of 502s

## Skip it when

- You expect more throughput than NGINX at ordinary concurrency: in the author's own published run NGINX completed 1.7 to 1.9 times as many requests up to 2,048 connections
- You need a long operational record, third-party audits or a large module ecosystem, which NGINX and HAProxy have

## How it is fast

Aralez is a configuration layer over Cloudflare's Pingora (Tokio, a shared upstream connection pool, OpenSSL or BoringSSL for TLS) with hot-reloaded YAML upstreams, Consul and Kubernetes discovery, auth and caching. Its benchmark config gives it an upstream keepalive pool of 1,500 connections; nothing beyond Pingora's design is documented as a source of speed over NGINX.

## What it costs

- A young project with frequent 0.x releases; configuration keys and behaviour change between versions
- A narrower feature set than NGINX or HAProxy, configured as host and path entries in YAML rather than a general configuration language

## Problems with the evidence

- The README comparison is a Grafana screenshot with no configs, versions or raw output; NGINX's line in it swings between about 27K and 76K requests a second within a batch, which suggests trouble with the setup rather than a steady rate
- In the 2026 run NGINX's 5xx responses are 502 Bad Gateway, failures reaching the upstreams; its upstream keepalive pool was 512 per worker against Aralez's 1,500, so the high-concurrency gap may reflect configuration rather than proxy speed
- Envoy returned 449,578 404s at 4,096 connections in the raw output, so its route config did not match every test URL
- The proxies did not get equal threads: HAProxy had 16 on an 8-thread host while Aralez and NGINX had 8
- All numbers are from one of four concurrent oha instances, one 5-minute run per point, with no versions of any proxy or of oha stated
- The table labels the second Aralez build "Musl", while the raw output calls it "ARALEZ BORRING"

## Evidence

<details>
<summary>37 quotes from the sources, checked 2026-12-08</summary>

> Built on Rust, on top of **Cloudflare’s Pingora engine**, **Aralez** delivers world-class performance, security and scalability — right out of the box.
>
> — [github.com/sadoyan/aralez/blob/7ec35c0bb5d2cdfff082c36bbf081203c879…](https://github.com/sadoyan/aralez/blob/7ec35c0bb5d2cdfff082c36bbf081203c879f336/README.md)

> This benchmark is done on 4 servers. With CPU Intel (R) Xeon (R) E-2174G CPU @ 3.80GHz, 64 GB RAM.
>
> — [github.com/sadoyan/aralez/blob/7ec35c0bb5d2cdfff082c36bbf081203c879…](https://github.com/sadoyan/aralez/blob/7ec35c0bb5d2cdfff082c36bbf081203c879f336/README.md)

> 1. Sever runs Aralez, Traefik, Nginx on different ports. Tuned as much as I could .
>
> — [github.com/sadoyan/aralez/blob/7ec35c0bb5d2cdfff082c36bbf081203c879…](https://github.com/sadoyan/aralez/blob/7ec35c0bb5d2cdfff082c36bbf081203c879f336/README.md)

> The results show requests per second performed by Load balancer. You can see 3 batches with 800 concurrent users.
>
> — [github.com/sadoyan/aralez/blob/7ec35c0bb5d2cdfff082c36bbf081203c879…](https://github.com/sadoyan/aralez/blob/7ec35c0bb5d2cdfff082c36bbf081203c879f336/README.md)

> - Proxy servers running on same host with different ports - 4× Oha instances for parallel testing of GET/POST requests - 3× Upstream servers on separate machines with sample JSON file responses
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> - All instances: 4 Core+HT Intel Xeon CPU E5-2699C v4 @ 2.20GHz - 60 URLs (deep / nested paths), majority HTTPS (TLS termination active)
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> - 4 × 1024 / 2048 / 4096 / 8192 / 16384 / 32768 concurrent connections
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> Results shown are from 1 of 4 concurrent Oha instances. **Success Rate** includes all responses (2xx, 4xx, 5xx); real success rates are lower for all servers.
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | Server | success | avg ms | avg rps | p50 (ms) | p75 (ms) | p90 (ms) | p99 (ms) | resp 2xx | resp 5xx | timeout |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> #### 1024 Connections
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | Aralez Glibc | 100.00% | 181.26 | 5647.36 | 113.43 | 214.51 | 350.34 | 3766.54 | 1693385 | 15 | 0 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | HAProxy | 100.00% | 194.88 | 5253.44 | 140.18 | 234.96 | 364.24 | 947.78 | 1575185 | 0 | 0 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | Envoy | 100.00% | 296.80 | 3449.66 | 236.70 | 390.55 | 568.72 | 1214.76 | 867123 | 65 | 0 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | Nginx | 100.00% | 104.77 | 9760.28 | 25.09 | 63.53 | 270.73 | 1004.30 | 2927406 | 14 | 0 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | Traefik | 100.00% | 340.62 | 3005.66 | 288.95 | 443.04 | 667.12 | 3518.50 | 900769 | 0 | 0 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | Caddy | 100.00% | 489.99 | 2081.51 | 385.36 | 601.50 | 886.57 | 2823.21 | 624070 | 0 | 0 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> #### 2048 Connections
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | Aralez Glibc | 100.00% | 394.26 | 5180.70 | 278.78 | 502.41 | 779.27 | 2122.70 | 1552145 | 382 | 0 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | HAProxy | 100.00% | 419.82 | 4878.37 | 389.70 | 490.35 | 616.21 | 1217.53 | 1461844 | 0 | 0 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | Nginx | 100.00% | 205.15 | 9925.74 | 37.30 | 242.92 | 483.67 | 1949.74 | 2919024 | 57271 | 0 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> #### 8192 Connections
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | Aralez Glibc | 96.72% | 1433.87 | 5229.03 | 1172.38 | 1836.76 | 2913.85 | 6847.36 | 1510144 | 333 | 49894 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | Nginx | 99.70% | 660.06 | 10492.42 | 89.72 | 367.11 | 941.47 | 11447.54 | 1379515 | 1753253 | 4626 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> #### 16384 Connections
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | Aralez Glibc | 91.82% | 1889.47 | 7239.63 | 1419.06 | 2030.44 | 3545.49 | 8970.15 | 1974545 | 8115 | 175656 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | HAProxy | 87.25% | 2847.87 | 5214.37 | 2529.60 | 2875.75 | 3651.98 | 9037.74 | 1353680 | 0 | 197139 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> | Nginx | 93.04% | 1532.27 | 8180.35 | 247.81 | 717.42 | 2268.38 | 25872.09 | 748877 | 1523376 | 165484 |
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> Best throughput plus stability in a single measure. Stable under high load with predictable behavior.
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> Best throughput for low concurrent connections. Fails at high connection counts with many 5xx errors.
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/content/docs/perf.md)

> [502] 1843317 responses
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/static/images/stresstest/resuls/1/4096.txt)

> [404] 449578 responses
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/static/images/stresstest/resuls/1/4096.txt)

> ======= ARALEZ BORRING =======
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/static/images/stresstest/resuls/1/4096.txt)

> worker_processes 8;
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/static/images/stresstest/configs/nginx.conf)

> keepalive 512;
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/static/images/stresstest/configs/nginx-vhosts.conf)

> threads: 8 # Number of daemon threads default setting
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/static/images/stresstest/configs/aralez-main.yaml)

> upstream_keepalive_pool_size: 1500
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/static/images/stresstest/configs/aralez-main.yaml)

> nbthread 16
>
> — [github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e00…](https://github.com/sadoyan/aralez-docs/blob/26f2bf671d3689a754dd6224dba6e0052e714f50/static/images/stresstest/configs/haproxy.cfg)

</details>
