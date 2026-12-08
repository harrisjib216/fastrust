# shipyard (sparse-set ECS)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Entity component systems](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Sparse-set ECS; 3x faster add/remove and 8x faster fragmented iteration than bevy_ecs in a 2026 suite, but 1.8x slower plain iteration and far slower multi-component fragmented queries.

| | |
|---|---|
| **Beats** | bevy_ecs 0.19.0 used standalone with its default table storage, in Sky ECS's Compare-ECS run of August 2026; bevy_ecs 0.5 in rust-gamedev's ecs_bench_suite, last run May 2021. bevy_ecs is now 0.20.1. |
| **Claimed result** | Compare-ECS (GitHub Actions run 30705936563), median time, shipyard 0.11.5 vs bevy_ecs 0.19.0. Faster: add/remove component 1K 52.114 vs 161.564 µs, fragmented iteration 26 × 400 811.752 ns vs 6.840 µs, random access hot 10K 20.070 vs 44.372 µs and warm 100K 439.425 vs 858.468 µs, status transition 7.316 vs 30.450 µs, 6 tags 1 term 5.117 vs 30.999 µs, 16 tags 1 term 5.115 vs 197.198 µs (3.10x, 8.43x, 2.21x, 1.95x, 4.16x, 6.06x, 38.6x). Slower: prepared iteration 10K 17.336 vs 9.440 µs and 1M 1.772 ms vs 954.499 µs, individual construction 10K 1.161 ms vs 771.155 µs, spawn/despawn 1K 112.659 vs 102.800 µs, gameplay full frame 311.203 vs 201.104 µs, 6 tags 4 terms 425.192 vs 3.874 µs, 16 tags 8 terms 497.604 µs vs 410.390 ns (1.84x, 1.86x, 1.51x, 1.10x, 1.55x, 110x, 1,213x). Even on heavy compute, 3.502 vs 3.671 ms (ratios derived from page data). ecs_bench_suite, last full run, mean, shipyard 0.5 vs bevy_ecs 0.5: add/remove 120.03 µs vs 1.3373 ms, fragmented iter 74.823 ns vs 1.4430 µs, heavy compute 379.96 µs vs 1.2029 ms, simple insert 315.53 vs 514.46 µs, simple iter 24.915 vs 17.654 µs, schedule 124.34 vs 117.87 µs (11.1x, 19.3x, 3.17x and 1.63x faster; 1.41x and 1.05x slower) (ratios derived from page data) |
| **Workload** | Compare-ECS: equivalent public-API adapters per library, each using its fastest supported path. Construction of 10,000 entities one by one; spawn/despawn and add/remove of a component on 1,000 entities; random access by entity id over 10,000 (hot) and 100,000 (warm) entities; a position += velocity pass over 10,000 to 1,000,000 entities; a query over 26 archetypes of 400 entities; Sander Mertens' random-fragmentation queries over 65,536 entities with 6 to 16 tag or data component types and 1 to 8 query terms; and a 65,536-entity, 256-frame gameplay state machine. Criterion, four order rotations, single-threaded. ecs_bench_suite: 10,000 entities with four cgmath components for insert and iterate, 26 x 20 fragmented entities, three systems over 40,000 entities for schedule, 1,000 matrix inversions x100 in parallel, add/remove of a component on 10,000 entities. |
| **Metric** | time (Criterion median per iteration; mean for ecs_bench_suite) |
| **Hardware** | GitHub Actions ubuntu-24.04 hosted runner, CPU model not published (lscpu went into a 30-day artifact). ecs_bench_suite: not stated. |
| **OS** | Ubuntu 24.04 (GitHub Actions runner); not stated for ecs_bench_suite |
| **Toolchain** | Stable rustc at run time (version not in the published report), bench profile opt-level 3, lto = "fat", codegen-units = 1, criterion 0.8.2; shipyard built without its default parallel feature. ecs_bench_suite: criterion 0.3, default bench profile, rustc version not stated. |
| **Measured** | 2026-08 |
| **Last commit** | 2026-11-20 |
| **Platforms** | All Rust targets; no_std with alloc when the std feature is off; parallel iteration and workloads through rayon by default |
| **Install** | cargo add shipyard |
| **Links** | [repository](https://github.com/leudz/shipyard) · [documentation](https://docs.rs/shipyard) · [benchmark](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md) |

## Verdict

The speed is real for what sparse sets are good at: shipyard 0.11.5 added and removed components 3.1x faster than bevy_ecs 0.19.0, iterated a 26-archetype fragmented query 8.4x faster, looked entities up by id about 2x faster, and ran single-term queries over heavily fragmented entities 6x to 39x faster. But it iterated a plain two-component query 1.8x slower at every size, built entities one at a time 1.5x slower, ran the suite's full gameplay frame 1.55x slower, and every multi-term query over randomly fragmented entities took 425 to 542 µs, 4.5x to 1,200x slower than bevy_ecs. The 2021 suite showed the same split against bevy_ecs 0.5.

**Why tier B:** Compare-ECS is public, pins every library version and states its bench profile (opt-level 3, fat LTO, one codegen unit), but it is written by the author of Sky ECS, a competing library, and runs on a shared GitHub Actions runner with no CPU model or rustc version in the published report; shipyard's README publishes no numbers.

## Use it when

- Components are added and removed constantly (status effects, tags, state-machine markers): add/remove was 3.1x faster and status transitions 4.2x faster than bevy_ecs
- Queries mostly touch one component type across entities of many different shapes, where it was 6x to 39x faster on fragmented sets
- You want an ECS with its own workload scheduler outside the Bevy engine

## Skip it when

- The hot path iterates two or more components over most entities: bevy_ecs was 1.8x faster on prepared iteration and 1.55x faster on the full gameplay frame
- Queries join four or more components over entities with mixed component sets, where shipyard took 425 to 542 µs on every such row, 4.5x to 1,200x slower than bevy_ecs
- You already use Bevy: bevy_ecs offers per-component sparse-set storage for the components that are added and removed often, keeping table storage for the rest

## How it is fast

Each component type lives in its own sparse set: a paged sparse array indexed by entity id pointing into a dense array of components. Adding or removing a component touches only that one storage, with no archetype move of the entity's other components, and looking up a component by entity id is two array reads. A query over one storage walks its dense array regardless of which other components entities have, which is why fragmentation that splits archetypal tables barely affects it. Joining several storages means probing the others' sparse arrays per entity, which is what makes plain and multi-term iteration slower than an archetypal table walk.

## What it costs

- Sparse arrays are allocated in 4 KiB pages per component storage, so memory grows with the highest entity id rather than the number of components; the memory_constrained feature shrinks pages at a stated 5-10% iteration cost
- Multi-component iteration probes sparse arrays per entity instead of walking contiguous tables
- A large amount of unsafe code in storage and view internals

## Problems with the evidence

- The only current comparison is Sky ECS's Compare-ECS, written by the author of a competing ECS; its workflow calls the numbers provisional shared-runner results, not publication data.
- Every bevy_ecs component in the suite uses bevy's default table storage; bevy's opt-in sparse-set storage, its answer to add/remove-heavy components, was not measured.
- shipyard was built without its default parallel feature and all workloads but heavy compute are single-threaded, so neither library's parallel scheduling is compared.
- The 2021 ecs_bench_suite run is from an archived project, states no hardware or rustc version, and measured shipyard 0.5 and bevy_ecs 0.5; shipyard's author contributed speed-ups to its shipyard adapter in 2020.

## Evidence

<details>
<summary>43 quotes from the sources, checked 2026-12-08</summary>

> Shipyard is an Entity Component System focused on usability and speed.
>
> — [github.com/leudz/shipyard/blob/6456b063f28fa063c6384d7dc508a804a75a…](https://github.com/leudz/shipyard/blob/6456b063f28fa063c6384d7dc508a804a75a8497/README.md)

> # SparseArray uses 4KiB page size, with this feature it is lowered to 256B # The negative impact on iteration is around 5-10%
>
> — [github.com/leudz/shipyard/blob/6456b063f28fa063c6384d7dc508a804a75a…](https://github.com/leudz/shipyard/blob/6456b063f28fa063c6384d7dc508a804a75a8497/Cargo.toml)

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

> | Prepared iteration | 1M | 825.249 µs† | 850.049 µs† | 954.499 µs† | **796.771 µs**† | 1.194 ms | 1.772 ms |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Fragmented iteration | 26 × 400 | 1.045 µs | 6.854 µs | 6.840 µs | 1.125 µs | 860.278 ns | **811.752 ns** |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | 6 Tags | 1 | 4.024 µs | 38.620 µs† | 30.999 µs | 4.255 µs | **3.663 µs** | 5.117 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | 6 Tags | 4 | 442.065 ns | 3.123 µs† | 3.874 µs | 498.419 ns | **429.859 ns** | 425.192 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | 16 Tags | 1 | 246.435 µs† | 548.341 µs | 197.198 µs† | 422.379 µs† | N/A | **5.115 µs** |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | 16 Tags | 8 | 937.198 ns† | 15.260 µs | **410.390 ns**† | 1.667 µs | N/A | 497.604 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Full frame | **113.920 µs** | 138.687 µs | 201.104 µs | 134.947 µs | 177.867 µs | 311.203 µs |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Status transition | 16.199 µs | 32.444 µs | 30.450 µs | 18.488 µs | 32.629 µs | **7.316 µs** |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> | Heavy compute | 3.643 ms | 3.578 ms | 3.671 ms | **3.319 ms** | 3.580 ms | 3.502 ms |
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/benches/BENCHMARKS.md)

> bevy_ecs = "0.19.0"
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/tools/ecs-comparison/Cargo.toml)

> shipyard = { version = "0.11.5", default-features = false, features = ["std", "proc"] }
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/tools/ecs-comparison/Cargo.toml)

> #[derive(Clone, Copy, Default, bevy_ecs::prelude::Component, shipyard::Component)] pub struct Health(pub f32);
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/tools/ecs-comparison/src/common/components.rs)

> [profile.bench] opt-level = 3 lto = "fat" codegen-units = 1
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/Cargo.toml)

> runs-on: ubuntu-24.04
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/.github/workflows/benchmarks.yml)

> These are provisional shared-runner results, not publication data.
>
> — [github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e12…](https://github.com/jz315/SkyECS/blob/b55de439694b1b1e1f38e430a584326f746e1298/.github/workflows/benchmarks.yml)

> The project is now archived
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/readme.md)

> bevy_ecs = "0.5.0"
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/Cargo.toml)

> shipyard = "0.5.0"
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/Cargo.toml)

> Mean 119.61 us 120.03 us 120.49 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/add_remove_component/shipyard/report/index.html)

> Mean 1.3361 ms 1.3373 ms 1.3389 ms
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/add_remove_component/bevy/report/index.html)

> Mean 73.565 ns 74.823 ns 75.938 ns
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/fragmented_iter/shipyard/report/index.html)

> Mean 1.4327 us 1.4430 us 1.4536 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/fragmented_iter/bevy/report/index.html)

> Mean 377.78 us 379.96 us 382.28 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/heavy_compute/shipyard/report/index.html)

> Mean 1.1760 ms 1.2029 ms 1.2390 ms
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/heavy_compute/bevy/report/index.html)

> Mean 315.03 us 315.53 us 316.10 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_insert/shipyard/report/index.html)

> Mean 513.83 us 514.46 us 515.16 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_insert/bevy/report/index.html)

> Mean 24.882 us 24.915 us 24.950 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_iter/shipyard/report/index.html)

> Mean 17.630 us 17.654 us 17.687 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/simple_iter/bevy/report/index.html)

> Mean 122.08 us 124.34 us 126.69 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/schedule/shipyard/report/index.html)

> Mean 114.88 us 117.87 us 120.85 us
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/target/criterion/schedule/bevy/report/index.html)

> Dataset: 26 component types (`A(f32)` through `Z(f32)`), each with 20 entities plus a `Data(f32)` component.
>
> — [github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8…](https://github.com/rust-gamedev/ecs_bench_suite/blob/9b4c98d00c5c4552bf8bd8118eee9bb7bae3b2ff/readme.md)

</details>
