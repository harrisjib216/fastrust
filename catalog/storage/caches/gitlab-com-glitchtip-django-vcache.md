# django-vcache (Django cache backend for Valkey/Redis with a Rust I/O driver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [In-memory caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PyO3, tokio) with a Python Django backend` · `MIT` · 🟢 active

> An async-native Django cache backend for Valkey that is 7x-17x faster than Django's RedisCache in async ASGI apps under heavy concurrency, but only about 1.2x faster for synchronous calls.

| | |
|---|---|
| **Beats** | Django's built-in RedisCache backend (redis-py with hiredis) |
| **Claimed result** | README: '13x faster' and 1,921 vs 111 requests/s ('17x faster'); docs: 3,100 vs 464 requests/s; async 8.6 vs 1,496 µs/op, sync ~1,190 vs ~1,455 µs/op |
| **Workload** | Django ASGI app on granian + uvloop where each request does 6 cache operations (get, get_many, set, compressed set, incr, compressed get) against Valkey with simulated network latency; plus per-operation microbenchmarks |
| **Metric** | requests/s and latency under load; wall and CPU µs per cache operation |
| **Hardware** | Docker containers limited to 2 CPUs (compose.bench.yml); CPU not stated |
| **OS** | Linux (Docker) |
| **Toolchain** | Python 3.14, uvloop, granian; django-vcache 3.0.0 for docs/benchmarks.md |
| **Last commit** | 2026-12-09 |
| **Platforms** | CPython wheels (Python 3.14 ready) |
| **Install** | pip install django-vcache |
| **Links** | [repository](https://gitlab.com/glitchtip/django-vcache) · [documentation](https://gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac4737083bbfb2615b/README.md) · [benchmark](https://gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac4737083bbfb2615b/docs/benchmarks.md) |

## Verdict

The README gives three different multiples for the same comparison: '13x faster' in the feature list, '17x faster' in its own table (1,921 vs 111 requests/s, granian, 300 connections, 30 s, 2 ms RTT), and docs/benchmarks.md reports 3,100 vs 464 requests/s with 4 workers, 45 s and ~1 ms RTT, about 6.7x (derived from page data), with 990 errors for RedisCache. The gap is about async use: Django's RedisCache runs async methods through sync_to_async thread hops, so the concurrent async path is 8.6 vs 1,496 µs/op, while synchronous calls are ~1,190 vs ~1,455 µs/op, only about 1.2x (derived from page data). The design advantage (one multiplexed connection, native async, plateauing memory) is real and reproducible with the committed Docker harness, but 13x-17x applies only to async ASGI apps under heavy concurrency, and the headline number depends on the run.

**Why tier C:** First-party; public Docker harness with tc netem latency and 2-CPU container limits, Python 3.14 and versions stated, but the CPU is not named and the README and docs disagree on the multiple.

## Use it when

- Async Django (ASGI) apps that hit the cache many times per request under high concurrency
- You want to avoid pickle deserialization and connection-pool growth

## Skip it when

- Synchronous WSGI Django, where the measured gain is about 1.2x
- You need pickle-compatible cached values shared with other Django backends

## How it is fast

All operations multiplex over one TCP connection from a Rust driver, and completions reach Python through a per-event-loop pipe so the Rust side never takes the GIL; Django's RedisCache instead hops to a thread per async call and opens thousands of connections.

## What it costs

- msgpack serialization instead of pickle limits which Python objects can be cached
- Opinionated defaults (single multiplexed connection, automatic zstd compression)

## Problems with the evidence

- README and docs give different multiples (13x, 17x, about 6.7x) for runs with different settings
- CPU not named; container CPU limits apply

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> 13x faster than Django's built-in RedisCache under concurrent ASGI load.
>
> — [gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac47…](https://gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac4737083bbfb2615b/README.md)

> Measured on Python 3.14 with granian ASGI server, 300 concurrent connections, 30 seconds, 2ms network RTT.
>
> — [gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac47…](https://gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac4737083bbfb2615b/README.md)

> | **Requests/sec** | 1,921 | 111 | **17x faster** |
>
> — [gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac47…](https://gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac4737083bbfb2615b/README.md)

> granian + uvloop, 4 workers, 300 concurrent connections, 45s sustained.
>
> — [gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac47…](https://gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac4737083bbfb2615b/docs/benchmarks.md)

> | **Requests/sec** | **3,100** | 1,643 | 464 |
>
> — [gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac47…](https://gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac4737083bbfb2615b/docs/benchmarks.md)

> | **Concurrent async wall µs/op** | **8.6** | 1,496 | | **Sync wall µs/op** | **~1,190** | ~1,455 |
>
> — [gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac47…](https://gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac4737083bbfb2615b/docs/benchmarks.md)

> | **Errors** | 0 | 0 | 990 |
>
> — [gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac47…](https://gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac4737083bbfb2615b/docs/benchmarks.md)

> Django's built-in backend runs its async methods through `sync_to_async` thread hops, which collapses under async concurrency.
>
> — [gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac47…](https://gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac4737083bbfb2615b/docs/benchmarks.md)

> Measured with django-vcache 3.0.0 on Python 3.14 + uvloop, inside Docker, with ~1ms simulated one-way network latency to Valkey via `tc netem`
>
> — [gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac47…](https://gitlab.com/glitchtip/django-vcache/-/raw/f7d56d72d01ee6037d4b5bac4737083bbfb2615b/docs/benchmarks.md)

</details>
