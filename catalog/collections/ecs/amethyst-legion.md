# legion (archetypal ECS)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Entity component systems](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Archetypal ECS with a parallel system scheduler; 1.7x-3.5x faster than bevy_ecs 0.5 on insert, iteration and scheduling in 2021, but unmaintained since and never measured against a current bevy_ecs.

| | |
|---|---|
| **Beats** | bevy_ecs 0.5 (April 2021) in rust-gamedev's ecs_bench_suite, last run May 2021. bevy_ecs is now 0.20.1, and no later benchmark includes legion. |
| **Claimed result** | ecs_bench_suite, last full run, mean, legion 0.3 vs bevy_ecs 0.5: simple insert 148.08 vs 514.46 µs, simple iter 10.304 vs 17.654 µs, fragmented iter 635.18 ns vs 1.4430 µs, heavy compute 410.82 µs vs 1.2029 ms, schedule 35.783 vs 117.87 µs (3.47x, 1.71x, 2.27x, 2.93x, 3.29x faster); add/remove component 2.4258 vs 1.3373 ms (1.81x slower). hecs 0.5 in the same run: fragmented iter 326.09 ns, add/remove 794.08 µs (ratios derived from page data) |
| **Workload** | ecs_bench_suite: insert 10,000 entities with Transform (mat4x4), Position, Rotation and Velocity (cgmath vec3); iterate them adding velocity to position on one core; iterate a Data component across 26 archetypes of 20 entities; run three systems that swap component values over 40,000 entities in four archetypes on a multi-core CPU; invert a 4x4 matrix 100 times for each of 1,000 entities in parallel; add then remove a component on 10,000 entities. |
| **Metric** | time (Criterion mean per iteration) |
| **Toolchain** | criterion 0.3 via cargo bench, default bench profile (no LTO); rustc version not stated |
| **Measured** | 2021-05-05 |
| **Last commit** | 2021-10-03 |
| **Platforms** | Any Rust target with std; parallel execution through rayon by default; wasm through the stdweb or wasm-bindgen features |
| **Install** | cargo add legion |
| **Links** | [repository](https://github.com/amethyst/legion) · [documentation](https://docs.rs/legion) · [benchmark](https://github.com/rust-gamedev/ecs_bench_suite/tree/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff) |

## Verdict

In the last ecs_bench_suite run, legion 0.3 beat bevy_ecs 0.5 on insert (3.5x), single-core iteration (1.7x), fragmented iteration (2.3x), parallel heavy compute (2.9x) and system scheduling (3.3x), and was 1.8x slower at adding and removing a component. That held in May 2021 only: legion has had no release since 0.4.0 (February 2021) and no commit since October 2021, the suite that measured it is archived, and bevy_ecs has shipped 15 releases with measured ECS speed-ups since, so the comparison is five years stale against a moving default.

**Why tier C:** ecs_bench_suite was created by legion's author, who wrote its legion adapter; the code and Criterion reports are public, but no hardware or rustc version is stated for any run.

## Use it when

- You maintain an existing codebase built on legion and have measured that it meets your needs
- Studying an archetypal ECS design with batched insertion and a declarative parallel scheduler

## Skip it when

- Starting new work: legion has been unmaintained since 2021, so pick a maintained ECS such as bevy_ecs, hecs or shipyard
- Components are added and removed frequently: it was 1.8x slower than bevy_ecs 0.5 and 3x slower than hecs at add/remove
- You need numbers against a current bevy_ecs: none exist

## How it is fast

Entities with the same component set are stored together in archetype chunks with one contiguous slice per component, so a query walks dense arrays and archetype matching is cached per query. Batch inserts from iterators of tuples fill whole chunks at once, which is where its 3.5x insert lead came from, and its scheduler builds a dependency graph from each system's declared reads and writes to run non-conflicting systems in parallel. Adding or removing a component moves the entity's other components to a different archetype, which is why add/remove was its slowest row.

## What it costs

- Unmaintained: no fixes for soundness bugs or new Rust versions since 2021
- Archetype moves make adding and removing components expensive
- Its scheduler and resources API are tied to legion; migrating later means rewriting systems

## Problems with the evidence

- The only numbers are from May 2021 against bevy_ecs 0.5; bevy_ecs is now 0.20.1, and its release notes since report ECS speed-ups such as 0.9's 10-20% iterator and 5-20% data-access improvements.
- The suite pins legion = "0.3", so it measured the 0.3 line, not legion 0.4.0, released in February 2021.
- ecs_bench_suite was written by legion's author and later run by other contributors; no run records its CPU, OS or rustc version.
- The suite is archived; its own maintainers concluded that speed is a small part of choosing an ECS once a baseline is met.
- Microbenchmarks of single operations on 1,000 to 40,000 entities; no whole-game workload.

## Evidence

<details>
<summary>24 quotes from the sources, checked 2026-12-08</summary>

> Legion aims to be a feature rich high performance [Entity component system](https://en.wikipedia.org/wiki/Entity_component_system) (ECS) library for Rust game projects with minimal boilerplate.
>
> — [github.com/amethyst/legion/blob/32df916517fa3b3bb5d827d824053bbb128…](https://github.com/amethyst/legion/blob/32df916517fa3b3bb5d827d824053bbb128a43be/readme.md)

> version = "0.4.0" description = "High performance entity component system (ECS) library" authors = ["Thomas Gillen
>
> — [github.com/amethyst/legion/blob/32df916517fa3b3bb5d827d824053bbb128…](https://github.com/amethyst/legion/blob/32df916517fa3b3bb5d827d824053bbb128a43be/Cargo.toml)

> authors = ["Thomas Gillen
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/Cargo.toml)

> bevy_ecs = "0.5.0"
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/Cargo.toml)

> legion = "0.3"
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/Cargo.toml)

> The project is now archived
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/readme.md)

> I like to think we collectively realized that speed is only one aspect of an ECS, and a rather small one at that once a baseline of performance has been established.
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/readme.md)

> Mean 147.99 us 148.08 us 148.21 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_insert/legion/report/index.html)

> Mean 513.83 us 514.46 us 515.16 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_insert/bevy/report/index.html)

> Mean 10.295 us 10.304 us 10.312 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_iter/legion/report/index.html)

> Mean 17.630 us 17.654 us 17.687 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_iter/bevy/report/index.html)

> Mean 631.69 ns 635.18 ns 639.25 ns
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/fragmented_iter/legion/report/index.html)

> Mean 1.4327 us 1.4430 us 1.4536 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/fragmented_iter/bevy/report/index.html)

> Mean 325.89 ns 326.09 ns 326.32 ns
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/fragmented_iter/hecs/report/index.html)

> Mean 408.21 us 410.82 us 413.72 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/heavy_compute/legion/report/index.html)

> Mean 1.1760 ms 1.2029 ms 1.2390 ms
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/heavy_compute/bevy/report/index.html)

> Mean 35.546 us 35.783 us 36.042 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/schedule/legion/report/index.html)

> Mean 114.88 us 117.87 us 120.85 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/schedule/bevy/report/index.html)

> Mean 2.4184 ms 2.4258 ms 2.4362 ms
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/add_remove_component/legion/report/index.html)

> Mean 1.3361 ms 1.3373 ms 1.3389 ms
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/add_remove_component/bevy/report/index.html)

> Mean 793.74 us 794.08 us 794.43 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/add_remove_component/hecs/report/index.html)

> This is the ecs_bench_suite frag_iter benchmark.
>
> — [bevy.org/news/bevy-0-5/](https://bevy.org/news/bevy-0-5/)

> The Query fetch abstraction was reworked to hoist common parts out of individual iteration, improving iterator performance on some benchmarks by ~10-20%.
>
> — [bevy.org/news/bevy-0-9/](https://bevy.org/news/bevy-0-9/)

> Some unnecessary branches were removed from our data access APIs, improving performance across most of our ECS benchmarks by ~5-20%!
>
> — [bevy.org/news/bevy-0-9/](https://bevy.org/news/bevy-0-9/)

</details>
