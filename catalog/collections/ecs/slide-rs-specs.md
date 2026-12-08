# specs (parallel ECS with bitset joins)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Entity component systems](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Parallel ECS with per-component storages joined by hierarchical bitsets; 15x faster add/remove than bevy_ecs 0.5 in 2021, but slower at insert, iteration and scheduling, and unmeasured since.

| | |
|---|---|
| **Beats** | bevy_ecs 0.5 (April 2021) with its default table storage, in rust-gamedev's ecs_bench_suite, last run May 2021. bevy_ecs is now 0.20.1, and no later benchmark includes specs. |
| **Claimed result** | ecs_bench_suite, last full run, mean, specs 0.16.1 vs bevy_ecs 0.5: add/remove component 89.799 µs vs 1.3373 ms, heavy compute 505.03 µs vs 1.2029 ms (14.9x and 2.38x faster); simple insert 1.0300 ms vs 514.46 µs, simple iter 25.058 vs 17.654 µs, schedule 161.04 vs 117.87 µs (2.00x, 1.42x and 1.37x slower); fragmented iter 1.4141 vs 1.4430 µs (even) (ratios derived from page data) |
| **Workload** | ecs_bench_suite: insert 10,000 entities with Transform (mat4x4), Position, Rotation and Velocity (cgmath vec3); iterate them adding velocity to position on one core; iterate a Data component across 26 component combinations of 20 entities; run three systems that swap component values over 40,000 entities on a multi-core CPU; invert a 4x4 matrix 100 times for each of 1,000 entities in parallel (par_join); add then remove a component on 10,000 entities. Every specs component uses VecStorage; every bevy component uses the default table storage. |
| **Metric** | time (Criterion mean per iteration) |
| **Toolchain** | criterion 0.3 via cargo bench, default bench profile (no LTO); rustc version not stated |
| **Measured** | 2021-05-05 |
| **Last commit** | 2024-06-07 |
| **Platforms** | Any Rust target with std; parallel dispatch through rayon by default; MSRV 1.70 |
| **Install** | cargo add specs |
| **Links** | [repository](https://github.com/slide-rs/specs) · [documentation](https://docs.rs/specs) · [benchmark](https://github.com/rust-gamedev/ecs_bench_suite/tree/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff) |

## Verdict

In the last independent comparison that included it, specs 0.16 beat bevy_ecs 0.5 only at adding and removing a component (14.9x) and at a parallel heavy-compute pass (2.4x). It was 2.0x slower at inserting entities, 1.4x slower at single-core iteration and system scheduling, and level on fragmented iteration, so 'high performance' holds only for add/remove-heavy work. The numbers are from May 2021 against a bevy_ecs that has had 15 releases since, and specs itself has not released since 0.20.0 in 2023.

**Why tier B:** ecs_bench_suite is public and multi-library, created by legion's author with the specs adapter contributed separately, so it is independent of specs's maintainers; no run states the hardware or rustc version.

## Use it when

- You maintain a codebase built on specs (for example an Amethyst-era game) and it meets your needs
- Components are added and removed far more often than they are iterated, and you want to choose a storage per component

## Skip it when

- Iteration, insertion or scheduling dominates: bevy_ecs 0.5 was already 1.4x to 2.0x faster in 2021
- Starting new work: specs has not released since 2023, and maintained options such as bevy_ecs, hecs and shipyard have current benchmarks
- You want add/remove speed inside Bevy: bevy_ecs's opt-in sparse-set component storage targets the same case

## How it is fast

Each component type has its own storage (Vec, dense Vec, HashMap, BTreeMap or a zero-sized null storage) plus a hierarchical bitset of which entities have it. Adding or removing a component sets one bit and writes one slot, with no move of the entity's other components, which is where the 15x add/remove lead comes from. Queries AND the bitsets of the joined storages and then index each storage, which is flexible but does more work per entity than walking an archetype's contiguous columns; systems declare their reads and writes so the shred dispatcher can run non-conflicting ones in parallel.

## What it costs

- Components must implement Component and pick a storage type, more boilerplate than hecs or bevy_ecs
- Bitset joins are slower than archetypal iteration for queries over many entities
- Development has slowed: no release since 2023

## Problems with the evidence

- The only multi-library numbers are from May 2021 against bevy_ecs 0.5; bevy_ecs is now 0.20.1, and its release notes since report ECS speed-ups such as 0.9's 10-20% iterator and 5-20% data-access improvements.
- The bevy adapter used default table storage for the component it adds and removes; bevy_ecs 0.5 already offered sparse-set storage for that case, so the 14.9x add/remove gap is against bevy's slower option.
- No run of the suite records its CPU, OS or rustc version, and the suite is archived.
- Measured specs 0.16.1; specs 0.20.0 is current, and no later benchmark includes it.
- Microbenchmarks of single operations on 1,000 to 40,000 entities; no whole-game workload.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> * high performance for real-world applications
>
> — [github.com/slide-rs/specs/blob/d303a8efca9077debc4f0f9c25bce62c855b…](https://github.com/slide-rs/specs/blob/d303a8efca9077debc4f0f9c25bce62c855bbe7d/README.md)

> contains 5 different storages for components, which can be extended by the user
>
> — [github.com/slide-rs/specs/blob/d303a8efca9077debc4f0f9c25bce62c855b…](https://github.com/slide-rs/specs/blob/d303a8efca9077debc4f0f9c25bce62c855bbe7d/README.md)

> bevy_ecs = "0.5.0"
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/Cargo.toml)

> specs = {version = "0.16.1", features = ["serde"] }
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/Cargo.toml)

> The project is now archived
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/readme.md)

> #[storage(VecStorage)]
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/src/specs/add_remove.rs)

> self.0.entity_mut(*entity).insert(B(0.0));
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/src/bevy/add_remove.rs)

> Mean 89.439 us 89.799 us 90.165 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/add_remove_component/specs/report/index.html)

> Mean 1.3361 ms 1.3373 ms 1.3389 ms
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/add_remove_component/bevy/report/index.html)

> Mean 484.55 us 505.03 us 525.84 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/heavy_compute/specs/report/index.html)

> Mean 1.1760 ms 1.2029 ms 1.2390 ms
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/heavy_compute/bevy/report/index.html)

> Mean 1.0297 ms 1.0300 ms 1.0303 ms
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_insert/specs/report/index.html)

> Mean 513.83 us 514.46 us 515.16 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_insert/bevy/report/index.html)

> Mean 25.025 us 25.058 us 25.097 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_iter/specs/report/index.html)

> Mean 17.630 us 17.654 us 17.687 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_iter/bevy/report/index.html)

> Mean 155.75 us 161.04 us 166.97 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/schedule/specs/report/index.html)

> Mean 114.88 us 117.87 us 120.85 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/schedule/bevy/report/index.html)

> Mean 1.4099 us 1.4141 us 1.4211 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/fragmented_iter/specs/report/index.html)

> Mean 1.4327 us 1.4430 us 1.4536 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/fragmented_iter/bevy/report/index.html)

> If developers know that they want to add/remove a component at high frequencies, they can set the storage to "sparse set"
>
> — [bevy.org/news/bevy-0-5/](https://bevy.org/news/bevy-0-5/)

> The Query fetch abstraction was reworked to hoist common parts out of individual iteration, improving iterator performance on some benchmarks by ~10-20%.
>
> — [bevy.org/news/bevy-0-9/](https://bevy.org/news/bevy-0-9/)

> Some unnecessary branches were removed from our data access APIs, improving performance across most of our ECS benchmarks by ~5-20%!
>
> — [bevy.org/news/bevy-0-9/](https://bevy.org/news/bevy-0-9/)

</details>
