# meow-rs (Rust implementation of the mihomo / Clash Meta proxy kernel)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Proxies, load balancers and web servers](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust rewrite of the mihomo (Clash Meta) proxy kernel; 7x smaller binary and 3x less RSS than Go mihomo, better tail latency and DNS QPS, throughput at parity or 11% behind.

| | |
|---|---|
| **Beats** | mihomo (Clash Meta) v1.19.31, the Go proxy kernel it reimplements, with the same direct-mode config |
| **Claimed result** | README snapshot, mihomo (Go) v1.19.31 vs meow-rs v0.21.2: binary 54.0 MB vs 7.8 MB (−86%); RSS idle 31.3 MB vs 9.7 MB (−69%); RSS under load 42.4 MB vs 12.2 MB (−71%); TCP 64 MB×1 14.40 vs 14.91 Gbps (+4%), 1 MB×10 17.19 vs 16.76 Gbps (−2%), 4 KB×10000 1.25 vs 1.24 Gbps (−1%); latency p50 217 vs 199 µs, p99 415 vs 293 µs; connections/sec 588 vs 724 (+23%); DNS QPS 21,491 vs 30,795 (+43%). Follow-up (meow 0.22.0, corrected harness, median of three 60-round trials, Gbps meow vs mihomo): 4 KiB × 10,000 0.782 vs 0.671 (+16.4%); 1 MiB × 10 11.451 vs 11.361 (+0.8%); 64 MiB × 1 14.033 vs 15.778 (−11.1%). |
| **Workload** | Both proxies on loopback in direct mode with a mixed SOCKS/HTTP listener: bulk echo transfers (one 64 MB stream, ten 1 MB streams, 10,000 sequential 4 KB round trips), connect-plus-1-byte echo latency, connections per second at concurrency 64 for 10 s, and fake-IP DNS queries with a 50% cache hit rate |
| **Metric** | binary size, RSS, throughput (Gbps), latency percentiles, connections/s, DNS queries/s |
| **Hardware** | Apple M4 Pro (README snapshot); Apple M4, shared machine (throughput follow-up) |
| **OS** | macOS 27.0.1 (README); macOS 27.0 (follow-up) |
| **Toolchain** | Release build of meow-rs 0.21.2 at 095912e7 (README); Rust 1.98.1, meow 0.22.0 at 3c27aca, mihomo built with Go 1.26.8 (follow-up) |
| **Last commit** | 2026-12-10 |
| **Platforms** | macOS, Linux and Windows (TUN via Wintun) |
| **Install** | brew install meow |
| **Links** | [repository](https://github.com/meow-rs/meow-rs) · [documentation](https://github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99ac1b9f/docs/benchmarks/index.md) · [benchmark](https://github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99ac1b9f/README.md) |

## Verdict

The footprint claims hold in the README snapshot: a 7.8 MB stripped binary against 54.0 MB, 9.7 MB idle RSS against 31.3 MB, and better tail latency, connection rate and DNS QPS (+43%). Throughput is parity at best: the README already shows 1 MB and 4 KB transfers 1-2% behind, and the authors' later repeated, interleaved run with a corrected harness found the 64 MiB transfer 11.1% slower than mihomo (14.033 vs 15.778 Gbps), reversing the README's +4%, while the 4 KiB case came out 16.4% ahead.

**Why tier A:** First-party, but bench.sh and the meow-bench crate are public and download the stated mihomo release, the host (Apple M4 Pro / Apple M4, macOS 27), the meow and mihomo versions and commits, and for the follow-up Rust 1.98.1 and Go 1.26.8 are stated, with raw per-sample JSON committed.

## Use it when

- You run a Clash/mihomo configuration on memory- or flash-constrained routers and small devices
- Your traffic is many short connections or DNS lookups, where the p95/p99 latency and QPS gains show up

## Skip it when

- You need maximum single-stream bulk throughput, where the latest repeated run had mihomo about 11% ahead
- You depend on mihomo protocols or features meow-rs has not reimplemented yet

## How it is fast

No garbage-collected Go runtime, so idle and loaded RSS are a third of mihomo's and the stripped binary is about a seventh; a Tokio relay and a compiled rule engine cut per-connection latency and DNS handling time, while bulk copying through loopback is bound by the same kernel socket path in both.

## What it costs

- A younger reimplementation: config compatibility with mihomo is the goal, but edge cases and protocol coverage can lag upstream

## Problems with the evidence

- The README table is a single three-run median snapshot from meow-rs 0.21.2; the current release is 0.30
- The authors note the p99 latency spread exceeded their 10% acceptance band in that sample
- Loopback tests measure per-proxy CPU overhead, not real network throughput
- The follow-up ran on a different, shared Mac (M4, not M4 Pro), so its numbers are not directly comparable with the README's

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Side-by-side against upstream Go mihomo v1.19.31 on the same host (Apple M4 Pro arm64, macOS 27.0.1, loopback `127.0.0.1`).
>
> — [github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99a…](https://github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99ac1b9f/README.md)

> | Binary size (stripped) | 54.0 MB | **7.8 MB** | **−86%** | | RSS idle | 31.3 MB | **9.7 MB** | **−69%** | | RSS under load (peak) | 42.4 MB | **12.2 MB** | **−71%** | | TCP throughput, 64 MB×1 | 14.40 Gbps | **14.91 Gbps** | **+4%** | | TCP throughput, 1 MB×10 | 17.19 Gbps | 16.76 Gbps | −2% | | TCP throughput, 4 KB×10000 | 1.25 Gbps | 1.24 Gbps | −1% | | Latency p50 (connect + 1 B echo) | 217 µ…
>
> — [github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99a…](https://github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99ac1b9f/README.md)

> | Latency p99 | 415 µs | **293 µs** | **−29%** | | Connections/sec (10 s, concurrency 64) | 588 /s | **724 /s** | **+23%** | | DNS QPS (50% cache hit) | 21,491 | **30,795** | **+43%** |
>
> — [github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99a…](https://github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99ac1b9f/README.md)

> the p99 latency spread was higher than the 10% acceptance band in this sample
>
> — [github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99a…](https://github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99ac1b9f/README.md)

> | 4 KiB × 10,000 | 0.782 | 0.671 | +16.4% | | 1 MiB × 10 | 11.451 | 11.361 | +0.8% | | 64 MiB × 1 | 14.033 | 15.778 | −11.1% |
>
> — [github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99a…](https://github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99ac1b9f/docs/benchmarks/tcp-throughput-746.md)

> Apple M4, macOS 27.0, Rust 1.98.1; meow 0.22.0 application source `3c27aca`; mihomo v1.19.31 darwin arm64, Go 1.26.8.
>
> — [github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99a…](https://github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99ac1b9f/docs/benchmarks/tcp-throughput-746.md)

> The final comparison consists of three complete 60-round trials using the corrected harness
>
> — [github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99a…](https://github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99ac1b9f/docs/benchmarks/tcp-throughput-746.md)

> The 64 MiB workload remains slower
>
> — [github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99a…](https://github.com/meow-rs/meow-rs/blob/c593642c7e286a2a027750bc1510150b99ac1b9f/docs/benchmarks/tcp-throughput-746.md)

</details>
