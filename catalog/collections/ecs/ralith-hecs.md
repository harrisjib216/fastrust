# hecs (archetypal ECS library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Entity component systems](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Minimal archetypal ECS world; 1.1x-7.9x faster than bevy_ecs on construction, entity operations, random access and iteration in a 2026 suite, but slower on most fragmented queries.

| | |
|---|---|
| **Beats** | bevy_ecs 0.19.0 used standalone, in Sky ECS's Compare-ECS run of August 2026; bevy_ecs 0.5 in rust-gamedev's ecs_bench_suite, last run May 2021. bevy_ecs is now 0.20.1 and has not been measured against hecs since. |
| **Claimed result** | Compare-ECS (GitHub Actions run 30705936563), median time, hecs 0.11.0 vs bevy_ecs 0.19.0: individual construction 10K 552.600 vs 771.155 µs, bulk construction 10K 63.621 vs 504.789 µs, spawn/despawn 1K 44.792 vs 102.800 µs, add/remove component 1K 109.202 vs 161.564 µs, random access hot 10K 16.147 vs 44.372 µs and warm 100K 293.978 vs 858.468 µs, prepared iteration 10K 7.770 vs 9.440 µs, 100K 78.275 vs 94.956 µs and 1M 850.049 vs 954.499 µs, gameplay full frame 138.687 vs 201.104 µs (1.40x, 7.93x, 2.30x, 1.48x, 2.75x, 2.92x, 1.21x, 1.21x, 1.12x, 1.45x faster); even on fragmented iteration 26 × 400 (6.854 vs 6.840 µs) and heavy compute (3.578 vs 3.671 ms). Slower on random fragmentation: 6 data components 1 term 80.358 vs 55.728 µs, 16 components 4 terms 238.301 vs 102.557 µs, 16 tags 1 term 548.341 vs 197.198 µs, 16 tags 8 terms 15.260 µs vs 410.390 ns (1.44x, 2.32x, 2.78x, 37x slower) (ratios derived from page data). ecs_bench_suite, last full run, mean, hecs 0.5 vs bevy_ecs 0.5: simple insert 428.20 vs 514.46 µs, simple iter 13.440 vs 17.654 µs, fragmented iter 326.09 ns vs 1.4430 µs, heavy compute 569.21 µs vs 1.2029 ms, add/remove 794.08 µs vs 1.3373 ms (1.20x, 1.31x, 4.43x, 2.11x, 1.68x) (ratios derived from page data) |
| **Workload** | Compare-ECS: equivalent public-API adapters per library, each using its fastest supported path. Construction of 10,000 entities one by one and from four component columns; spawn/despawn and add/remove of a component on 1,000 entities; random access by entity id over 10,000 (hot) and 100,000 (warm) entities; a position += velocity pass over 10,000 to 1,000,000 entities with a prepared query; a query over 26 archetypes of 400 entities; Sander Mertens' random-fragmentation queries over 65,536 entities with 6 to 16 tag or data component types and 1 to 8 query terms; and a 65,536-entity, 256-frame gameplay state machine. Criterion, four order rotations, single-threaded. ecs_bench_suite: 10,000 entities with four cgmath components for insert and iterate, 26 x 20 fragmented entities, 1,000 matrix inversions x100 in parallel, add/remove of a component on 10,000 entities. |
| **Metric** | time (Criterion median per iteration; mean for ecs_bench_suite) |
| **Hardware** | GitHub Actions ubuntu-24.04 hosted runner, CPU model not published (lscpu went into a 30-day artifact). ecs_bench_suite: not stated. |
| **OS** | Ubuntu 24.04 (GitHub Actions runner); not stated for ecs_bench_suite |
| **Toolchain** | Stable rustc at run time (version not in the published report), bench profile opt-level 3, lto = "fat", codegen-units = 1, criterion 0.8.2. ecs_bench_suite: criterion 0.3, default bench profile, rustc version not stated. |
| **Measured** | 2026-08 |
| **Last commit** | 2026-11-11 |
| **Platforms** | All Rust targets; no_std with alloc when the default std feature is off; MSRV 1.81 |
| **Install** | cargo add hecs |
| **Links** | [repository](https://github.com/Ralith/hecs) · [documentation](https://docs.rs/hecs) · [benchmark](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md) |

## Verdict

In the most recent independent comparison, hecs 0.11.0 beat bevy_ecs 0.19.0 on entity construction (1.4x one at a time, 7.9x in bulk), spawn/despawn (2.3x), add/remove (1.5x), random access by entity id (2.7x to 2.9x), dense iteration (1.1x to 1.2x) and a full gameplay frame (1.45x), and tied on 26-archetype fragmented iteration and heavy compute. It lost 18 of the 20 random-fragmentation query rows, by up to 2.8x on single-component queries and 37x on an eight-tag query over 16 tag types, where bevy's cached query state pays off. The 2021 suite had hecs ahead of bevy_ecs 0.5 on every shared row.

**Why tier B:** Compare-ECS is public, pins every library version and states its bench profile (opt-level 3, fat LTO, one codegen unit), but it is written by the author of Sky ECS, a competing library, and runs on a shared GitHub Actions runner with no CPU model or rustc version in the published report; hecs's authors publish no numbers of their own.

## Use it when

- You want an ECS world as a library inside your own game loop or simulation, without adopting Bevy's App, scheduler and plugins
- Workloads dominated by spawning, despawning, inserting and removing components, or looking up components by entity id, where hecs was 1.5x to 2.9x faster than bevy_ecs
- no_std targets with an allocator

## Skip it when

- You need system scheduling, parallel execution of systems, change detection, events or relationships: bevy_ecs ships these and hecs leaves them to you
- Queries routinely match many archetypes (lots of tag or marker components): bevy_ecs was faster in 18 of 20 random-fragmentation rows
- You are already inside a Bevy app: the dense-iteration gap was 1.1x to 1.2x, not enough to run a second ECS beside Bevy's

## How it is fast

Entities with the same set of components share an archetype, and each archetype stores one dense column per component type, so a query walks contiguous arrays and skips archetypes that lack a component. There is no scheduler, change-detection ticks or system parameter machinery in the way: hecs is a data structure you query from ordinary code, and bulk spawns from column batches avoid per-entity archetype lookups. bevy_ecs's per-query cached state, which hecs's PreparedQuery only partly matches, is why bevy pulls ahead once many archetypes match a query.

## What it costs

- No systems, scheduler, events or change detection: you write those or go without
- Archetypal storage makes adding or removing a component move the entity's other components to a new table
- unsafe code in storage and query internals; 0.11.2 fixed undefined behavior reachable from a panicking component Drop

## Problems with the evidence

- The only current comparison is Sky ECS's Compare-ECS, written by the author of a competing ECS; its workflow itself calls the numbers provisional shared-runner results, not publication data, and marks several hecs and bevy cells as noisy.
- Adapters use each library's fastest path, which is not always the same API: at 1M entities the hecs adapter updates matching archetype columns directly, while the bevy adapter iterates a QueryState with change detection.
- Measured hecs 0.11.0 and bevy_ecs 0.19.0; hecs 0.11.1 has since optimized QueryIter::fold and bevy_ecs is at 0.20.1, so both have moved.
- ecs_bench_suite is archived; its last full run (May 2021, bevy_ecs 0.5, hecs 0.5) states no hardware or rustc version, and bevy_ecs has been rewritten in parts since.
- All single-threaded except heavy compute; no parallel query or scheduling comparison against bevy_ecs exists for current versions.

## Evidence

<details>
<summary>42 quotes from the sources, checked 2026-12-08</summary>

> hecs provides a high-performance, minimalist entity-component-system (ECS) world. It is a library, not a framework.
>
> — [github.com/Ralith/hecs/blob/d0816c9be21fd0b4bb68f161ef91c417d222251…](https://github.com/Ralith/hecs/blob/d0816c9be21fd0b4bb68f161ef91c417d2222513/README.md)

> Sky ECS is a very fast Entity Component System (ECS) library for Rust
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/README.md)

> Compare-ECS measures six ECS libraries through equivalent public APIs. Each formal adapter uses the fastest supported path certified for that workload.
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> [GitHub Actions run 30705936563](https://github.com/jz315/SkyECS/actions/runs/30705936563)
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Test | Scale / Mode | Sky | hecs | Bevy | Flecs C | FreeCS | Shipyard |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Entity construction | Individual 10K | **275.942 µs**† | 552.600 µs† | 771.155 µs† | 698.128 µs | 829.703 µs† | 1.161 ms |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Entity construction | Bulk construction 10K | **42.712 µs**† | 63.621 µs† | 504.789 µs | 84.409 µs | 323.161 µs† | 466.833 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Entity operations | Spawn/despawn 1K | **41.540 µs** | 44.792 µs | 102.800 µs | 68.277 µs | 110.843 µs | 112.659 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Entity operations | Add/remove component 1K | 88.204 µs | 109.202 µs | 161.564 µs | 119.973 µs | 224.711 µs | **52.114 µs** |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | EntityId random access | Hot 10K | 16.445 µs | **16.147 µs** | 44.372 µs | 37.982 µs | 23.881 µs | 20.070 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | EntityId random access | Warm 100K | 303.143 µs | **293.978 µs** | 858.468 µs | 670.284 µs | 445.330 µs | 439.425 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Prepared iteration | 10K | 7.755 µs | 7.770 µs | 9.440 µs | **7.690 µs** | 11.819 µs | 17.336 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Prepared iteration | 100K | 77.338 µs | 78.275 µs | 94.956 µs | **75.214 µs** | 119.823 µs | 173.370 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Prepared iteration | 1M | 825.249 µs† | 850.049 µs† | 954.499 µs† | **796.771 µs**† | 1.194 ms | 1.772 ms |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Fragmented iteration | 26 × 400 | 1.045 µs | 6.854 µs | 6.840 µs | 1.125 µs | 860.278 ns | **811.752 ns** |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | 16 Tags | 1 | 246.435 µs† | 548.341 µs | 197.198 µs† | 422.379 µs† | N/A | **5.115 µs** |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | 16 Tags | 8 | 937.198 ns† | 15.260 µs | **410.390 ns**† | 1.667 µs | N/A | 497.604 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | 6 Components | 1 | 44.729 µs | 80.358 µs | 55.728 µs | **42.381 µs** | 51.258 µs | 46.727 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | 16 Components | 4 | **92.601 µs**† | 238.301 µs† | 102.557 µs | 100.671 µs† | N/A | 458.649 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Full frame | **113.920 µs** | 138.687 µs | 201.104 µs | 134.947 µs | 177.867 µs | 311.203 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Heavy compute | 3.643 ms | 3.578 ms | 3.671 ms | **3.319 ms** | 3.580 ms | 3.502 ms |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> hecs = "0.11.0" bevy_ecs = "0.19.0"
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/tools/ecs-comparison/Cargo.toml)

> [profile.bench] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/Cargo.toml)

> runs-on: ubuntu-24.04
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/.github/workflows/benchmarks.yml)

> These are provisional shared-runner results, not publication data.
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/.github/workflows/benchmarks.yml)

> let archetypes = matching_archetypes(&world, VERY_LARGE_ITERATION_ENTITY_COUNT);
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/tools/ecs-comparison/src/hecs/dense_iteration.rs)

> for (mut pos, vel) in query.iter_mut(&mut world) {
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/tools/ecs-comparison/src/bevy/dense_iteration.rs)

> The project is now archived
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/readme.md)

> bevy_ecs = "0.5.0"
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/Cargo.toml)

> hecs = { version = "0.5", features = ["column-serialize", "row-serialize"] }
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/Cargo.toml)

> Mean 427.85 us 428.20 us 428.66 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_insert/hecs/report/index.html)

> Mean 513.83 us 514.46 us 515.16 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_insert/bevy/report/index.html)

> Mean 13.431 us 13.440 us 13.449 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_iter/hecs/report/index.html)

> Mean 17.630 us 17.654 us 17.687 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_iter/bevy/report/index.html)

> Mean 325.89 ns 326.09 ns 326.32 ns
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/fragmented_iter/hecs/report/index.html)

> Mean 1.4327 us 1.4430 us 1.4536 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/fragmented_iter/bevy/report/index.html)

> Mean 546.48 us 569.21 us 591.34 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/heavy_compute/hecs/report/index.html)

> Mean 1.1760 ms 1.2029 ms 1.2390 ms
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/heavy_compute/bevy/report/index.html)

> Mean 793.74 us 794.08 us 794.43 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/add_remove_component/hecs/report/index.html)

> Mean 1.3361 ms 1.3373 ms 1.3389 ms
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/add_remove_component/bevy/report/index.html)

> Optimized `QueryIter::fold`, dramatically improving performance for many iterator methods
>
> — [github.com/Ralith/hecs/blob/d0816c9be21fd0b4bb68f161ef91c417d222251…](https://github.com/Ralith/hecs/blob/d0816c9be21fd0b4bb68f161ef91c417d2222513/CHANGELOG.md)

> A panic in a component's `Drop` implementation could lead to undefined behavior
>
> — [github.com/Ralith/hecs/blob/d0816c9be21fd0b4bb68f161ef91c417d222251…](https://github.com/Ralith/hecs/blob/d0816c9be21fd0b4bb68f161ef91c417d2222513/CHANGELOG.md)

</details>
