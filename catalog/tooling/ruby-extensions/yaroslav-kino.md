# Kino (Ractor web server for Ruby with a Rust front-end)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust (tokio and hyper front-end) with a Ruby Rack server` · `MIT` · 🟢 active

> Rack 3 server with a tokio/hyper front-end and parallel Ractors: 1.5-1.6x Puma's throughput on a tiny Ractor-safe app, but Puma serves 4.5x more on Rails.

| | |
|---|---|
| **Beats** | Puma 8.0.2 in cluster mode (8 forked workers × 3 threads), YJIT on |
| **Claimed result** | README: ractor mode '**1.5-1.6×** ahead of a Puma fork cluster on I/O-light endpoints' and '+14%' on pure CPU. Ruby 4.0.9, req/s, Kino :ractor vs Puma cluster: /plaintext 465,055 vs 291,409; /10k 375,470 vs 251,357; /cpu (fib) 118,095 vs 103,653; /io (5 ms) 1,553 vs 4,729 (Kino :threaded 4,738; :ractor with workers 32 5,721). Rails hello-world, Kino :threaded vs Puma cluster: 7,660 vs 34,688 req/s, 96 MB vs 640 MB PSS. Puma about 3x faster on /io in default ractor mode and about 4.5x on Rails (derived from page data) |
| **Workload** | wrk (8 threads, 64 connections, 8-second windows, same host, no pinning) against a tiny Ractor-shareable Rack app (plaintext, 10 KB body, CPU-bound fib, 5 ms sleep) and a controller-only Rails hello-world app; median of 3 boots. |
| **Metric** | throughput |
| **Hardware** | AWS c8a.2xlarge (8 cores of AMD EPYC 9R45, 16 GB) |
| **OS** | Amazon Linux 2023, kernel 6.18 |
| **Toolchain** | Ruby 4.0.9 with YJIT (also a Ruby 4.1 development build); Kino 0.7.2 plus unreleased changes, Puma 8.0.2, Falcon 0.57.0, rack 3.2.7, wrk 4.2.0 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-11-23 |
| **Platforms** | Ruby 4.0+; Rack 3 apps; ractor mode needs a Ractor-shareable app |
| **Install** | bundle add kino (then kino with a Puma-style kino.rb config) |
| **Links** | [repository](https://github.com/yaroslav/kino) · [documentation](https://rubydoc.info/gems/kino) · [benchmark](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/README.md) |

## Verdict

On the README's synthetic Rack app the headline holds: in ractor mode Kino serves 465,055 vs 291,409 req/s on /plaintext and 375,470 vs 251,357 on /10k (1.5-1.6x) and 118,095 vs 103,653 on CPU-bound fib (+14%). But the same table shows default ractor mode at about a third of Puma's throughput on a 5 ms I/O endpoint (1,553 vs 4,729 req/s), recovered only with a non-default workers 32, and on a Rails hello-world app, which can't yet run in ractor mode, Puma serves about 4.5x Kino's throughput (34,688 vs 7,660 req/s). The speed advantage applies to Ractor-shareable apps; for Rails today the win is memory, not speed. The README says all of this itself.

**Why tier A:** First-party, but the methodology names the instance type and CPU, OS and kernel, Ruby, Puma, Falcon and wrk versions and the exact commands, takes the median of 3 boots, and the bench scripts are in the repository.

## Use it when

- Small Ractor-shareable Rack services (APIs, proxies) where throughput per process and memory both matter
- You want native HTTP/2 without an nginx hop in front of Ruby

## Skip it when

- Rails apps today: in threaded mode Puma's cluster served about 4.5x the requests
- I/O-bound endpoints on default settings, where ractor mode served about a third of Puma's requests

## How it is fast

A Rust tokio and hyper front-end owns sockets, HTTP parsing and HTTP/2, and hands requests to Ruby Ractors that run the app in parallel inside one process, so a Ractor-shareable app uses every core without forking a worker per core. Apps that aren't Ractor-safe (Rails today) run in a threaded mode under the GVL, which caps throughput at about one core.

## What it costs

- Ruby 4.0+ only, and ractor mode requires the app to be Ractor-shareable
- Much lower memory than a forked cluster (about 6.7x on Rails, 7x on the tiny app)

## Problems with the evidence

- Throughput wins are on a deliberately tiny synthetic Rack app, not real application code
- wrk ran on the same 8-core host with no CPU pinning
- Ractor-mode Rails is not benchmarked; the Rails row is threaded mode

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> On a real 8-core server, Kino's ractor mode is **1.5-1.6×**   ahead of a Puma fork cluster on I/O-light endpoints
>
> — [github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b4…](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/README.md)

> Ractor mode also wins on pure CPU, **+14%**.
>
> — [github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b4…](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/README.md)

> | /plaintext  |      465,055 | **525,155** |         245,612 |        394,053 |        291,409 |
>
> — [github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b4…](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/README.md)

> | /10k        |      375,470 | **409,085** |         203,154 |        285,270 |        251,357 |
>
> — [github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b4…](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/README.md)

> | /cpu (fib)  |  **118,095**¹| 111,751 |          83,713 |         20,187 |        103,653 |
>
> — [github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b4…](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/README.md)

> | /io (5 ms)  |        1,553 |   1,566 |       **5,721** |          4,738 |          4,729 |
>
> — [github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b4…](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/README.md)

> | Kino :threaded (one process) |  7,660 |    **96 MB** | | Puma cluster (8 workers)     | 34,688 |       640 MB |
>
> — [github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b4…](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/README.md)

> The honest trade-off: Puma's fork cluster uses all 8 cores, so it serves ~4.5× the throughput—at ~6.7× the memory.
>
> — [github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b4…](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/README.md)

> `workers 32` is **+21% over the cluster on /io
>
> — [github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b4…](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/README.md)

> Ruby 4.0.9 with YJIT (re-measured 2026-11), every server at 8 workers:
>
> — [github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b4…](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/README.md)

> - Hardware: AWS **c8a.2xlarge**—8 cores of AMD EPYC 9R45 (one thread   per core), 16 GB RAM, Amazon Linux 2023, kernel 6.18.
>
> — [github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b4…](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/doc/benchmarks.md)

> Puma 8.0.2, Falcon 0.57.0, rack 3.2.7, wrk 4.2.0
>
> — [github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b4…](https://github.com/yaroslav/kino/blob/9fd1aff117658467505763e6ca7b84afb17b403d/doc/benchmarks.md)

</details>
