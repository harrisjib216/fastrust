# Laravel Rust (Laravel for Rust web framework)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Laravel's full-stack Rust framework; 18x Laravel PHP's throughput in its vendor benchmark, but only about 9% ahead of Rocket on the same test.

| | |
|---|---|
| **Beats** | Laravel PHP (Laravel 13 with Eloquent, served by Octane on FrankenPHP) on the same Laravel Cloud instance size |
| **Claimed result** | Best 10-second window with no failures (successful RPS): Laravel Rust 1,774, Rocket 1,623, Beego 1,596, Laravel Go 1,294, Rails 253, Django 183, Laravel PHP 97. Latency in that window, p50/p95/p99 ms: Laravel Rust 65/112/137, Laravel PHP 1,995/2,634/2,707. At a steady 50 RPS: Laravel Rust p50 62 ms at 4.2% CPU and 16m RAM vs Laravel PHP 78 ms at 52.4% CPU and 134m |
| **Workload** | The same two-endpoint JSON API (paginated list of 'chirps' and fetch by id, 80/20 mix) in seven frameworks backed by MySQL (200 rows), driven by k6 ramping from 1 to 2,000 RPS over 20 minutes; also a 5-minute steady 50 RPS run. |
| **Metric** | throughput (successful requests per second) and latency |
| **Hardware** | Laravel Cloud Pro 4 GiB app instance, MySQL Pro 4 GiB instance, k6 on a Pro 8 GiB instance with two vCPUs (Canada Central) |
| **OS** | Linux (Laravel Cloud) |
| **Measured** | 2026-12-01 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS servers; Laravel Cloud |
| **Install** | laravel CLI (laravel new) for an app skeleton; the crate is laravel-rust |
| **Links** | [repository](https://github.com/laravel/rust-framework) · [documentation](https://laravel.com/rust/docs) · [benchmark](https://laravel.com/blog/laravel-rust-benchmark) |

## Verdict

In Laravel's own ramp test, Laravel Rust sustained 1,774 requests per second against Laravel PHP's 97, the 18x of the headline, with far lower latency. But Rocket, an existing Rust framework, reached 1,623 on the same test (Laravel Rust about 9% ahead, derived from page data), so the gain is Rust versus PHP rather than this framework, and the PHP app saturated its CPU within the first minutes of a ramp to 2,000 RPS on a small instance, with the worker configuration not discussed.

**Why tier C:** First-party (the framework's vendor, on its own hosting product); the app implementations and k6 configuration are public, but the instance's CPU allocation and the PHP worker settings are not given.

## Use it when

- You like Laravel's conventions (routing, Eloquent-style models, queues, Inertia) and want Rust's throughput and memory use
- Moving the busiest endpoints of a Laravel PHP app to Rust while sharing the same database

## Skip it when

- You are choosing among Rust frameworks for speed: Rocket was within 9% in the same test
- Your PHP app is not CPU-bound or already scales horizontally cheaply

## How it is fast

The application is compiled Rust on an async (axum/tokio) server, so requests run without PHP's interpreter and per-request bootstrapping and use a fraction of the CPU; the speedup over Laravel PHP is mostly the language runtime, as the Rocket and Beego results show.

## What it costs

- New framework (0.x) with a much smaller ecosystem than Laravel PHP
- Longer builds: in the same post the median cold build on Laravel Cloud was 3m 1s for Laravel Rust against 27s for Laravel PHP

## Problems with the evidence

- Vendor benchmark of a framework announced the same day, run on the vendor's hosting platform
- A tiny database (200 chirps, 10 authors) and a read-only two-endpoint API
- Laravel PHP's 97 RPS on a 4 GiB instance is low for Octane/FrankenPHP; worker count and opcache settings are not discussed
- Best 10-second window during a ramp, not a sustained-throughput measurement

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> In my benchmarking, Laravel Rust handled 1,774 successful requests per second in its best 10-second window with no recorded HTTP failures. Laravel PHP handled 97 in its best window.
>
> — [laravel.com/blog/laravel-rust-benchmark](https://laravel.com/blog/laravel-rust-benchmark)

> laravel rust 1,774, starting at 17 minutes 40 seconds; rocket 1,623, starting at 16 minutes 10 seconds; beego 1,596, starting at 16 minutes 0 seconds; laravel go 1,294, starting at 13 minutes 0 seconds; rails 253, starting at 2 minutes 30 seconds; django 183
>
> — [laravel.com/blog/laravel-rust-benchmark](https://laravel.com/blog/laravel-rust-benchmark)

> laravel rust 1,774 (best in column) 65 (best in column) 112 (best in column) 137 (best in column) 179m
>
> — [laravel.com/blog/laravel-rust-benchmark](https://laravel.com/blog/laravel-rust-benchmark)

> laravel php 97 1,995 2,634 2,707 481m
>
> — [laravel.com/blog/laravel-rust-benchmark](https://laravel.com/blog/laravel-rust-benchmark)

> laravel rust 62 93 117 4.2% (best in column) 16m laravel php 78 111 127 52.4% 134m
>
> — [laravel.com/blog/laravel-rust-benchmark](https://laravel.com/blog/laravel-rust-benchmark)

> Each application is deployed onto a Pro 4 GiB instance, with a MySQL Pro 4 GiB instance for the database. k6 ran from a separate Pro 8 GiB instance with two virtual CPUs in the same region as the applications.
>
> — [laravel.com/blog/laravel-rust-benchmark](https://laravel.com/blog/laravel-rust-benchmark)

> The MySQL dataset was intentionally small, only 200 chirps and 10 authors.
>
> — [laravel.com/blog/laravel-rust-benchmark](https://laravel.com/blog/laravel-rust-benchmark)

> | Laravel PHP | Laravel 13 with Eloquent, served by Octane on FrankenPHP. |
>
> — [github.com/laravel/laravel-framework-benchmarking-2026/blob/820bd6c…](https://github.com/laravel/laravel-framework-benchmarking-2026/blob/820bd6cde24f4b7cd7d0956874f724309ea0cb3e/README.md)

> | Rocket | Rust with Rocket 0.5 for HTTP and SeaORM for MySQL. |
>
> — [github.com/laravel/laravel-framework-benchmarking-2026/blob/820bd6c…](https://github.com/laravel/laravel-framework-benchmarking-2026/blob/820bd6cde24f4b7cd7d0956874f724309ea0cb3e/README.md)

> Each framework was offered 50 requests per second.
>
> — [laravel.com/blog/laravel-rust-benchmark](https://laravel.com/blog/laravel-rust-benchmark)

</details>
