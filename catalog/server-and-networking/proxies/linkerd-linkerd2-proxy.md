# linkerd2-proxy (Linkerd's sidecar proxy)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Linkerd's Rust sidecar proxy; adds a fraction of the latency, CPU and memory of Istio's Envoy sidecar, though sidecarless Istio Ambient beat it in an independent test.

| | |
|---|---|
| **Beats** | Envoy as Istio's sidecar proxy: Istio 1.12.0 (minimal profile) in Linkerd's 2021 benchmark, Istio sidecar mode in the 2024 Tel Aviv University / Red Hat report and Linkerd's 2025 run; Istio Ambient (ztunnel, also in Rust) in the last two |
| **Claimed result** | Independent report (arXiv 2411.02267, Table II: mTLS enforced, 3200 RPS, 1600 connections, inter-node), added over the no-mesh baseline (p99 0.22 s): Linkerd +0.08 s p99, CPU +0.22 client / +0.15 server cores, memory +53 / +55 MiB; Istio sidecar (Envoy) +0.37 s, +0.74 / +0.74 cores, +355 / +173 MiB; Istio Ambient (ztunnel) +0.03 s, +0.23 / +0.24 cores, +86 / +97 MiB. Istio's sidecar added 4.6x Linkerd's p99 latency, 3.4x its client CPU and 6.7x its client memory (derived from page data). The report's summary: latency increases of 166% for Istio, 8% for Istio Ambient and 33% for Linkerd. Linkerd 2.11.1 vs Istio 1.12.0 at 2,000 RPS (Linkerd, 2021): added median latency 6ms vs 17ms, added max 42ms vs 350ms; per-proxy max memory 26.3mb vs 156.2mb and max CPU time 36ms vs 67ms. Linkerd's 2025 run: 163ms faster than sidecar Istio at p99 and 11.2ms ahead of Istio Ambient at 2000 RPS |
| **Workload** | A service mesh with mutual TLS enforced between a client and a server workload on Kubernetes, measured from the load generator. arXiv report: Fortio at a constant 320, 3,200 or 12,800 RPS (2 RPS per connection) for 5 minutes against a Go net/http server that waits 200 ms before replying, on OpenShift on GCP; CPU and memory of the proxies from Prometheus. Linkerd 2021: Kinvolk's harness driving the emojivoto gRPC/HTTP app at 20, 200 and 2,000 RPS for 10 minutes per run on bare metal. Linkerd 2025: wrk2 against emojivoto at 20, 200 and 2,000 RPS with 100 connections on GKE. |
| **Metric** | latency |
| **Hardware** | arXiv report: GCP n2d-highcpu-8 nodes (8 vCPU, 8 GB). Linkerd 2021: Equinix Metal s3.xlarge.x86 nodes (Intel Xeon 4214, 24 cores @ 2.2GHz, 192GB), 6 workers plus a load-generator node. Linkerd 2025: 3 GKE e2-standard-8 nodes. |
| **OS** | arXiv report: Fedora CoreOS 36, Kubernetes 1.24.6 (OpenShift), CRI-O 1.24.3. Linkerd 2021: Lokomotive Kubernetes 1.21.4. |
| **Toolchain** | linkerd2-proxy as shipped in each Linkerd release (Linkerd 2.11.1 in 2021; the arXiv report's mesh versions are not stated, and its scripts point to Linkerd 2.15 docs); the proxy repository now pins Rust 1.90.0 and links jemalloc |
| **Measured** | 2024-11 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux containers on Kubernetes (it may also work on other Unix-like systems) |
| **Install** | Not a library and not published to crates.io: it ships as Linkerd's data plane (linkerd install, or the Helm charts), injected into pods as a sidecar |
| **Links** | [repository](https://github.com/linkerd/linkerd2-proxy) · [documentation](https://linkerd.io/docs/reference/architecture/) · [benchmark](https://arxiv.org/html/2411.02267v1) |

## Verdict

Every published comparison has Linkerd's Rust sidecar adding less latency, CPU and memory than Istio's Envoy sidecar. In the independent 2024 report Istio's sidecar added 4.6x the p99 latency, 3.4x the client-side CPU and 6.7x the client-side memory (derived from page data); Linkerd's own 2021 and 2025 runs agree. The win is over Envoy-sidecar Istio only: Istio's sidecarless Ambient mode added less latency and less memory than Linkerd in the independent report, and these are whole-mesh comparisons, not proxy against proxy.

**Why tier B:** The 2024 report is by Tel Aviv University, Reichman University and Red Hat researchers, independent of Linkerd, with its scripts published and the node type stated, though not the mesh versions. Linkerd's 2021 and 2025 benchmarks are first-party, and Kinvolk's 2019 run was commissioned by Linkerd.

## Use it when

- You want a sidecar service mesh with mTLS and want the per-pod proxy cost low: every comparison against Istio's Envoy sidecar favors it on latency and memory
- You run many meshed pods, where a sidecar adding 53-63 MiB instead of Envoy's 169-355 MiB adds up across the cluster (derived from page data)

## Skip it when

- You are comparing against Istio Ambient: in the independent report ztunnel added 0.03 s p99 to Linkerd's 0.08 s and less memory, while Linkerd's own 2025 run put Linkerd 11.2ms ahead
- You need a standalone proxy or load balancer: linkerd2-proxy only runs as Linkerd's data plane and has no configuration file of its own
- You depend on Envoy's filter ecosystem (Wasm, ext_authz, Lua), which the micro-proxy does not offer

## How it is fast

linkerd2-proxy is a purpose-built sidecar on Tokio, hyper and tower that does only what a mesh sidecar needs (mTLS, HTTP/1, HTTP/2 and TCP proxying, latency-aware load balancing, metrics), configured by Linkerd's control plane rather than through a general-purpose configuration API like Envoy's. Less per-request work and no general filter chain mean less CPU and a smaller memory footprint per pod; Linkerd's own write-up credits the proxy for most of the gap.

## What it costs

- Fewer features than Envoy: no general filter chain, Wasm or Lua extensions
- Still a sidecar: one proxy per pod, so memory scales with pod count, which sidecarless designs avoid
- Tied to Linkerd's control plane and release cycle

## Problems with the evidence

- These are whole-mesh comparisons: control planes, default features (Istio parses HTTP for its mTLS path, per the report), metrics and configuration all differ, not just the proxy
- The arXiv report does not state the Istio or Linkerd versions, and its 200 ms server delay at 1,600 connections puts the absolute numbers in seconds; only the deltas over the baseline compare
- Linkerd's 2021 summary mixes added and absolute latency in places ("8ms vs 26ms median" pairs Linkerd's added 8ms with Istio's absolute 26ms; Istio added 20ms)
- Kinvolk's 2019 benchmark was commissioned by Linkerd, and in its 600 RPS run Linkerd's data plane used 15% more CPU than Istio's (Istio could not sustain the rate)
- Linkerd's 2025 benchmark is by a Linkerd Ambassador with the numbers mostly in charts, and Linkerd 2.11.1 used more proxy memory than 2.11.0 after the move to jemalloc (26mb vs 17mb), so footprints shift between releases

## Evidence

<details>
<summary>32 quotes from the sources, checked 2026-12-08</summary>

> Baseline - - - 0.22 client: 0.08 client: 152 server: 0.12 server: 71 Istio Sidecar Envoy 35.9k +0.37 client: +0.74 client: +355 server: +0.74 server: +173
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> Istio Sidecarless Ztunnel 35.9k +0.03 client: +0.23 client: +86 Ambient (node agent) server: +0.24 server: +97
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> Linkerd Sidecar Linkerd2 10.6k +0.08 client: +0.22 client: +53 -proxy server: +0.15 server: +55
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> TABLE II : Comparison of Service Mesh Models Performance (3200 RPS, 1600 connections, inter-node communication).
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> Linkerd Sidecar Linkerd2 10.6k + 0.09 +0.09 client: + 0.29 +0.29 client: + 62 +62 -proxy server: + 0.22 +0.22 server: + 63 +63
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

> To simulate server processing time, we added a 200ms delay before returning responses.
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> In terms of latency, Linkerd performed moderately. It lagged behind Istio Ambient across all load levels, and behind Cilium at 12,800 RPS
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> Tel Aviv University Reichman University Red Hat
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> arXiv:2411.02267v1 [cs.NI] 04 Nov 2024
>
> — [arxiv.org/html/2411.02267v1](https://arxiv.org/html/2411.02267v1)

> [linkerd](https://linkerd.io/2.15/getting-started/#step-1-install-the-cli)
>
> — [github.com/flikhamud45/sm-performance/blob/c07021d11b7f1c3cfda7adf4…](https://github.com/flikhamud45/sm-performance/blob/c07021d11b7f1c3cfda7adf49819aacc3e4e8bda/README.md)

> Linkerd 2.11.1 (with its default installation) and Istio 1.12.0 (with its
>
> — [linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/](https://linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/)

> s3.xlarge.x86 configuration (Intel Xeon 4214 with 24 physical cores @ 2.2GHz and 192GB of RAM)
>
> — [linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/](https://linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/)

> Winner : Linkerd (6ms vs 17ms median; 42ms vs 350ms max)
>
> — [linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/](https://linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/)

> the maximum memory consumed by a Linkerd proxy was, on average, 26.3mb
>
> — [linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/](https://linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/)

> Envoy proxies was 156.2mb—a factor of 6.
>
> — [linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/](https://linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/)

> Winner: Linkerd (26mb vs 156mb memory; 36ms vs 67ms CPU).
>
> — [linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/](https://linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/)

> median latency was 14ms, 8ms over the baseline of 6ms.
>
> — [linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/](https://linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/)

> median latency, by contrast, was 26ms, over twice the additional latency of Linkerd.
>
> — [linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/](https://linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/)

> William Morgan Nov 29, 2021
>
> — [linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/](https://linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/)

> repeating these benchmarks with 2.11.0 (one point release earlier) shows an average data plane memory footprint of 17mb, a difference of 9mb!
>
> — [linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/](https://linkerd.io/2021/11/29/linkerd-vs-istio-benchmarks-2021/)

> Linkerd continues to excel, as it is 163ms faster than sidecar-enabled Istio at the 99th percentile, and maintains a consistent 11.2ms lead over Istio Ambient.
>
> — [linkerd.io/2025/04/24/linkerd-vs-ambient-mesh-2025-benchmarks/](https://linkerd.io/2025/04/24/linkerd-vs-ambient-mesh-2025-benchmarks/)

> Dominik Táskai, Linkerd Ambassador Apr 24, 2025
>
> — [linkerd.io/2025/04/24/linkerd-vs-ambient-mesh-2025-benchmarks/](https://linkerd.io/2025/04/24/linkerd-vs-ambient-mesh-2025-benchmarks/)

> Our test harness consisted of a GKE cluster in the nearest geographical region, running 3 nodes of e2-standard-8 .
>
> — [linkerd.io/2025/04/24/linkerd-vs-ambient-mesh-2025-benchmarks/](https://linkerd.io/2025/04/24/linkerd-vs-ambient-mesh-2025-benchmarks/)

> Tests were executed at 20, 200, and 2000 RPS with 100 connections.
>
> — [linkerd.io/2025/04/24/linkerd-vs-ambient-mesh-2025-benchmarks/](https://linkerd.io/2025/04/24/linkerd-vs-ambient-mesh-2025-benchmarks/)

> we asked the kind folks at Kinvolk to perform an independent benchmark.
>
> — [linkerd.io/2019/05/18/linkerd-benchmarks/](https://linkerd.io/2019/05/18/linkerd-benchmarks/)

> data plane at 600RPS condition consumed 15% more CPU than
>
> — [linkerd.io/2019/05/18/linkerd-benchmarks/](https://linkerd.io/2019/05/18/linkerd-benchmarks/)

> channel = "1.90.0"
>
> — [github.com/linkerd/linkerd2-proxy/blob/c738018a9118d57f25f4d11136fa…](https://github.com/linkerd/linkerd2-proxy/blob/c738018a9118d57f25f4d11136fabc63c3c58a4b/rust-toolchain.toml)

> static GLOBAL: tikv_jemallocator::Jemalloc = tikv_jemallocator::Jemalloc;
>
> — [github.com/linkerd/linkerd2-proxy/blob/c738018a9118d57f25f4d11136fa…](https://github.com/linkerd/linkerd2-proxy/blob/c738018a9118d57f25f4d11136fabc63c3c58a4b/linkerd2-proxy/src/main.rs)

> This proxy is primarily intended to run on Linux in containerized environments like [Kubernetes][k8s], though it may also work on other Unix-like systems (like macOS).
>
> — [github.com/linkerd/linkerd2-proxy/blob/c738018a9118d57f25f4d11136fa…](https://github.com/linkerd/linkerd2-proxy/blob/c738018a9118d57f25f4d11136fabc63c3c58a4b/README.md)

</details>
