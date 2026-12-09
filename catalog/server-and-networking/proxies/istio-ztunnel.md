# ztunnel (Istio ambient mode's node proxy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Istio's Rust per-node mTLS proxy; ambient mode added a twelfth of the Envoy sidecars' p99 latency in an independent test, but it only handles L4.

| | |
|---|---|
| **Beats** | Envoy as Istio's sidecar proxy (Istio sidecar mode), with the same mesh's mTLS; Linkerd, Cilium and Calico encryption in Istio's 2025 throughput chart |
| **Claimed result** | Independent report (arXiv 2411.02267, Table II: mTLS, 3200 RPS, 1600 connections, inter-node), added over the no-mesh baseline: Istio Ambient (ztunnel) +0.03 s p99, CPU +0.23 client / +0.24 server cores, memory +86 / +97 MiB; Istio sidecar (Envoy) +0.37 s, +0.74 / +0.74 cores, +355 / +173 MiB. Its summary: mTLS raised latency 166% for Istio and 8% for Istio Ambient. Istio docs (Istio 1.24, 1000 HTTP requests per second of 1 KB): one sidecar with 2 worker threads about 0.20 vCPU and 60 MB, one waypoint 0.25 vCPU and 60 MB, one ztunnel 0.06 vCPU and 12 MB; average latency p90/p99 0.63ms-0.88ms for sidecars vs 0.16ms-0.20ms for ambient. Istio's 2025 iperf chart (single connection, labels in the SVG image, not text) reads 28.6 Gb/s cross-node and 36.1 same-node for Istio Ambient against 20.4 and 26.4 for Istio Sidecar, 12.7 and 13.6 for Linkerd and 3.3 for Cilium WireGuard, so ambient is 1.40x and 1.37x the sidecar (read from the chart image, derived from page data). Istio says ztunnel's performance "has improved by 75%" over 4 releases. Linkerd's 2025 run put Linkerd 11.2ms ahead of Istio Ambient |
| **Workload** | Mutual TLS between a client and a server pod on Kubernetes. arXiv report: Fortio at 320, 3,200 or 12,800 RPS (2 RPS per connection) for 5 minutes against a Go server that waits 200 ms, inter-node, on OpenShift on GCP. Istio docs: http/1.1 with 1 KB payloads at 500 to 1,500 RPS over 4 client connections, 2 proxy workers. Istio 2025 blog: one iperf3 TCP connection, the mean of 3 runs, cross-node and same-node. |
| **Metric** | latency; CPU and memory; throughput (Gb/s) |
| **Hardware** | arXiv report: GCP n2d-highcpu-8 nodes (8 vCPU, 8 GB). Istio docs latency: 5 bare-metal M3 Large machines in the CNCF Community Infrastructure Lab, Flannel CNI. Istio 2025 throughput: 16-core x86 machines |
| **OS** | arXiv report: Fedora CoreOS 36, Kubernetes 1.24.6 (OpenShift). Istio 2025 throughput: Linux 6.13 |
| **Toolchain** | ztunnel as shipped in Istio (1.24 for the docs figures, 1.26 prerelease for the 2025 throughput chart; the arXiv report does not state versions). The repository requires Rust 1.90 and builds with AWS-LC for TLS crypto and jemalloc by default |
| **Measured** | 2025-03-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux nodes in Kubernetes, deployed by Istio as a per-node DaemonSet |
| **Install** | Not a library and not on crates.io: installed as part of Istio's ambient mode (istioctl install --set profile=ambient, or the ztunnel Helm chart) |
| **Links** | [repository](https://github.com/istio/ztunnel) · [documentation](https://istio.io/latest/docs/ambient/architecture/data-plane/) · [benchmark](https://istio.io/latest/blog/2025/ambient-performance/) |

## Verdict

For mTLS between pods, every published comparison has Istio ambient mode, whose data path is the Rust ztunnel, costing less than Envoy sidecars. In the independent 2024 report the sidecars added 12x ztunnel's p99 latency, 3.2x its client-side CPU and 4.1x its client-side memory (derived from page data); Istio's own figures give a ztunnel 0.06 vCPU and 12 MB where a sidecar takes 0.20 vCPU and 60 MB, and 1.40x a sidecar's single-connection throughput (derived from page data). The comparison is not like for like: ztunnel only does L4 (mTLS, L4 policy and telemetry), and HTTP features still need an Envoy waypoint.

**Why tier B:** The latency, CPU and memory comparison comes from a Tel Aviv University, Reichman University and Red Hat report, independent of Istio, with its scripts published and node type stated but mesh versions not. Istio's throughput, resource and latency figures are first-party, with versions and machines stated but throughput only in chart images.

## Use it when

- You run Istio and mainly need mTLS, L4 authorization and L4 telemetry between pods: ambient mode costs a fraction of the CPU, memory and latency of Envoy sidecars
- You run many small pods, where one ztunnel per node replaces one sidecar per pod

## Skip it when

- Every service needs HTTP routing, retries or L7 policy: that traffic goes through Envoy waypoint proxies, which Istio puts at 0.25 vCPU and 60 MB each and 0.40ms-0.50ms latency
- You need a standalone proxy or load balancer: ztunnel only runs as Istio ambient mode's node agent

## How it is fast

ztunnel is a purpose-built L4 proxy on Tokio, hyper and rustls (with AWS-LC crypto) that carries pod traffic over HBONE, HTTP/2 CONNECT inside mTLS, without terminating or parsing the application's HTTP. One ztunnel per node replaces one Envoy per pod, it takes a compact ambient-specific config instead of full Envoy xDS, and it grows copy buffers from 1 KB to 256 KB for busy connections. Istio credits its throughput gains to rustls and AWS-LC, fewer copies, adaptive buffers, and AES-GCM over 16 KB TLS records.

## What it costs

- L7 features need a separately deployed Envoy waypoint, adding a hop for the traffic that uses them
- A per-node proxy is shared by all workloads on the node, so a ztunnel restart or overload affects every pod there

## Problems with the evidence

- These are whole-mesh comparisons in which the ztunnel path does less work: no HTTP parsing, which the arXiv report found was a large part of the sidecar's mTLS overhead
- A ztunnel serves every pod on its node and a sidecar serves one pod, so per-proxy resource figures understate the sidecar total on busy nodes and overstate it on nodes with a single meshed pod
- Istio's throughput chart is first-party, one iperf connection averaged over 3 runs, with labels only in the image, and its Istio build was a 1.26 prerelease
- Linkerd's own 2025 benchmark put Linkerd's sidecar 11.2ms ahead of Istio Ambient, while the independent report had ambient ahead of Linkerd

## Evidence

<details>
<summary>30 quotes from the sources, checked 2026-12-08</summary>

> Istio Sidecarless Ztunnel 35.9k +0.03 client: +0.23 client: +86 Ambient (node agent) server: +0.24 server: +97
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> Baseline - - - 0.22 client: 0.08 client: 152 server: 0.12 server: 71 Istio Sidecar Envoy 35.9k +0.37 client: +0.74 client: +355 server: +0.74 server: +173
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> TABLE II : Comparison of Service Mesh Models Performance (3200 RPS, 1600 connections, inter-node communication).
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> Enforcing mTLS increased latency across all tested providers, with increases of 166% for Istio, 8% for Istio Ambient, 33% for Linkerd, and 99% for Cilium.
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> we discovered that specific steps in request processing, such as HTTP parsing, which were part of the default mTLS implementation, significantly contribute to the overall performance overhead
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> Machine type n2d-highcpu-8 Kubernetes Version 1.24.6 Node CPU 8 vCPU Node Memory 8 GB OS Fedora CoreOS 36
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> Tel Aviv University Reichman University Red Hat
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> arXiv:2411.02267v1 [cs.NI] 04 Nov 2024
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> In Istio 1.24, with 1000 http requests per second containing 1 KB of payload each
>
> — [istio.io/latest/docs/ops/deployment/performance-and-scalability/](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/)

> a single sidecar proxy with 2 worker threads consumes about 0.20 vCPU and 60 MB of memory.
>
> — [istio.io/latest/docs/ops/deployment/performance-and-scalability/](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/)

> a single waypoint proxy with 2 worker threads consumes about 0.25 vCPU and 60 MB of memory
>
> — [istio.io/latest/docs/ops/deployment/performance-and-scalability/](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/)

> a single ztunnel proxy consumes about 0.06 vCPU and 12 MB of memory.
>
> — [istio.io/latest/docs/ops/deployment/performance-and-scalability/](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/)

> To run the tests, we used a bare-metal cluster of 5 M3 Large machines and Flannel as the primary CNI.
>
> — [istio.io/latest/docs/ops/deployment/performance-and-scalability/](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/)

> with a 1 KB payload at 500, 750, 1000, 1250, and 1500 requests per second using 4 client connections, 2 proxy workers and mutual TLS enabled.
>
> — [istio.io/latest/docs/ops/deployment/performance-and-scalability/](https://istio.io/latest/docs/ops/deployment/performance-and-scalability/)

> 0.63ms-0.88ms
>
> — [istio.io/latest/docs/overview/dataplane-modes/](https://istio.io/latest/docs/overview/dataplane-modes/)

> Ambient: 0.16ms-0.20ms
>
> — [istio.io/latest/docs/overview/dataplane-modes/](https://istio.io/latest/docs/overview/dataplane-modes/)

> Waypoint: 0.40ms-0.50ms
>
> — [istio.io/latest/docs/overview/dataplane-modes/](https://istio.io/latest/docs/overview/dataplane-modes/)

> Over the last 4 releases, the performance of Ztunnel has improved by 75%!
>
> — [istio.io/latest/blog/2025/ambient-performance/](https://istio.io/latest/blog/2025/ambient-performance/)

> averaging the result of 3 consecutive runs.
>
> — [istio.io/latest/blog/2025/ambient-performance/](https://istio.io/latest/blog/2025/ambient-performance/)

> The tests run on 16 core x86 machines running Linux 6.13.
>
> — [istio.io/latest/blog/2025/ambient-performance/](https://istio.io/latest/blog/2025/ambient-performance/)

> Istio: version 1.26 (prerelease), default settings
>
> — [istio.io/latest/blog/2025/ambient-performance/](https://istio.io/latest/blog/2025/ambient-performance/)

> src=https://istio.io/latest/blog/2025/ambient-performance/service-mesh-throughput.svg alt="Performance of various network security solutions."
>
> — [istio.io/latest/blog/2025/ambient-performance/](https://istio.io/latest/blog/2025/ambient-performance/)

> WireGuard and IPsec operate on individual packets (typically at most 1500 bytes, bound by the network MTU) while TLS operates on records of up to 16KB.
>
> — [istio.io/latest/blog/2025/ambient-performance/](https://istio.io/latest/blog/2025/ambient-performance/)

> Mar 6, 2025
>
> — [istio.io/latest/blog/2025/ambient-performance/](https://istio.io/latest/blog/2025/ambient-performance/)

> Linkerd continues to excel, as it is 163ms faster than sidecar-enabled Istio at the 99th percentile, and maintains a consistent 11.2ms lead over Istio Ambient.
>
> — [linkerd.io/2025/04/24/linkerd-vs-ambient-mesh-2025-benchmarks/](https://linkerd.io/2025/04/24/linkerd-vs-ambient-mesh-2025-benchmarks/)

> Explicitly out of scope for ztunnel include: * Terminating user HTTP traffic
>
> — [github.com/istio/ztunnel/blob/7deff4170384a1daa7e4cae449cb35f1991e6…](https://github.com/istio/ztunnel/blob/7deff4170384a1daa7e4cae449cb35f1991e68b5/README.md)

> To adapt to various workloads, we use dynamically sized buffers, that can grow from 1kb -> 16kb -> 256kb when enough traffic is received.
>
> — [github.com/istio/ztunnel/blob/7deff4170384a1daa7e4cae449cb35f1991e6…](https://github.com/istio/ztunnel/blob/7deff4170384a1daa7e4cae449cb35f1991e68b5/benches/README.md)

> rust-version = "1.90"
>
> — [github.com/istio/ztunnel/blob/7deff4170384a1daa7e4cae449cb35f1991e6…](https://github.com/istio/ztunnel/blob/7deff4170384a1daa7e4cae449cb35f1991e68b5/Cargo.toml)

> default = ["tls-aws-lc", "jemalloc"]
>
> — [github.com/istio/ztunnel/blob/7deff4170384a1daa7e4cae449cb35f1991e6…](https://github.com/istio/ztunnel/blob/7deff4170384a1daa7e4cae449cb35f1991e68b5/Cargo.toml)

> we found that the Go-based version didn
>
> — [istio.io/latest/blog/2023/rust-based-ztunnel/](https://istio.io/latest/blog/2023/rust-based-ztunnel/)

</details>
