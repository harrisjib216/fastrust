# Proxies, load balancers and web servers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md)</sub>

**The default:** NGINX or HAProxy (Envoy for service-mesh sidecars).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**linkerd2-proxy (Linkerd's sidecar proxy)**](linkerd-linkerd2-proxy.md) | Linkerd's Rust sidecar proxy; adds a fraction of the latency, CPU and memory of Istio's Envoy sidecar, though sidecarless Istio Ambient beat it in an independent test. | B | ✅ Holds up |
| [**ztunnel (Istio ambient mode's node proxy)**](istio-ztunnel.md) | Istio's Rust per-node mTLS proxy; ambient mode added a twelfth of the Envoy sidecars' p99 latency in an independent test, but it only handles L4. | B | ✅ Holds up |
| [**Lorica (Pingora-based reverse proxy, layer-4 streams)**](rwx-g-lorica.md) | A dashboard-driven reverse proxy on Cloudflare's Pingora whose new TCP/UDP stream proxying measures at parity with nginx's stream module, within 3% on throughput and with less memory per UDP session. | C | ✅ Holds up |
| [**MediaFlow Proxy Light (Rust rewrite of the MediaFlow streaming proxy)**](mhdzumair-mediaflow-proxy-light.md) | Rust drop-in for the Python MediaFlow streaming proxy; 1.3-4x the throughput at a seventh of the memory in its author's nginx-upstream benchmark. | C | ✅ Holds up |
| [**rws (rust-web-server: static files, reverse proxy, automatic HTTPS)**](bohdaq-rust-web-server.md) | Single-binary Rust web server and reverse proxy that served 2.6x to 5.2x Caddy's requests per second in its own CI benchmark, roughly matching nginx. | C | ✅ Holds up |
| [**Ferron 3 (web server and reverse proxy)**](ferronweb-ferron.md) | Rust web server whose own benchmarks show 1.5x NGINX on tiny files and cached pages, while its chart data has NGINX 1.8x faster as a reverse proxy. | A | 🟡 Holds up in part |
| [**meow-rs (Rust implementation of the mihomo / Clash Meta proxy kernel)**](meow-rs-meow-rs.md) | Rust rewrite of the mihomo (Clash Meta) proxy kernel; 7x smaller binary and 3x less RSS than Go mihomo, better tail latency and DNS QPS, throughput at parity or 11% behind. | A | 🟡 Holds up in part |
| [**Pingora (Cloudflare's proxy framework)**](cloudflare-pingora.md) | Cloudflare's Rust proxy framework; cut CPU 70% vs its NGINX/Lua service, but a third-party one-core test puts it at 0.62x stock NGINX on plain HTTP/1.1. | A | 🟡 Holds up in part |
| [**Aralez (Pingora-based reverse proxy)**](sadoyan-aralez.md) | Pingora-based Rust reverse proxy whose README chart beats NGINX, while its own fuller benchmark has NGINX ahead 1.7-1.9x until NGINX starts failing. | C | 🟡 Holds up in part |
| [**binserve (static web server)**](mufeedvh-binserve.md) | Rust static web server that tied tuned NGINX and beat untuned NGINX 1.7x in its author's 2022 laptop wrk run. | C | 🟡 Holds up in part |
| [**Cblt (static file server and reverse proxy, against Nginx)**](evgenyigumnov-cblt.md) | Tokio web server whose '10x faster than Nginx' is one ApacheBench run in Docker on Windows; on a 5 MB file it ties Nginx. | C | 🟡 Holds up in part |
| [**Condure (Pushpin's connection manager)**](fanout-condure.md) | Rust connection manager that replaced Mongrel2 in Pushpin and cut production CPU use by a reported 90%; now archived and merged into Pushpin. | C | 🟡 Holds up in part |
| [**Rivet Guard (gateway, against Traefik)**](rivet-gg-rivet-guard.md) | Rivet's Rust gateway that replaced Traefik; its 2,000x is how fast new routes go live, gained by lazy lookups instead of config polling. | C | 🟡 Holds up in part |
| [**tokio-splice (splice(2) bidirectional copy)**](hanaasagi-tokio-splice.md) | Linux splice(2)-based replacement for tokio::io::copy_bidirectional that pushed 2.0 GB/s vs 1.2 GB/s through a test proxy, now superseded by tokio-splice2. | C | 🟡 Holds up in part |
| [**Arc Gateway (io_uring reverse proxy)**](shuakami-arc.md) | io_uring thread-per-core reverse proxy claiming 2-2.3x NGINX's throughput, from one 2-vCPU WSL2 run with no published raw data. | D | 🟡 Holds up in part |
| [**rpxy (HTTP reverse proxy)**](junkurihara-rust-rpxy.md) | Rust HTTP reverse proxy whose "30-60% faster than NGINX" claim was withdrawn by its author in 2026 as an artifact of Docker Desktop on macOS. | C | ❌ Doesn't hold up |
