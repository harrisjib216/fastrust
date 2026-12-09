# SConcur (PHP concurrency library on a Rust extension, against Swoole and RoadRunner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered PHP extensions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `PHP with a Rust (Tokio) extension` · `MIT` · 🟢 active

> Experimental PHP Fiber concurrency on a Rust async extension: 1.9-4.8x RoadRunner's throughput but about half of Swoole's or less on cheap endpoints.

| | |
|---|---|
| **Beats** | Swoole 6.2.2 (coroutine workers with SWOOLE_HOOK_ALL) and RoadRunner 2025.1.15, same demo app, same container and worker count |
| **Claimed result** | Intel i7-13620H laptop, wrk 4 threads / 256 connections / 20 s: empty response (12 workers) SConcur ≈248 300 rps vs RoadRunner ≈52 000 vs Swoole ≈490 500; point SELECT (8 workers) 51 656 vs 27 452 vs 136 151 rps; INSERT + COUNT + SELECT 2 738 vs 581 vs 2 872 rps |
| **Workload** | One demo HTTP application on three PHP servers: an empty endpoint, a point SELECT by id, and an INSERT + COUNT(*) + SELECT endpoint, with MySQL/PostgreSQL/MongoDB data on disk |
| **Metric** | requests per second and p50 latency (median of three runs) |
| **Hardware** | Intel Core i7-13620H laptop (6P+4E cores), 15 GiB RAM, NVMe SSD |
| **OS** | Ubuntu 26.04, kernel 7.0, Docker 29.1 |
| **Toolchain** | PHP 8.4.15 NTS; Swoole 6.2.2; RoadRunner 2025.1.15 |
| **Measured** | 2026-10-18 |
| **Last commit** | 2026-11-04 |
| **Platforms** | Linux, PHP 8.4 (built extension) |
| **Install** | composer require sconcur/sconcur, plus building the Rust extension |
| **Links** | [repository](https://github.com/sprust/sconcur) · [benchmark](https://github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c537c5/docs/benchmarks.md) |

## Verdict

The README is candid that Swoole wins: with identical conditions SConcur served an empty response at about 248 300 rps against Swoole's 490 500 and a point SELECT at 51 656 against 136 151, and roughly tied it on a write-read endpoint (2 738 vs 2 872). It beat RoadRunner by 1.9-4.8x on the same three endpoints (ratios derived from page data). So it is faster than the request-per-worker model, not than the established coroutine server; the project also labels itself experimental.

**Why tier C:** First-party; the load scripts and server configs for all three stacks are committed and the laptop, kernel, Docker and versions are stated, with three runs per cell, but it is one laptop running servers and load generator together.

## Use it when

- You want Fiber-based concurrency for I/O-heavy PHP without hooking blocking drivers the way Swoole does
- You are moving off a worker-per-request server such as RoadRunner or PHP-FPM

## Skip it when

- Raw throughput matters: Swoole was faster on all three endpoints
- Production use: the project calls itself experimental
- CPU-bound handlers or megabyte payloads, which its own positioning page lists as losses

## How it is fast

A PHP Fiber suspends while the Rust extension runs the I/O (database drivers, HTTP, sleep) on an async runtime, so one worker overlaps many requests' waits; values are built directly from PHP arrays without serialization.

## What it costs

- Requires a custom compiled extension

## Problems with the evidence

- Servers and wrk share one laptop; three runs per cell
- Swoole used about 292% CPU for twice SConcur's throughput on the empty endpoint, against SConcur's ~1100%

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | empty response (12 workers) | ≈248 300 rps, p50 0.84 ms | ≈52 000 rps, p50 4.7 ms | ≈490 500 rps, p50 0.25 ms | | point SELECT by id, `/db` (8 workers) | 51 656 rps, p50 4.6 ms | 27 452 rps, p50 8.9 ms | 136 151 rps, p50 1.6 ms | | INSERT + COUNT(*) + SELECT, `/db-rw` (8 workers) | 2 738 rps, p50 82.9 ms | 581 rps, p50 438 ms | 2 872 rps, p50 77.6 ms |
>
> — [github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c5…](https://github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c537c5/README.md)

> Swoole is faster on the cheap paths, but its concurrency rests on hooks into the existing PHP drivers
>
> — [github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c5…](https://github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c537c5/README.md)

> > ⚠️ Experimental project, not for production.
>
> — [github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c5…](https://github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c537c5/README.md)

> Intel Core i7-13620H: 6 performance cores with two threads each (CPU 0–11) and 4 efficiency cores (CPU 12–15).
>
> — [github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c5…](https://github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c537c5/docs/benchmarks.md)

> [RoadRunner](https://roadrunner.dev) 2025.1.15 (a request occupies a worker for its whole duration) and [Swoole](https://swoole.com) 6.2.2
>
> — [github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c5…](https://github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c537c5/docs/benchmarks.md)

> `wrk` 4 threads / 256 connections / 20 s, 3 runs (median), all three in one session (2026-10-18)
>
> — [github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c5…](https://github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c537c5/docs/benchmarks.md)

> | Swoole | ≈490 461 | 0.25 / 0.49 / 0.62 ms | ~292% / ~302% | ~83 MiB | +843% ✅ | — | | SConcur | ≈248 303 | 0.84 / 2.1 / 4.2 ms | ~1102% / ~1184% | ~196 MiB | +378% ✅ | −49% ❌ |
>
> — [github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c5…](https://github.com/sprust/sconcur/blob/e87d0b602e43980eb6437cc211036edc25c537c5/docs/benchmarks.md)

</details>
