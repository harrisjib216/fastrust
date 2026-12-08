# deadpool (async object and connection pool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Connection pools](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Executor-agnostic async object pool; its 'is fast' claim has no numbers, and the one published comparison has it 2.2-3.9x slower than bb8 at checkout.

| | |
|---|---|
| **Beats** | bb8 0.7.1, the tokio connection pool, with a no-op manager handing out an i32 and as bb8-postgres 0.7.0 over tokio-postgres 0.7.5; r2d2 0.8.9 and mobc 0.7.3 in the same runs (January 2022) |
| **Claimed result** | None against bb8. deadpool README: 'Deadpool is fast.', with no figures. Acquisition, pool size 8, median per run of 10 checkouts per task, deadpool-v0.9 vs bb8-v0.7: 16 tasks 91µs vs 41µs, 64 tasks 290µs vs 132µs, 256 tasks 1,117µs vs 283µs. PostgreSQL SELECT 1 per checkout, 64 tasks: pool 8 deadpool-postgres 101ms vs bb8-postgres 96ms, r2d2-postgres 401ms, mobc-postgres 1,054ms; pool 16 92ms vs 91ms, 421ms, 1,074ms. deadpool 2.22x, 2.20x and 3.95x slower than bb8 at acquisition, 1.05x and 1.01x slower with Postgres, 3.97x and 4.58x faster than r2d2 (derived from page data) |
| **Workload** | rust-pool-benchmark: N tokio tasks (4 to 256) each check out a pooled object 10 times from a pool of 4, 8 or 16; the acquisition suite pools a plain i32 from a manager that does nothing (1,000 runs per configuration), the PostgreSQL suite runs SELECT 1 on a pooled tokio-postgres client each time (10 runs per configuration). The median wall time of one run is reported. r2d2 is driven from OS threads with the synchronous postgres client. |
| **Metric** | latency |
| **Hardware** | GitHub Actions ubuntu-latest runner, 2 cores, 7 GB RAM (shared VM, CPU not recorded) |
| **OS** | Ubuntu 20.04 (GitHub Actions); PostgreSQL in a service container on the same runner |
| **Toolchain** | cargo bench (plain main, no criterion) on the runner's stable rustc, version not stated; deadpool 0.9.2, deadpool-postgres 0.10.1, bb8 0.7.1, bb8-postgres 0.7.0, mobc 0.7.3, r2d2 0.8.9, tokio 1.15.0, tokio-postgres 0.7.5 from committed Cargo.lock files |
| **Measured** | 2022-01 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Any target with an async executor; runtime support for tokio, async-std and smol; MSRV 1.85 |
| **Install** | cargo add deadpool (or an adapter such as deadpool-postgres or deadpool-redis) |
| **Links** | [repository](https://github.com/deadpool-rs/deadpool) · [documentation](https://docs.rs/deadpool) · [benchmark](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/README.md) |

## Verdict

deadpool's README says 'Deadpool is fast' and publishes no numbers. The only published comparison, a January 2022 suite by the author of the competing qp pool, had deadpool 0.9.2 taking 2.2x to 3.9x longer than bb8 0.7.1 to hand out pooled objects to 16 to 256 tasks, and within 5% of bb8 once each checkout ran a PostgreSQL query. It was about 4x faster than r2d2 and 10x faster than mobc in the Postgres run, but not faster than the async default.

**Why tier D:** Independent of deadpool's authors, with public benchmark code and Cargo.lock files and the runner (GitHub Actions, 2 cores) stated, but the results exist only as SVG bar charts. The figures here are the charts' own text labels, matched to libraries by the bars' order and lengths; no rustc version is stated and the 2022 runs were not repeated after the harness was changed.

## Use it when

- You want a small pool API that works without a background task and with any executor
- You need pools for several backends (Postgres, Redis, SQLite, Diesel, lapin) with one interface, or a pool you can resize at run time

## Skip it when

- Checkout cost on its own matters, with many tasks contending for few objects: bb8 0.7 was 2.2x to 3.9x faster in the only published run
- You chose it for speed over bb8 for database work: with a query per checkout the two were within 5%

## How it is fast

Checkout waits on a tokio Semaphore and then pops an idle object from a VecDeque behind a single Mutex; return pushes it back in Object's Drop. There is no background task: health checks run on the next checkout instead of when an object is returned. Those are cheap operations, but the published microbenchmark found bb8's waiter queue cheaper, and with a real database query in each checkout the pool's own overhead disappears into the query time.

## What it costs

- Health checks happen at checkout, so a dead connection is found when a request needs it, not in the background
- No minimum-idle or background reaping of idle connections, which bb8 and r2d2 offer
- Async-only; sync code needs deadpool-sync or deadpool-r2d2 wrappers

## Problems with the evidence

- First-party claim without numbers: the README's 'Deadpool is fast' comes with a description of its locking, not a measurement
- The comparison was written by the author of qp, a competing pool; deadpool's own maintainer later added deadpool 0.7 and 0.8 and bb8 0.8 to it, but no results for those were published
- In April 2022 deadpool's maintainer moved the timer start in every benchmark to before the tasks are spawned, saying the old placement could distort results; the published January 2022 charts were made with the old placement and never regenerated
- Four-year-old versions: deadpool is now 0.13 and bb8 0.9, and both pools' internals have changed since
- Shared 2-core CI VM, 10 runs per configuration in the PostgreSQL suite; the 1% to 5% Postgres differences are within run-to-run noise
- r2d2 is timed from freshly spawned OS threads with the synchronous postgres client, so its gap includes thread start-up and a different client, not just the pool

## Evidence

<details>
<summary>33 quotes from the sources, checked 2026-12-08</summary>

> - **Deadpool is fast.** Whenever working with locking primitives they are   held for the shortest duration possible. When returning an object to the   pool a single mutex is locked and when retrieving objects from the pool   a Semaphore is used to make this Mutex as little contested as possible.
>
> — [github.com/deadpool-rs/deadpool/blob/3b11eed2346338b0594b817ff06db4…](https://github.com/deadpool-rs/deadpool/blob/3b11eed2346338b0594b817ff06db4d991f2ffcf/crates/deadpool/README.md)

> Benchmarked on [GitHub Action: Ubuntu 20.04, CPU 2 Core, RAM 7GB]
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/README.md)

> > Resource Acquisition Time Benchmark
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/README.md)

> <!-- Benchmark (pool=8, workers=16) -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w016).svg)

> <!--  91µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w016).svg)

> <!--  41µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w016).svg)

> <!-- Benchmark (pool=8, workers=64) -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w064).svg)

> <!--  290µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w064).svg)

> <!--  132µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w064).svg)

> <!-- Benchmark (pool=8, workers=256) -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w256).svg)

> <!--  1,117µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w256).svg)

> <!--  283µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w256).svg)

> <!-- deadpool-v0.9 -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w256).svg)

> <!-- bb8-v0.7 -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w256).svg)

> > PostgreSQL Total Query Time Benchmark
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/README.md)

> <!-- Benchmark (pool=8, workers=64) -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p08_w64).svg)

> <!-- deadpool-postgres-v0.10 -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p08_w64).svg)

> <!--  101ms  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p08_w64).svg)

> <!--  96ms  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p08_w64).svg)

> <!--  401ms  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p08_w64).svg)

> <!--  1,054ms  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p08_w64).svg)

> <!-- Benchmark (pool=16, workers=64) -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p16_w64).svg)

> <!--  92ms  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p16_w64).svg)

> <!--  91ms  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p16_w64).svg)

> <!--  421ms  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p16_w64).svg)

> <!--  1,074ms  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p16_w64).svg)

> let iters = 1_000;     let worker_iters = 10;
>
> — [github.com/Astro36/rust-pool-benchmark/blob/12316ee915cf9d94b420f77…](https://github.com/Astro36/rust-pool-benchmark/blob/12316ee915cf9d94b420f771fce9ec884978e439/deadpool-v0.9/benches/bench_main.rs)

> .collect::<Vec<_>>();                 let start = Instant::now();
>
> — [github.com/Astro36/rust-pool-benchmark/blob/12316ee915cf9d94b420f77…](https://github.com/Astro36/rust-pool-benchmark/blob/12316ee915cf9d94b420f771fce9ec884978e439/deadpool-v0.9/benches/bench_main.rs)

> let start = Instant::now();                 let handles = (0..workers)
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/deadpool-v0.9/benches/bench_main.rs)

> name = "deadpool" version = "0.9.2"
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/deadpool-v0.9/Cargo.lock)

> name = "bb8" version = "0.7.1"
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/bb8-v0.7/Cargo.lock)

> let row = client.query_one("SELECT 1", &[]).await.unwrap();
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/deadpool-postgres-v0.10/benches/bench_main.rs)

> thread::spawn(move || {                             thread::park();
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/r2d2-postgres-v0.18/benches/bench_main.rs)

</details>
