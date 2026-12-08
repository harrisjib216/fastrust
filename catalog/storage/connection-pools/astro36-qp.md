# qp (Quick Pool, lock-free async resource pool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Connection pools](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Lock-free async resource pool; 8-11% faster than bb8 at 64 tasks in its author's charts, slower than bb8 at 16 and 256 tasks; unmaintained since 2022.

| | |
|---|---|
| **Beats** | bb8 0.7.1, the tokio connection pool, with a no-op manager handing out an i32, and bb8-postgres 0.7.0 over tokio-postgres 0.7.5; deadpool 0.9.2, mobc 0.7.3 and r2d2 0.8.9 in the same runs (January 2022) |
| **Claimed result** | qp README: 'High Performance Async Generic Pool', with the pool=8 and pool=16, 64-worker acquisition charts. Acquisition, median per run of 10 checkouts per task, qp-v0.2.0 vs bb8-v0.7: pool 8, 64 tasks 122µs vs 132µs (deadpool 290µs, mobc 1,698µs, r2d2 2,292µs); pool 16, 64 tasks 114µs vs 127µs (deadpool 282µs); pool 8, 16 tasks 50µs vs 41µs; pool 8, 256 tasks 445µs vs 283µs. PostgreSQL SELECT 1 per checkout, 64 tasks: pool 8 qp-postgres 99ms vs bb8-postgres 96ms; pool 16 94ms vs 91ms. qp 1.08x and 1.11x faster than bb8 and 2.38x and 2.47x faster than deadpool at 64 tasks, 1.22x and 1.57x slower than bb8 at 16 and 256 tasks, 1.03x slower with Postgres (derived from page data) |
| **Workload** | rust-pool-benchmark: N tokio tasks (4 to 256) each check out a pooled object 10 times from a pool of 4, 8 or 16; the acquisition suite pools a plain i32 from a manager that does nothing (1,000 runs per configuration), the PostgreSQL suite runs SELECT 1 on a pooled tokio-postgres client each time (10 runs per configuration). The median wall time of one run is reported. |
| **Metric** | latency |
| **Hardware** | GitHub Actions ubuntu-latest runner, 2 cores, 7 GB RAM (shared VM, CPU not recorded) |
| **OS** | Ubuntu 20.04 (GitHub Actions); PostgreSQL in a service container on the same runner |
| **Toolchain** | cargo bench (plain main, no criterion) on the runner's stable rustc, version not stated; qp 0.2.0 (acquisition) and 0.1.3 (PostgreSQL), bb8 0.7.1, deadpool 0.9.2, mobc 0.7.3, r2d2 0.8.9, tokio 1.15.0 from committed Cargo.lock files |
| **Measured** | 2022-01 |
| **Last commit** | 2022-06-12 |
| **Platforms** | Any tokio-supported target; MSRV 1.56 |
| **Install** | cargo add qp (qp-postgres for tokio-postgres) |
| **Links** | [repository](https://github.com/Astro36/qp) · [documentation](https://docs.rs/qp) · [benchmark](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/README.md) |

## Verdict

qp's README shows only the 64-task charts, where qp 0.2.0 hands out pooled objects 1.08x to 1.11x faster than bb8 and 2.4x faster than deadpool. In the same suite bb8 was 1.22x faster with 16 tasks and 1.57x faster with 256, and with a PostgreSQL query per checkout qp 0.1.3 was 3% behind bb8. It beats deadpool, mobc and r2d2 on checkout cost, not the async default, and the crate has had no commit since June 2022.

**Why tier D:** First-party: qp's author wrote the benchmark suite, with public code, committed Cargo.lock files and the runner (GitHub Actions, 2 cores) stated, but the results exist only as SVG bar charts. The figures here are the charts' own text labels, matched to libraries by the bars' order and lengths; no rustc version is stated.

## Use it when

- Pooling cheap in-process objects where checkout cost dominates, at moderate contention (about 64 tasks per pool in the published run)

## Skip it when

- Database connection pools: with a query per checkout it matched bb8 and deadpool within noise
- High task counts: bb8 0.7 was 1.57x faster with 256 tasks
- You need a maintained crate: no commits or releases since June 2022, and only a tokio-postgres adapter exists

## How it is fast

Idle resources sit in a crossbeam lock-free queue and waiting tasks in a lock-free semaphore queue, so checkout and return never take a mutex. bb8 used a parking_lot mutex and a futures-channel waiter queue, deadpool a tokio Semaphore plus a mutex-guarded VecDeque. The benefit shows only when checkout itself is the work; with a database query per checkout the pools were within 3%.

## What it costs

- Small ecosystem: one database adapter (qp-postgres) against dozens for bb8 and deadpool
- No background health checks or idle reaping; validation happens on acquire
- Unmaintained, so fixes for newer tokio or Rust versions are unlikely

## Problems with the evidence

- First-party: qp's author wrote the suite, and the README shows only the two 64-task charts, the configurations where qp leads bb8
- In April 2022 deadpool's maintainer moved the timer start in every acquisition benchmark to before the tasks are spawned, saying the old placement could distort results; the published January 2022 charts were made with the old placement and never regenerated
- Four-year-old versions on both sides: bb8 is now 0.9 and deadpool 0.13
- Shared 2-core CI VM; the PostgreSQL suite takes 10 runs per configuration and used qp 0.1.3, not 0.2.0
- r2d2 is driven from freshly spawned OS threads, so its 18x to 20x gap includes thread start-up, not just the pool

## Evidence

<details>
<summary>32 quotes from the sources, checked 2026-12-08</summary>

> > High Performance Async Generic Pool
>
> — [github.com/Astro36/qp/blob/089e1b29b2b434b1c4f3a3decc6a2689ecacf03c…](https://github.com/Astro36/qp/blob/089e1b29b2b434b1c4f3a3decc6a2689ecacf03c/README.md)

> `bb8` implements a resource waiter queue using `futures-channel` and uses the `parking_lot` for mutex.  On the other hand, `qp` uses a **lock-free** waiter queue using `crossbeam-queue`. `qp` doesn't use mutex.
>
> — [github.com/Astro36/qp/blob/089e1b29b2b434b1c4f3a3decc6a2689ecacf03c…](https://github.com/Astro36/qp/blob/089e1b29b2b434b1c4f3a3decc6a2689ecacf03c/README.md)

> ![Benchmark](https://raw.githubusercontent.com/Astro36/rust-pool-benchmark/main/results/benchmark(p08_w064).svg)  ![Benchmark](https://raw.githubusercontent.com/Astro36/rust-pool-benchmark/main/results/benchmark(p16_w064).svg)
>
> — [github.com/Astro36/qp/blob/089e1b29b2b434b1c4f3a3decc6a2689ecacf03c…](https://github.com/Astro36/qp/blob/089e1b29b2b434b1c4f3a3decc6a2689ecacf03c/README.md)

> Benchmarked on [GitHub Action: Ubuntu 20.04, CPU 2 Core, RAM 7GB]
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/README.md)

> > Resource Acquisition Time Benchmark
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/README.md)

> <!-- Benchmark (pool=8, workers=64) -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w064).svg)

> <!-- qp-v0.2.0 -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w064).svg)

> <!-- bb8-v0.7 -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w064).svg)

> <!--  122µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w064).svg)

> <!--  132µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w064).svg)

> <!--  290µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w064).svg)

> <!--  1,698µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w064).svg)

> <!--  2,292µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w064).svg)

> <!-- Benchmark (pool=16, workers=64) -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p16_w064).svg)

> <!--  114µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p16_w064).svg)

> <!--  127µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p16_w064).svg)

> <!--  282µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p16_w064).svg)

> <!-- Benchmark (pool=8, workers=16) -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w016).svg)

> <!--  50µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w016).svg)

> <!--  41µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w016).svg)

> <!-- Benchmark (pool=8, workers=256) -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w256).svg)

> <!--  445µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w256).svg)

> <!--  283µs  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/results/benchmark(p08_w256).svg)

> <!-- qp-postgres-v0.1 -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p08_w64).svg)

> <!--  99ms  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p08_w64).svg)

> <!--  96ms  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p08_w64).svg)

> <!--  94ms  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p16_w64).svg)

> <!--  91ms  -->
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/benchmark(p16_w64).svg)

> > PostgreSQL Total Query Time Benchmark
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/results/README.md)

> let iters = 1_000;     let worker_iters = 10;
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/qp-v0.2.0/benches/bench_main.rs)

> .collect::<Vec<_>>();                 let start = Instant::now();
>
> — [github.com/Astro36/rust-pool-benchmark/blob/12316ee915cf9d94b420f77…](https://github.com/Astro36/rust-pool-benchmark/blob/12316ee915cf9d94b420f771fce9ec884978e439/qp-v0.2.0/benches/bench_main.rs)

> name = "qp" version = "0.1.3"
>
> — [github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df0…](https://github.com/Astro36/rust-pool-benchmark/blob/6a87831397e903472062df017ab509f81b265e19/postgres/qp-postgres-v0.1/Cargo.lock)

</details>
