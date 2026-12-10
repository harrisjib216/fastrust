# Lorica (Pingora-based reverse proxy, layer-4 streams)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A dashboard-driven reverse proxy on Cloudflare's Pingora whose new TCP/UDP stream proxying measures at parity with nginx's stream module, within 3% on throughput and with less memory per UDP session.

| | |
|---|---|
| **Beats** | nginx 1.30.7 with its stream module (TCP/UDP proxying), on the same cpuset and with an equivalent configuration |
| **Claimed result** | Lorica vs nginx stream: TCP upload 51.48 vs 52.92 Gbit/s (ratio 0.973); upload proxy CPU per GiB 0.3328 vs 0.3231 s (1.03); TCP download 50.55 vs 51.33 Gbit/s (0.985); download CPU per GiB 0.3388 vs 0.3328 s (1.02); accept-to-backend-connect p99 341.5 vs 318.5 us (1.07 [0.925, 1.220]); UDP hold of 21,766 sessions: 5 of 5 runs held on both; PSS per 1,000 UDP sessions on first fill 3,493 vs 10,070 KiB |
| **Workload** | The e2e performance phase: iperf3 upload and download through a plain TCP stream with several streams per worker, an open-loop connection-setup latency probe, and a UDP echo hold at 80% of Lorica's derived session ceiling, against nginx's stream module with matching backends, timeouts, buffers and access logging. Proxies on CPUs 2-3 with 2 workers each, load generators and backends on separate cpusets. |
| **Metric** | throughput (Gbit/s), proxy CPU seconds per GiB, p99 connection-setup latency, memory per 1,000 UDP sessions |
| **Hardware** | 24 CPUs, 46.7 GiB RAM (CPU model not stated); proxies pinned to 2 CPUs |
| **OS** | Docker Desktop 29.10.1 on WSL2, kernel 6.18.33.2 |
| **Toolchain** | Rust 1.100.1 (rust-toolchain.toml) |
| **Measured** | 2026-12-02 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux x86_64 only |
| **Install** | Signed .deb packages, Docker images, or cargo build from the repository |
| **Links** | [repository](https://github.com/Rwx-G/Lorica) · [benchmark](https://github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69d7/docs/benchmarks.md) |

## Verdict

The claim is parity, not a speedup, and the 1.11.0 release run supports it: TCP throughput is 0.973x and 0.985x nginx's with 2-3% more proxy CPU per GiB, accept-to-connect p99 is 1.07x with an interval spanning 1, and both held 21,766 UDP sessions. Lorica's resident memory for those sessions was about a third of nginx's on first fill.

**Why tier C:** First-party, but with an unusually strict public harness (pinned nginx image, disjoint cpusets, alternating arms, spread rules and bootstrap intervals, pinned Rust 1.100.1); the raw results JSON for the published run is not committed and the CPU model is not named.

## Use it when

- You want nginx-stream-equivalent TCP/UDP proxying (TLS passthrough or termination, PROXY protocol) managed from a UI or API alongside HTTP routes
- Many concurrent UDP sessions where per-session memory matters

## Skip it when

- You expect it to be faster than nginx at layer 4; the measured goal and result are parity
- You need macOS or Windows, or another TLS library than rustls
- You need HTTP/3; it is not supported yet

## How it is fast

Built on Pingora's Tokio-based proxy engine with rustls, in worker-process mode so each core runs its own stream runtime; UDP uses one SO_REUSEPORT socket per worker. Session state for UDP is kept compact, which is where the memory difference comes from. It does not use splice (neither side did in the test).

## What it costs

- A much larger feature surface (dashboard, WAF, cluster, ACME) than a plain nginx stream block
- Linux x86_64 only

## Problems with the evidence

- The TCP series were decided on a second attempt after one nginx run had a single worker carry all the load; that run was excluded
- Docker Desktop on WSL2 adds a virtualised network path; the proxies had only 2 CPUs
- The HTTP numbers in the same table compare Lorica 1.11.0 with its own previous release, not with nginx
- The README also claims parity with HAProxy mode tcp, which this harness does not measure
- Results file for the published run is not committed

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> TCP and UDP proxying at parity with nginx `stream {}` and HAProxy `mode tcp`
>
> — [github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69…](https://github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69d7/README.md)

> The release run's performance phase on commit `6e1cf980`, against nginx `stream` for L4 and against 1.10.10 for NFR1. Machine: Docker Desktop 29.10.1 on WSL2 (kernel 6.18.33.2), 24 CPUs, 46.7 GiB, the machine alone. Larger layout: proxy on CPUs 2-3 with 2 workers, load on 4-5, backends on 6-7.
>
> — [github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69…](https://github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69d7/docs/benchmarks.md)

> | TCP upload throughput | 51.48 Gbit/s (0.7 %) | 52.92 Gbit/s (0.8 %) | 0.973 | >= 0.9 | PASS | | TCP upload proxy CPU per GiB | 0.3328 s | 0.3231 s | 1.03 | <= 1.15 | PASS | | TCP download throughput | 50.55 Gbit/s (1.2 %) | 51.33 Gbit/s (0.4 %) | 0.985 | >= 0.9 | PASS | | TCP download proxy CPU per GiB | 0.3388 s | 0.3328 s | 1.02 | <= 1.15 | PASS | | Accept to backend connect p99 | 341.5 us | 3…
>
> — [github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69…](https://github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69d7/docs/benchmarks.md)

> | UDP hold, 21,766 sessions (80 % of 27,208, bound by source ports) | 5 of 5 runs held | 5 of 5 runs held | - | every run holds | PASS | | PSS per 1,000 UDP sessions, first fill | 3,493 KiB | 10,070 KiB | - | - | reported |
>
> — [github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69…](https://github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69d7/docs/benchmarks.md)

> The TCP series were decided on their second attempt: in the first, one nginx run of five had a single worker carry all the proxy's CPU, which measures the accept spread and is excluded.
>
> — [github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69…](https://github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69d7/docs/benchmarks.md)

> a per-connection access log on   both, no splice on either
>
> — [github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69…](https://github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69d7/docs/benchmarks.md)

> image: nginx:1.30.7@sha256:8a7280c664b1a205092ffea6443299e6d307fe65b6f946b02028fa311c29fd01
>
> — [github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69…](https://github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69d7/tests-e2e-docker/docker-compose.perf.yml)

> channel = "1.100.1"
>
> — [github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69…](https://github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69d7/rust-toolchain.toml)

> Linux x86_64 only: no Windows or macOS, and rustls is the sole TLS provider. HTTP/3 (QUIC) is planned and io_uring is not
>
> — [github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69…](https://github.com/Rwx-G/Lorica/blob/b4de39cfeadb2fa522a45c0beb91e735834d69d7/README.md)

</details>
