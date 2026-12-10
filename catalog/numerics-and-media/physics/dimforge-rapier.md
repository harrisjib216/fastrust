# Rapier (2D and 3D rigid-body physics)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Physics engines](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Dimforge's pure-Rust 2D/3D physics engine; 5-8x faster than nphysics in 2020, but trails Box2D v3 on most 2D scenes and Box3D on some 3D ones.

| | |
|---|---|
| **Beats** | nphysics, Dimforge's earlier pure-Rust engine and the Rust default before 2020, and C/C++ engines through bindings: PhysX 4 (physx crate) and Box2D 2.x (wrapped2d crate) in the 2020 launch benchmark; Box2D v3.1, Jolt 5.5 and Box3D through Godot 4.7 addons in 2026 |
| **Claimed result** | Launch post (August 2020), one thread, numbers in charts only: 'Rapier runs 5 to 8 times faster than nphysics', close to PhysX's CPU version and 'slightly faster than Box2D'; 'PhysX and Rapier are both 4 to 8 times faster than nphysics'. 2026 Godot suite, Rapier 0.35 through Godot 4.7 addons, p50 step time on an Apple M1: 2D pyramid Rapier2D 20.0 ms vs Box2D v3.1 21.3 ms (Box2D unstable), smash 11.9 vs 11.6 ms, mixed pile 9.3 vs 6.7 ms, query storm 6.2 vs 4.6 ms, joint grid 10.2 vs 4.9 ms (Box2D unstable); 3D query storm Rapier3D 5.9 ms vs Jolt 26.4 ms vs Box3D 6.7 ms, pyramid 14.6 vs 26.9 vs 13.5 ms, mixed pile 11.3 vs 13.7 vs 9.7 ms, joint grid 8.9 ms vs Jolt never finishing vs Box3D 10.3 ms (unstable), smash 19.1 vs 12.1 vs 9.6 ms. Rapier2D trails Box2D by 1.02x to 2.06x on four scenes; Rapier3D leads Jolt 4.46x on queries and trails Box3D 1.99x on smash. Rapier driven directly by the Balaur engine on the same scenes and machine: 2D pyramid 7.02 ms vs 20.03 ms through Godot |
| **Workload** | 2020: single-threaded stress scenes of 3,000 to 28,840 bodies or joints (stacked balls, falling boxes, box pyramids, a trimesh floor, a KEVA plank tower, ball, fixed, revolute and prismatic joint chains), 16 ms timestep, 4 velocity iterations for Rapier, nphysics and Box2D vs PhysX's default 1 velocity and 4 position iterations. 2026: six Godot scenes (a 10,000-body 2D or 3,795-body 3D box pyramid, a 5,000-shape mixed pile, a 5,000-body joint grid, a 5,001-body smash, a query storm of 2,000 bodies and about 900 queries per tick, an 8,000-body drop), 300 timed steps at 60 Hz, each engine multithreaded as its Godot addon ships. |
| **Metric** | time per physics step (lower is better); p50 in the 2026 suite |
| **Hardware** | 2020: AMD Ryzen 9 3900X (Ubuntu) and Intel Core i7-7920HQ MacBook Pro; 2026: Apple M1, 8 cores |
| **OS** | 2020: Ubuntu and macOS; 2026: macOS (Darwin 25.6.0) |
| **Toolchain** | 2020: rustc 1.46.0-nightly, --release, simd-nightly feature, codegen-units = 1; 2026: Godot 4.7-stable with prebuilt release addons (godot-rapier on Rapier 0.35, godot-box2d-v3 on Box2D v3.1, godot-box3d 0.2.4, Godot's built-in Jolt 5.5.0); rustc not stated |
| **Measured** | 2026-08 |
| **Last commit** | 2026-10-10 |
| **Platforms** | Any Rust target including wasm32; f32 and f64 crates for 2D and 3D; 4-lane SIMD batching always on (8 lanes opt-in for f32 on AVX targets); optional parallel feature through rayon; C, Python and JavaScript bindings and the bevy_rapier plugin |
| **Install** | cargo add rapier3d (or rapier2d, rapier2d-f64, rapier3d-f64; bevy_rapier3d or bevy_rapier2d in Bevy) |
| **Links** | [repository](https://github.com/dimforge/rapier) · [documentation](https://docs.rs/rapier3d) · [benchmark](https://godot.rapier.rs/blog/v0-35-0) |

## Verdict

The 2020 launch claim that Rapier is 5 to 8 times faster than nphysics, close to PhysX's CPU version and slightly faster than Box2D held in single-threaded runs, but the data was published only as charts, and nphysics has not had a release since 2021. Against current engines, most side-by-side numbers come from the Godot Rapier maintainer's suite: Rapier2D was slower than Box2D v3.1 on four of five 2D scenes, by 1.02x to 1.38x on the three where Box2D stayed stable, and Rapier3D was fastest on queries (4.46x ahead of Jolt) and on the joint grid, where the others failed, but behind Box3D on the pyramid, pile and smash scenes, by 1.99x on smash. Those times run through Godot addons, and the Balaur engine, which drives Rapier directly, ran the same 2D scenes in a fifth to two-thirds of the time, so they say little about the engines alone. An unaffiliated 2026 test of Rapier 0.21's WASM build under Node put it level with Jolt and ahead of PhysX on a 122-body scene once the world was scaled to decimetres (4.26 against 4.14 and 5.29 ms per step), but at 78.8 ms per step in metres.

**Why tier B:** The 2020 benchmark states rustc, flags, CPUs and solver settings and its code shipped in the repository, but the results are chart images and the multi-engine harness and results server are gone. The 2026 suite is public and runnable with committed addon builds and an Apple M1 stated, but it is single runs by the Godot Rapier maintainer, measured through Godot, and its four published versions disagree (Rapier3D smash at 12 ms in one, 19.1 ms in another). An independent October 2026 spike by Composo (DishwasherBench), which builds none of the engines, times Rapier against Jolt, PhysX and MuJoCo with machine, Node and package versions stated and its scripts published, though only as WASM builds of an older Rapier.

## Use it when

- You need 2D or 3D rigid-body physics in pure Rust, including wasm32 and cross-platform deterministic builds, without linking C++.
- Your scene is joint-heavy or query-heavy: in the 2026 Godot suite Rapier3D led on the query storm and joint grid, and Rapier was the only engine that kept every scene stable.
- Cores are shared with the rest of the game: in the Godot runs Rapier used fewer cores than Box2D and Jolt for similar step times, often about half.

## Skip it when

- You build a 2D game dominated by piles or many queries and can link C: Box2D v3 was 1.37x to 1.38x faster on those Godot scenes.
- Large 3D impact scenes dominate and you can use Box3D or Jolt, which ran the smash scene 1.99x and 1.58x faster.

## How it is fast

Rapier stores bodies, colliders and contacts in flat, non-generic arenas and solves contacts in SIMD batches, four contact manifolds per instruction (eight with the opt-in wide feature), grouped so that no two constraints in a batch touch the same body. The parallel feature spreads the broad phase, narrow phase and solver over rayon, with intra-island parallelism and persistent graph coloring added in 2026. nphysics was generic over its scalar type and solved constraints with scalar code.

## What it costs

- Pre-1.0 (0.36) with frequent breaking releases.
- The parallel feature pulls in rayon; on hybrid-core CPUs the README advises a dedicated thread pool sized to the performance cores.
- Integration layers (bevy_rapier, Godot addons) copy state between Rapier's world and the host engine; the Godot Rapier docs say this sync usually takes as long as the physics step itself.

## Problems with the evidence

- The 2020 numbers are chart images, single-threaded, against PhysX 4 and Box2D 2.x; PhysX ran with its default iteration counts, not Rapier's, and the multi-engine harness and the benchmarks.dimforge.com results server are no longer available.
- The 2026 numbers are from the Godot Rapier maintainer, through Godot addons; the Balaur engine, which drives Rapier directly, ran the same 2D pyramid in 7.02 ms against 20.03 ms through Godot, so integration overhead is a large part of every figure, for Box2D, Jolt and Box3D too.
- The suite was published four times (repository report, blog, forum post, docs page) with different numbers for the same scenes: Rapier2D's pyramid ranges from 15.6 ms to 20.0 ms, and Rapier beat Box2D on the 2D smash in one version and lost in another.
- Box2D's pyramid and joint-grid times and Box3D's joint-grid time come from runs that went unstable, so they are not comparable.
- Dimforge's Q3 2026 report says Rapier was up to 2x faster single-threaded and 4x multi-threaded after its parallelism rework, and that its pull request compares Rapier with Box2D, Box3D, Jolt and Avian, but only before-and-after charts are published.
- In October 2026 Composo's DishwasherBench spike, unaffiliated with any engine, ran Rapier 0.21's WASM build (rapier3d-compat) single-threaded under Node 20 on an Apple M3 Pro against Jolt 1.1.0, PhysX 5.11 and MuJoCo 3.15 WASM builds: with all 122 bodies of a dish-rack load awake at 1/240 s, the best mean step was 4.26 ms for Rapier scaled to decimetres against 4.14 ms for Jolt, 5.29 ms for PhysX and 6.72 ms for MuJoCo, and 0.606 against 0.351, 0.540 and 0.516 ms with twelve plates, but Rapier in metres took 78.8 ms (one run); another job shared the machine and Rapier 0.21 is many releases old.

## Evidence

<details>
<summary>48 quotes from the sources, checked 2026-12-10</summary>

> Announcing the Rapier physics engine August 25, 2020
>
> — [dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine](https://dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine)

> Rapier runs 5 to 8 times faster than nphysics
>
> — [dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine](https://dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine)

> making it close to the performance of (the CPU version of) NVidia PhysX and slightly faster than Box2D
>
> — [dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine](https://dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine)

> PhysX and Rapier are both 4 to 8 times faster than nphysics
>
> — [dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine](https://dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine)

> When targeting the Ryzen 9 CPU, Rapier ends up being slightly faster in several cases. However, when targeting the Intel CPU PhysX ends up being slightly faster than Rapier.
>
> — [dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine](https://dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine)

> Rapier is generally slightly faster than Box2d in these benchmarks, especially when joints are involved.
>
> — [dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine](https://dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine)

> rustc 1.46.0-nightly
>
> — [dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine](https://dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine)

> codegen-units = 1
>
> — [dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine](https://dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine)

> 4 for Rapier, nphysics, and Box2D. 1 for PhysX.
>
> — [dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine](https://dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine)

> In this benchmark we don't use multithreading.
>
> — [dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine](https://dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine)

> equipped with an AMD Ryzen 9 3900X CPU, 3.8GHz.
>
> — [dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine](https://dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine)

> equipped with an Intel Core i7 7920HQ, 3.1GHz.
>
> — [dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine](https://dimforge.com/blog/2020/08/25/announcing-the-rapier-physics-engine)

> Godot Rapier now runs on Rapier 0.35
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> Rapier is the only engine that keeps every scene stable: Box2D collapses the pyramid and blows the joints apart, those are marked as unstable.
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> 20.0 ms 1.8 cores 21.3 ms 3.8 cores unstable 147 ms 1.2 cores
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> 11.9 ms 2.1 cores 11.6 ms 3.8 cores 55.1 ms 1.3 cores
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> 9.3 ms 1.7 cores 6.7 ms 2.9 cores 71.1 ms 1.3 cores
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> 6.2 ms 1.2 cores 4.6 ms 1.6 cores 57.2 ms 1.1 cores
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> 10.2 ms 1.5 cores 4.9 ms 2.6 cores unstable unstable never finishes
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> Smash Box2D Rapier2D 1.02x Godot Physics 4.76x Mixed shape pile Box2D Rapier2D 1.38x Godot Physics 10.60x Query storm Box2D Rapier2D 1.37x Godot Physics 12.56x Joint grid Box2D Rapier2D 2.06x
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> 5.9 ms 1.0 cores 26.4 ms 1.1 cores 6.7 ms 1.1 cores 73.3 ms 1.0 cores
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> 14.6 ms 2.8 cores 26.9 ms 4.7 cores 13.5 ms 2.7 cores 48.0 ms 1.4 cores
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> 11.3 ms 2.1 cores 13.7 ms 3.6 cores 9.7 ms 2.4 cores 84.9 ms 1.7 cores
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> 8.9 ms 1.7 cores unstable never finishes 10.3 ms 1.8 cores unstable 26.1 ms 1.2 cores
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> 19.1 ms 2.8 cores 12.1 ms 5.0 cores 9.6 ms 2.9 cores 100 ms 1.3 cores
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> Query storm Rapier3D Box3D 1.12x Jolt 4.46x Godot Physics 12.35x
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> Smash Box3D Jolt 1.26x Rapier3D 1.99x Godot Physics 10.40x
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> Unstable runs, whose times are not comparable: Box3D on the joint grid (infinite displacement). Jolt does not finish the joint grid within 60 s
>
> — [godot.rapier.rs/blog/v0-35-0](https://godot.rapier.rs/blog/v0-35-0)

> p50 physics step time on the same scenes, release builds, Godot 4.7, M1, rendering excluded.
>
> — [godot.rapier.rs/docs/documentation/performance](https://godot.rapier.rs/docs/documentation/performance)

> Box pyramid (10k bodies 2D) 15.6 ms 17.0 ms 20.6 ms 25.1 ms
>
> — [godot.rapier.rs/docs/documentation/performance](https://godot.rapier.rs/docs/documentation/performance)

> This usually is the bottleneck and takes same amount of time as much as the step function.
>
> — [godot.rapier.rs/docs/documentation/performance](https://godot.rapier.rs/docs/documentation/performance)

> Smash Rapier 1.13x faster , 2.0x fewer cores
>
> — [forum.godotengine.org/t/physics-engine-comparison-rapier-vs-godot-v…](https://forum.godotengine.org/t/physics-engine-comparison-rapier-vs-godot-vs-box2d-3d-vs-jolt/142786)

> 12 ms 2.9 cores 11 ms 5.0 cores 17 ms 1.0 cores
>
> — [forum.godotengine.org/t/physics-engine-comparison-rapier-vs-godot-v…](https://forum.godotengine.org/t/physics-engine-comparison-rapier-vs-godot-vs-box2d-3d-vs-jolt/142786)

> Godot 4.7-stable (official) · 300 timed steps · 60 Hz · single run · lower is better.
>
> — [github.com/Ughuuu/benchmarks-repo/blob/8576d5c000950e0a8d6899033ef8…](https://github.com/Ughuuu/benchmarks-repo/blob/8576d5c000950e0a8d6899033ef89deba36ae71f/docs/REPORT.md)

> Compares Godot physics extensions on the same scenes, in the same engine build, measured the same way.
>
> — [github.com/Ughuuu/benchmarks-repo/blob/8576d5c000950e0a8d6899033ef8…](https://github.com/Ughuuu/benchmarks-repo/blob/8576d5c000950e0a8d6899033ef89deba36ae71f/README.md)

> 7.02 ms 20.03 ms 21.33 ms 147.26 ms
>
> — [balaurengine.org/docs/benchmarks](https://balaurengine.org/docs/benchmarks)

> 2.20 ms 10.16 ms 4.93 ms
>
> — [balaurengine.org/docs/benchmarks](https://balaurengine.org/docs/benchmarks)

> 4.23 ms 6.25 ms 4.56 ms 57.24 ms
>
> — [balaurengine.org/docs/benchmarks](https://balaurengine.org/docs/benchmarks)

> Balaur c862aad11 against Godot 4.7-stable (official) on Apple M1, 8 cores, Darwin 25.6.0, 2026-09-06.
>
> — [balaurengine.org/docs/benchmarks](https://balaurengine.org/docs/benchmarks)

> Overall, this makes Rapier up to 2x faster than before single-threaded, and up to 4x faster than before multi-threaded (measured on my M4 Max MacBook Pro with 8 worker threads).
>
> — [dimforge.com/blog/2026/10/25/dimforge-Q3-technical-report](https://dimforge.com/blog/2026/10/25/dimforge-Q3-technical-report)

> Note that the performance graphs from that PR involve the version of the physics engines at that time, early August 2026.
>
> — [dimforge.com/blog/2026/10/25/dimforge-Q3-technical-report](https://dimforge.com/blog/2026/10/25/dimforge-Q3-technical-report)

> SIMD-batched constraint solving and contact processing are always on: the solver processes 4 contact manifolds per instruction
>
> — [github.com/dimforge/rapier/blob/475caa3ff4646fd9a796b67d14116256f49…](https://github.com/dimforge/rapier/blob/475caa3ff4646fd9a796b67d14116256f4962bc7/README.md)

> Date: 2026-10-08. Machine: MacBook Pro, Apple M3 Pro, macOS 14.7.6, Node 20, on mains power.
>
> — [raw.githubusercontent.com/composo-ai/DishwasherBench/99b974aa78a43b…](https://raw.githubusercontent.com/composo-ai/DishwasherBench/99b974aa78a43b61e4dd73242fb64d464121e51c/spikes/rigid-body/RESULTS.md)

> Package versions pinned in package.json: rapier3d-compat / deterministic-compat / simd-compat 0.21.0, jolt-physics 1.1.0, @mujoco/mujoco 3.15.0, physx-js-webidl 2.8.0 (PhysX 5.11.0).
>
> — [raw.githubusercontent.com/composo-ai/DishwasherBench/99b974aa78a43b…](https://raw.githubusercontent.com/composo-ai/DishwasherBench/99b974aa78a43b61e4dd73242fb64d464121e51c/spikes/rigid-body/RESULTS.md)

> Jolt 4.14 / 4.25 ms; Rapier scaled 4.26 / 4.65 ms; PhysX 5.29 / 5.89 ms; MuJoCo 6.72 / 6.74 ms; Jolt with CCD 4.77 / 4.80 ms; Rapier default 78.8 ms
>
> — [raw.githubusercontent.com/composo-ai/DishwasherBench/99b974aa78a43b…](https://raw.githubusercontent.com/composo-ai/DishwasherBench/99b974aa78a43b61e4dd73242fb64d464121e51c/spikes/rigid-body/RESULTS.md)

> Jolt 0.351 / 0.355 ms; MuJoCo 0.516 / 0.531 ms; PhysX 0.540 / 0.541 ms; Rapier scaled 0.606 / 0.608 ms; Rapier default 17.6 / 17.9 ms
>
> — [raw.githubusercontent.com/composo-ai/DishwasherBench/99b974aa78a43b…](https://raw.githubusercontent.com/composo-ai/DishwasherBench/99b974aa78a43b61e4dd73242fb64d464121e51c/spikes/rigid-body/RESULTS.md)

> at metre scale every one of about 30 configurations failed at least one test by millimetres and ran 20-50 times slower, while scaled by 10 it passes everything and matches Jolt's speed.
>
> — [raw.githubusercontent.com/composo-ai/DishwasherBench/99b974aa78a43b…](https://raw.githubusercontent.com/composo-ai/DishwasherBench/99b974aa78a43b61e4dd73242fb64d464121e51c/spikes/rigid-body/RESULTS.md)

> Another spike ran concurrently.
>
> — [raw.githubusercontent.com/composo-ai/DishwasherBench/99b974aa78a43b…](https://raw.githubusercontent.com/composo-ai/DishwasherBench/99b974aa78a43b61e4dd73242fb64d464121e51c/spikes/rigid-body/RESULTS.md)

</details>
