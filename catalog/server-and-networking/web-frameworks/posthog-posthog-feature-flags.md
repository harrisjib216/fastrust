# PostHog feature-flags service (Rust rewrite of the Django flag endpoints)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (axum, Tokio)` · `MIT` · 🟢 active

> PostHog's feature-flag endpoints moved from Django to Rust: p99 latency 10.6x lower for evaluation and p50 10x lower for local-evaluation polling, on far fewer pods.

| | |
|---|---|
| **Beats** | PostHog's previous Django (Python) implementation of the /flags and local-evaluation endpoints, behind PgBouncer |
| **Claimed result** | Flag evaluation (Oct 2025): p99 904ms → 85.4ms (10.6x faster), p95 381ms → 42.9ms (8.9x), p90 160ms → 31.2ms (5.1x), p50 21.7ms → 11.8ms (1.8x faster); ~300 pods vs ~90 pods for ~500k req/min (68% lower compute cost); pre-rewrite benchmark axum ~32k vs Django ~1.5k requests per second (21x). Local evaluation endpoint (May 2026): p50 40 ms → 4 ms (10x faster), p95 95 ms → 20 ms (4.7x faster), p99 170 ms → 37 ms (4.6x faster); 60 cores and 270 gb of RAM down to 2.5 cores and about 5 gb (24x CPU, 56x memory) |
| **Workload** | PostHog's production feature-flag traffic: /flags evaluation requests (~500k per minute) and server-side SDK polling of /flags/definitions (about 282 requests per second in the US region), measured at the Envoy layer |
| **Metric** | latency (p50-p99), CPU and memory requests |
| **Hardware** | Kubernetes pods (Django: 2 CPU / 9 GB requests per pod; Rust: 500m CPU / under 1 GB) |
| **OS** | Linux |
| **Toolchain** | axum (Rust) vs Django (Python); versions not stated |
| **Measured** | 2026-05 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux containers (part of the self-hostable PostHog stack) |
| **Install** | Built from rust/feature-flags in the PostHog monorepo; not a reusable library |
| **Links** | [repository](https://github.com/PostHog/posthog) · [documentation](https://posthog.com/docs/feature-flags) · [benchmark](https://posthog.com/blog/local-flag-evals-rust) |

## Verdict

Two production migrations, measured on the same metrics before and after: flag evaluation p99 fell from 904 ms to 85.4 ms (p50 21.7 to 11.8 ms) with about 70% fewer pods, and the local-evaluation endpoint, which only reads cached JSON from Redis, went from 40 ms to 4 ms at p50 while CPU and memory requests fell 24x and 56x. The first rewrite also moved flag evaluation out of SQL and dropped PgBouncer, so its tail-latency gain is partly architectural; the second is a cleaner like-for-like.

**Why tier C:** First-party production numbers from PostHog's blog (Envoy-layer latency, pod counts and requests); the service code is open source, but there is no reproducible benchmark, and the quoted axum-vs-Django 32k vs 1.5k rps microbenchmark is not published.

## Use it when

- As a reference for moving a hot, simple read path (cache lookup, auth, JSON) out of a Django monolith into a small Rust service

## Skip it when

- You want a feature-flag library: this is a service inside PostHog's monorepo, not a published crate
- Your Python endpoint is dominated by database time; PostHog's evaluation gains came partly from moving work out of SQL

## How it is fast

An async axum service with in-process connection pools and app-level caching replaces Django workers behind PgBouncer. For evaluation, PostHog also moved flag-condition matching from SQL into application code and cached cohorts; the local-evaluation endpoint is a Redis read plus auth and a JSON response, where per-request Python overhead was most of the cost.

## What it costs

- Two services to keep byte-compatible while traffic migrates (PostHog read Django's stored ETag from Redis to avoid re-serialization mismatches)

## Problems with the evidence

- Production dashboards from one company; traffic and pod sizing differ between before and after
- The evaluation rewrite also changed architecture (evaluation moved out of SQL, PgBouncer removed, cohort caching)
- The 21x axum-vs-Django microbenchmark is quoted without code or setup

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-09</summary>

> p99 latency: 904ms → 85.4ms (10.6x faster, 90.5% reduction) p95 latency: 381ms → 42.9ms (8.9x faster, 88.7% reduction) p90 latency: 160ms → 31.2ms (5.1x faster, 80.5% reduction) p50 latency: 21.7ms → 11.8ms (1.8x faster, 45.6% reduction)
>
> — [posthog.com/blog/even-faster-more-reliable-flags](https://posthog.com/blog/even-faster-more-reliable-flags)

> Rust's axum framework was achieving ~32k requests per second compared to Django's ~1.5k-a 21x throughput improvement
>
> — [posthog.com/blog/even-faster-more-reliable-flags](https://posthog.com/blog/even-faster-more-reliable-flags)

> Our Django service required ~300 pods to handle ~500k requests per minute at a cost of ~$8.8k/month. The new Rust service handles the same ~500k req/min using ~90 pods, costing around ~$2.8k/month. That's a 68% reduction in compute costs
>
> — [posthog.com/blog/even-faster-more-reliable-flags](https://posthog.com/blog/even-faster-more-reliable-flags)

> The biggest architectural change was moving flag condition evaluation from SQL to application code
>
> — [posthog.com/blog/even-faster-more-reliable-flags](https://posthog.com/blog/even-faster-more-reliable-flags)

> We removed PgBouncer from the deployment entirely
>
> — [posthog.com/blog/even-faster-more-reliable-flags](https://posthog.com/blog/even-faster-more-reliable-flags)

> Dylan Martin Oct 07, 2025
>
> — [posthog.com/blog/even-faster-more-reliable-flags](https://posthog.com/blog/even-faster-more-reliable-flags)

> Django Rust Improvement p50 40 ms 4 ms 10x faster p95 95 ms 20 ms 4.7x faster p99 170 ms 37 ms 4.6x faster
>
> — [posthog.com/blog/local-flag-evals-rust](https://posthog.com/blog/local-flag-evals-rust)

> These are Envoy-layer measurements: pod response time, no client network
>
> — [posthog.com/blog/local-flag-evals-rust](https://posthog.com/blog/local-flag-evals-rust)

> against the 60 cores and 270 GB we used to spend. That's a 24x reduction in CPU and 56x in memory
>
> — [posthog.com/blog/local-flag-evals-rust](https://posthog.com/blog/local-flag-evals-rust)

> Each pod requested 2 CPU cores and 9 GB of memory
>
> — [posthog.com/blog/local-flag-evals-rust](https://posthog.com/blog/local-flag-evals-rust)

> The Rust definitions fleet now handles around 282 requests per second in US on 5 pods. Each pod requests 500m CPU and a bit under 1 GB of memory - 2.5 cores and around 5 GB total
>
> — [posthog.com/blog/local-flag-evals-rust](https://posthog.com/blog/local-flag-evals-rust)

> There is no flag evaluation logic, and no database queries on the hot path
>
> — [posthog.com/blog/local-flag-evals-rust](https://posthog.com/blog/local-flag-evals-rust)

> Patricio Tarantino May 25, 2026
>
> — [posthog.com/blog/local-flag-evals-rust](https://posthog.com/blog/local-flag-evals-rust)

> The new feature flags backend service that handles flag-scoped PostHog API requests.
>
> — [github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b5…](https://github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b57fa22/rust/README.md)

> MIT License
>
> — [github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b5…](https://github.com/PostHog/posthog/blob/91bf421c3992a75773e7b2a5194978f76b57fa22/rust/LICENSE)

</details>
