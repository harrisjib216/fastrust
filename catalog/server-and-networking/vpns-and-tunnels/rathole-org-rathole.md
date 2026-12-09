# rathole (NAT-traversal reverse tunnel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [VPNs and tunnels](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟡 stale

> Rust frp alternative for exposing services behind NAT; its 2021 loopback test beat frp 0.38 4.4x on TCP, a 2025 third-party run 1.8x, both CPU-bound.

| | |
|---|---|
| **Beats** | frp (fast reverse proxy, in Go): frp 0.38.0 in rathole's own 2021 benchmark; an unstated frp build in floo's 2025 run |
| **Claimed result** | rathole benchmark page, HTTP latency in ms through rathole vs frp: 2.113 vs 2.55 at 1 QPS, 2.064 vs 2.011 at 3000 QPS, 2.569 vs 7907 at 4000 QPS. Its chart images (labels drawn as outlines, not text) read TCP 3620 vs 824 Mbit/s, UDP 217 vs 74.1 Mbit/s and HTTP 6164.84 vs 3897.23 QPS, about 4.4x, 2.9x and 1.6x, with memory of about 7 to 8 MB for rathole's server and client against 60 to 67 MB for frp's (read from the chart images, derived from page data). floo README (Apple M1, single-stream iperf3 over loopback): "FRP: 9.2 Gbps, Rathole: 16.6 Gbps", rathole 1.8x frp (derived from page data) |
| **Workload** | rathole's run: iperf3 and an nginx 1.20.2 default page exposed through each tunnel on one machine over loopback, the client and server of each tunnel on the same host, token auth and no encryption; vegeta for HTTP throughput (-rate 0, 48 workers, 30 s) and for latency at fixed rates; memory sampled during a 30 s, 1,000 req/s vegeta run. floo's run: iperf3 single stream over loopback through each tunnel, 1-second duration. |
| **Metric** | throughput (Mbit/s, requests per second); latency (ms); memory (RSS) |
| **Hardware** | rathole's run: 2x Intel Xeon E5-2620 @ 2.00GHz, 16GB RAM. floo's run: Apple M1 (4 vCPU) |
| **OS** | rathole's run: Arch Linux, kernel 5.15.11-arch2-1. floo's run: macOS (not otherwise stated) |
| **Toolchain** | rathole commit 1180c7e5 (December 2021), frp 0.38.0, iperf 3.10.1, vegeta; floo's run does not state the rathole or frp versions |
| **Measured** | 2021-12-28 |
| **Last commit** | 2026-08-23 |
| **Platforms** | Linux, macOS and Windows release binaries, a Docker image, and builds small enough for routers (about 500 KiB minimized) |
| **Install** | cargo install rathole, release binaries, or the rapiz1/rathole Docker image |
| **Links** | [repository](https://github.com/rathole-org/rathole) · [documentation](https://docs.rs/crate/rathole/latest) · [benchmark](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/docs/benchmark.md) |

## Verdict

rathole's 2021 loopback benchmark against frp 0.38.0 shows 4.4x the TCP bitrate, 2.9x the UDP bitrate, 1.6x the HTTP requests per second and about an eighth of the memory, and frp's latency collapsing at 4,000 QPS (derived from page data). A 2025 loopback run by the author of a competing Zig tunnel still had rathole ahead, but by 1.8x (derived from page data). Both tests are CPU-bound loopback runs, and rathole's own README warns that over a real network the bandwidth and latency gains may be small; the frp it beat in 2021 is about 30 releases old.

**Why tier B:** rathole's benchmark is first-party but states the date, commit, CPU, kernel, frp version, configs and commands; its throughput and memory figures are only in chart images. The 2025 comparison is by floo's author, independent of both rathole and frp, with its script public but no rathole or frp versions stated.

## Use it when

- You expose TCP or UDP services from behind NAT on a small VPS or a router, where rathole's memory use (several MB against frp's tens of MB in its own test) matters
- The tunnel host is CPU-bound: fast links, high connection counts or a weak CPU, where both loopback tests put rathole ahead of frp

## Skip it when

- Your link is the bottleneck: rathole's README says the bandwidth and latency may not improve significantly over a real network
- You need frp's HTTP features (virtual hosts, load balancing, dashboard, plugins) or an actively released project: frp ships regularly while rathole has not released since 2023

## How it is fast

rathole is a small Tokio program that forwards TCP and UDP between a public server and a client behind NAT over a TCP control channel per service plus data channels that carry the forwarded traffic, with optional Noise or TLS encryption. It does less than frp (no HTTP virtual hosts, dashboards or plugins), and its memory gap reflects Rust's lack of a garbage collector and Go runtime. Its README says the throughput gap shows up when forwarding is CPU-bound, as on loopback, and does not promise faster transfers over a network-bound link.

## What it costs

- Narrower than frp: TCP and UDP forwarding with per-service tokens, without HTTP routing, a dashboard or plugins
- Configuration is split between client and server files, and every service needs a token

## Problems with the evidence

- The headline comparison is from December 2021 against frp 0.38.0; frp has had many releases since, and no current rathole-vs-frp run on current versions of both has been published
- Both benchmarks run over loopback with client and server on one host, so they measure CPU cost per byte, not real-network performance
- rathole's throughput and memory figures exist only as chart images; only the latency table is text
- floo's comparison was written by the author of a competing tunnel, runs one stream for 1 second, and does not state versions or how rathole and frp were configured
- Latency was the same as frp's up to 3,000 QPS; the 7,907 ms figure is frp failing at 4,000 QPS, not a steady-state latency gap

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> **High Performance** Much higher throughput can be achieved than frp, and more stable when handling a large volume of connections.
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/README.md)

> The benchmark is done on local loopback, indicating the performance when the task is cpu-bounded. One can gain quite a improvement if the network is not the bottleneck. Unfortunately, that's not true for many users. In that case, the main benefit is lower resource consumption, while the bandwidth and the latency may not improved significantly.
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/README.md)

> **as small as ~500KiB**
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/README.md)

> > Date: 2021/12/28
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/docs/benchmark.md)

> > Version: commit 1180c7e538564efd69742f22e77453a1b74a5ed2
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/docs/benchmark.md)

> > Arch Linux with 5.15.11-arch2-1 kernel > > Intel Xeon CPU E5-2620 @ 2.00GHz *2 > > 16GB RAM
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/docs/benchmark.md)

> frp 0.38.0 with the following configuration:
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/docs/benchmark.md)

> nginx/1.20.2 listens on port 80, with the default test page.
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/docs/benchmark.md)

> echo 'GET http://127.0.0.1:5203' | vegeta attack -rate 0 -duration 30s -max-workers 48
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/docs/benchmark.md)

> |QPS|latency(rathole)|latency(frp)| |--|--|---| |1|2.113|2.55| |1000|1.723|1.742| |2000|1.845|1.749| |3000|2.064|2.011| |4000|2.569|7907|
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/docs/benchmark.md)

> But with QPS of 4000, frp starts reporting lots of errors and the latency grows to even seconds.
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/docs/benchmark.md)

> The graph shows the memory usage of frp and rathole when `vegeta attack -duration 30s -rate 1000` is executed. rathole uses much less memory than frp.
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/docs/benchmark.md)

> !tcp_bitrate !udp_bitrate
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/docs/benchmark.md)

> Benchmarked on Apple M1 (4 vCPU), 1 second duration:
>
> — [github.com/YUX/floo/blob/58adc6f2ef584bca2c60336ad627878e35caa99b/R…](https://github.com/YUX/floo/blob/58adc6f2ef584bca2c60336ad627878e35caa99b/README.md)

> FRP: 9.2 Gbps, Rathole: 16.6 Gbps (single stream baseline)
>
> — [github.com/YUX/floo/blob/58adc6f2ef584bca2c60336ad627878e35caa99b/R…](https://github.com/YUX/floo/blob/58adc6f2ef584bca2c60336ad627878e35caa99b/README.md)

> # Comprehensive benchmark suite: raw loopback, Floo plaintext/encrypted (all ciphers), frp, rathole
>
> — [github.com/YUX/floo/blob/58adc6f2ef584bca2c60336ad627878e35caa99b/r…](https://github.com/YUX/floo/blob/58adc6f2ef584bca2c60336ad627878e35caa99b/run_benchmarks.sh)

> version = "0.5.0"
>
> — [github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2…](https://github.com/rathole-org/rathole/blob/a292f7ed5402f840415fc6a53827da2f34337856/Cargo.toml)

</details>
