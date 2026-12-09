# Ferroq (Rust-core background job engine for Rails and Node.js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust core with Ruby (rb-sys) and Node.js (napi-rs) bindings` · `MIT` · 🟢 active

> GVL-free Rust job engine for Rails: 1.35-2x Sidekiq and up to 13.7x Solid Queue on no-op jobs in its own harness, with PostgreSQL single enqueue a tie.

| | |
|---|---|
| **Beats** | Sidekiq 8.1.8 on Redis, and Solid Queue 1.7.2 (the Rails 8 default) and GoodJob 4.24.2 on PostgreSQL 17, all through ActiveJob |
| **Claimed result** | ActiveJob, Linux (Ryzen AI MAX+ 395), jobs/s. Redis, Ferroq vs Sidekiq: single perform_later 28,742 vs 15,734 ('1.83× faster'), bulk 210,143 vs 164,043, 8-thread drain 8,604 vs 5,203; macOS drain 5,902 vs 2,937 ('1.65×–2.01× faster'). PostgreSQL, Ferroq vs Solid Queue vs GoodJob: single 144 vs 145 vs 141, bulk 45,754 vs 7,058 vs 4,450, drain 3,420 vs 249 vs 128 ('13.7× faster', '26.7× faster' than GoodJob). Without ActiveJob vs Sidekiq 8: '3.13× faster' 8-worker drain (90,993 vs 29,031/s) |
| **Workload** | Rails 8.1 ActiveJob in a fresh Ruby process per contender: 2,000 single perform_later calls, 10,000 jobs via perform_all_later in batches of 1,000, then drain the 10,000 no-op jobs with 8 worker threads; a second suite enqueues and drains a ~220-byte JSON payload directly through each library's own API. |
| **Metric** | throughput |
| **Hardware** | AMD Ryzen AI MAX+ 395 (Linux); Apple Silicon Mac (macOS) |
| **OS** | Linux x86_64; macOS arm64 |
| **Toolchain** | Ruby 3.4.13 (Linux) / 3.4.1 (macOS), Rails 8.1.4.1, Redis 7 / 8.12, PostgreSQL 17 with synchronous_commit=on; Ferroq 0.2.0 |
| **Measured** | 2026-12-06 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Ruby 3.2+ with Rails 7.1+; Node.js 18+; storage on Redis/Valkey, PostgreSQL or embedded SQLite |
| **Install** | gem 'ferroq' (ActiveJob adapter :ferroq; optional Sidekiq compatibility shim) |
| **Links** | [repository](https://github.com/momiji-rs/ferroq) · [documentation](https://rubygems.org/gems/ferroq) · [benchmark](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/README.md) |

## Verdict

The tables support the arithmetic: against Sidekiq on Redis, Ferroq enqueues 1.35-1.83x faster and drains 1.65-2.01x faster through ActiveJob, and against Solid Queue on PostgreSQL it bulk-enqueues 5.7-6.5x and drains 6.4-13.7x faster. But every job is a no-op that increments a counter, so the drain figures measure queue overhead, which real jobs dwarf; single enqueue on Linux PostgreSQL is a tie (144 vs 145 jobs/s, bounded by synchronous commit); and the harness, written by Ferroq's authors, gives Ferroq a 64-job prefetch and 5 ms poll while GoodJob polls every 50 ms, which flatters the 26.7x GoodJob figure. The macOS PostgreSQL rows are more than 20x the Linux ones for single enqueue, consistent with macOS fsync not flushing the disk.

**Why tier A:** First-party, but the harness is in the repository and the README states CPU, OS, Ruby, Rails, Redis and PostgreSQL versions and the job counts; each figure is a single run.

## Use it when

- Very high volumes of short jobs where enqueue and fetch overhead in Sidekiq or Solid Queue is measurable
- You want one engine shared between Rails and Node.js workers

## Skip it when

- Your jobs do real work (I/O, rendering, API calls) that takes far longer than the queue overhead measured here
- You need the maturity and ecosystem of Sidekiq or Solid Queue: Ferroq is at 0.2.0

## How it is fast

Queue operations (Lua scripts and pipelines on Redis, single-statement SKIP LOCKED CTEs and UNNEST bulk inserts on PostgreSQL, SQLite WAL locally) run in a Rust core with the GVL released, and workers prefetch jobs in batches, so Ruby threads spend their time in job code rather than in client-side queue bookkeeping.

## What it costs

- A young project (0.2.0, released December 2026) with a native extension
- Its own storage schema and Web UI rather than Sidekiq's or Solid Queue's

## Problems with the evidence

- Benchmarks use no-op jobs, written and run by Ferroq's authors, one run per figure
- GoodJob is configured with a 50 ms poll interval while Ferroq uses 5 ms and a 64-job prefetch
- Single enqueue on Linux PostgreSQL is a tie with Solid Queue and GoodJob (141-145 jobs/s)
- macOS PostgreSQL rows (3,268 single enqueues/s vs 144 on Linux) suggest non-durable fsync on that machine

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> ### Linux x86_64 (AMD Ryzen AI MAX+ 395 · Ruby `3.4.13` · Rails `8.1.4.1` · Redis 7 · PostgreSQL 17 `synchronous_commit=on`)
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/README.md)

> | **Ferroq (`:redis`)** | Redis | **28,742 jobs/s** | **26 µs** | **75 µs** | **210,143 jobs/s** | **8,604 jobs/s** | **93.6 MB** |
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/README.md)

> | **Ferroq (`:postgres`)** | PostgreSQL 17 | 144 jobs/s | 6,887 µs | **8,713 µs** | **45,754 jobs/s** | **3,420 jobs/s** | **94.3 MB** |
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/README.md)

> | Sidekiq `8.1.8` | Redis | 15,734 jobs/s | 47 µs | 131 µs | 164,043 jobs/s | 5,203 jobs/s | 102.0 MB |
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/README.md)

> | Solid Queue `1.7.2` | PostgreSQL 17 | 145 jobs/s | 6,646 µs | 9,562 µs | 7,058 jobs/s | 249 jobs/s | 116.4 MB |
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/README.md)

> | GoodJob `4.24.2` | PostgreSQL 17 | 141 jobs/s | 7,174 µs | 9,488 µs | 4,450 jobs/s | 128 jobs/s | 142.9 MB |
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/README.md)

> | **Ferroq (`:postgres`)** | PostgreSQL 17.12 | **3,268 jobs/s** | **269 µs** | **649 µs** | **45,061 jobs/s** | **5,658 jobs/s** | **96.0 MB** |
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/README.md)

> - **13.7× faster** 8-thread worker drain on Linux (`3,420` vs `249 jobs/s`, **26.7× faster** than GoodJob)
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/README.md)

> - **1.83× faster** single `perform_later` on Linux (`28,742` vs `15,734 jobs/s`, `p50=26 µs`)
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/README.md)

> - **1.65×–2.01× faster** 8-thread ActiveJob worker drain (`8,604` vs `5,203` Linux; `5,902` vs `2,937` macOS)
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/README.md)

> **3.13× faster** 8-worker drain (`90,993` vs `29,031/s`)
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/README.md)

>   def perform(_seq, _payload)     COMPLETED.increment     nil   end
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/benchmarks/rails_compare/bench_activejob.rb)

> prefetch_size: 64,         poll_interval_ms: 5,
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/benchmarks/rails_compare/bench_activejob.rb)

> poll_interval: 0.05
>
> — [github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057…](https://github.com/momiji-rs/ferroq/blob/1a411973ce66a8bcbb54a5834595b52057ca0c9c/benchmarks/rails_compare/bench_activejob.rb)

</details>
