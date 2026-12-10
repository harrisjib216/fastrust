# blink-alloc (bump arena allocator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Bump arena allocator with drop support and a shared multi-threaded variant; claims 3.8x faster allocation than bumpalo, which bumpalo's rerun didn't reproduce.

| | |
|---|---|
| **Beats** | bumpalo::Bump through the Allocator API (bumpalo 3.x from a "3.7" dev-dependency, resolved version not recorded), not the global allocator; the README's tables have no System or malloc column |
| **Claimed result** | blink-alloc's tables, 17453 operations per iteration, BlinkAlloc vs bumpalo::Bump: alloc 23.79 us vs 91.14 us (bumpalo 3.83x slower), grow same align 59.37 us vs 152.35 us (2.57x slower), shrink same align 53.86 us vs 103.17 us (1.92x slower), alloc 4 bytes from cold 24.39 us vs 91.73 us (3.76x slower), Vec push 36.96 us vs 42.26 us (1.14x slower), Vec reserve_exact(1) 63.87 us vs 8.64 ms (135.21x slower), from_iter no-drop 1.10 ms vs 1.36 ms (1.24x slower); SyncBlinkAlloc alloc 169.62 us (7.13x slower than BlinkAlloc). bumpalo's rerun, 10007 operations, bumpalo vs BlinkAlloc: allocate(u8) 16.65 us vs 20.13 us (BlinkAlloc 1.21x slower), allocate([u8; 8]) 22.09 us vs 17.41 us (BlinkAlloc 1.27x faster), grow same align 29.65 us vs 31.03 us (1.05x slower), push 16.66 us vs 15.21 us (1.10x faster), reserve_exact(1) 2.26 ms vs 60.24 us (37.44x faster). |
| **Workload** | blink-alloc suite: 17453 Allocator-trait allocate, grow or shrink calls on u32-sized layouts into a pre-warmed arena, then a reset; Vec<u32> filled by push or by reserve_exact(1) in each allocator; slices built from iterators. bumpalo's rerun adapts the same cases with 10007 operations. |
| **Metric** | time |
| **Toolchain** | Nightly Rust with the allocator_api feature (the bench requires the nightly feature), criterion 0.4; rustc version not stated |
| **Measured** | 2023-03-03 |
| **Last commit** | 2025-12-11 |
| **Platforms** | Any Rust target with alloc; no_std without the std feature; SyncBlinkAlloc and BlinkAllocCache need the sync feature (parking_lot); not a #[global_allocator] |
| **Install** | cargo add blink-alloc (feature nightly to implement core's Allocator; sync for the multi-threaded allocators) |
| **Links** | [repository](https://github.com/zakarumych/blink-alloc) · [documentation](https://docs.rs/blink-alloc) · [benchmark](https://github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fabb7a105c8e30/BENCHMARKS.md) |

## Verdict

blink-alloc's March 2023 tables show allocation 3.83x faster than bumpalo, but in bumpalo's April 2025 suite, which its author says was built after failing to reproduce those results, blink-alloc was 1.21x slower on allocate(u8) and between 1.27x faster and 2.00x slower on the other allocate, grow and shrink cases. In bump-scope's 2026 instruction counts, blink-alloc 0.4.0 executes 14 instructions per u8 allocation to bumpalo's 10. The one lead that holds is growing the last allocation in place: reserve_exact(1) was 135.21x faster in 2023 and still 37.44x faster in bumpalo's own run.

**Why tier B:** blink-alloc's own BENCHMARKS.md states no CPU, OS, rustc or bumpalo version and dates from March 2023. Three competing arenas have rerun allocation against bumpalo since: bumpalo's author (April 2025, no machine stated), bump-scope (instruction counts) and stumpalo (2026, Ryzen 3900X, Arch Linux, no rustc version).

## Use it when

- Phase-oriented allocation that is reset in bulk, such as per-frame or per-request scratch memory
- A Vec or other collection is the most recent allocation and grows one element at a time, where in-place growth kept reserve_exact(1) 37x faster than bumpalo in bumpalo's own run
- Fork-join parallel code that wants one shared arena with thread-local allocators carved from it (SyncBlinkAlloc and LocalBlinkAlloc)
- You want values placed in the arena to be dropped on reset, through the Blink adaptor

## Skip it when

- You are choosing it over bumpalo for raw allocation speed: the 2023 lead didn't reproduce, and bumpalo was ahead on single small allocations in 2025
- Threads allocate from the shared SyncBlinkAlloc directly, which was 7.13x slower than BlinkAlloc and slower than bumpalo in the author's tables
- Objects need their memory back individually: nothing is reclaimed until reset

## How it is fast

Allocations come from a cursor moved through a chunk taken from an underlying allocator; when the chunk runs out a larger one is requested, and reset returns all but the last chunk so that after warm-up the underlying allocator isn't called again. The allocation at the tip can grow or shrink in place, so a Vec that is the last thing allocated can reserve more space without copying, which is where its large reserve_exact lead comes from. BlinkAlloc uses unsynchronized interior mutability; SyncBlinkAlloc shares chunks between threads behind a lock and can hand out LocalBlinkAlloc instances that allocate without synchronization.

## What it costs

- Memory is held until reset or drop
- Using it with std collections needs the nightly allocator_api feature; on stable, allocator-api2's collections or the Blink adaptor are the way in
- BlinkAlloc is not Sync; the shared SyncBlinkAlloc is much slower per allocation unless used through LocalBlinkAlloc
- No minimum-alignment setting, which bump-scope and bumpalo offer

## Problems with the evidence

- The README's tables date from March 2023 (blink-alloc 0.2.x) with an unrecorded bumpalo 3.x, no CPU, OS or rustc stated, and haven't been regenerated for 0.3 or 0.4.
- The rerun that contradicts them is in bumpalo's repository, by bumpalo's author, with bumpalo 3.17.0 and blink-alloc 0.3.1 in April 2025, also without CPU, OS or rustc stated.
- bump-scope's November 2026 Callgrind counts include blink-alloc 0.4.0 but measure instructions, not time, and are also run by a competitor.
- Microbenchmarks of a single allocation pattern per case; no application-level comparison and no comparison with the system allocator.
- stumpalo's author, a competitor to both crates, measured blink-alloc 0.4 (Blink::put) against bumpalo 3 in 2026 on an AMD Ryzen 3900X under Arch Linux, rustc not stated, with a fresh arena for each 100,000-allocation sample: blink-alloc took 275.0 µs to bumpalo's 197.8 µs for u8 values (1.39x slower) and was level on u32 (251.0 vs 250.0 µs) and on clear (derived from page data).

## Evidence

<details>
<summary>28 quotes from the sources, checked 2026-12-10</summary>

> Blink-alloc is extremely fast allocator based on the common idea of
>
> — [github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fa…](https://github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fabb7a105c8e30/README.md)

> |                                    | `blink_alloc::BlinkAlloc`          | `blink_alloc::SyncBlinkAlloc`          | `bumpalo::Bump`                   |
>
> — [github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fa…](https://github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fabb7a105c8e30/BENCHMARKS.md)

> | **`alloc x 17453`**                | `23.79 us` (✅ **1.00x**)           | `169.62 us` (❌ *7.13x slower*)         | `91.14 us` (❌ *3.83x slower*)     |
>
> — [github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fa…](https://github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fabb7a105c8e30/BENCHMARKS.md)

> | **`grow same align x 17453`**      | `59.37 us` (✅ **1.00x**)           | `340.33 us` (❌ *5.73x slower*)         | `152.35 us` (❌ *2.57x slower*)    |
>
> — [github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fa…](https://github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fabb7a105c8e30/BENCHMARKS.md)

> | **`shrink same align x 17453`**    | `53.86 us` (✅ **1.00x**)           | `340.96 us` (❌ *6.33x slower*)         | `103.17 us` (❌ *1.92x slower*)    |
>
> — [github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fa…](https://github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fabb7a105c8e30/BENCHMARKS.md)

> | **`alloc 4 bytes x 17453`** | `24.39 us` (✅ **1.00x**)           | `170.02 us` (❌ *6.97x slower*)         | `91.73 us` (❌ *3.76x slower*)    |
>
> — [github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fa…](https://github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fabb7a105c8e30/BENCHMARKS.md)

> | **`push x 17453`**             | `36.96 us` (✅ **1.00x**)           | `37.01 us` (✅ **1.00x slower**)        | `42.26 us` (❌ *1.14x slower*)     |
>
> — [github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fa…](https://github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fabb7a105c8e30/BENCHMARKS.md)

> | **`reserve_exact(1) x 17453`** | `63.87 us` (✅ **1.00x**)           | `169.10 us` (❌ *2.65x slower*)         | `8.64 ms` (❌ *135.21x slower*)    |
>
> — [github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fa…](https://github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fabb7a105c8e30/BENCHMARKS.md)

> | **`no-drop x 17453`**            | `1.10 ms` (✅ **1.00x**)            | `1.12 ms` (✅ **1.02x slower**)         | `1.36 ms` (❌ *1.24x slower*)    |
>
> — [github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fa…](https://github.com/zakarumych/blink-alloc/blob/1d3d64b9d1c3fe9e669402b038fabb7a105c8e30/BENCHMARKS.md)

> bumpalo = "3.7"
>
> — [github.com/zakarumych/blink-alloc/blob/45e5d7c7fa7b9d5d00a58b539470…](https://github.com/zakarumych/blink-alloc/blob/45e5d7c7fa7b9d5d00a58b53947069330d14410b/Cargo.toml)

> black_box((&alloc).allocate(Layout::new::<u32>()).unwrap());
>
> — [github.com/zakarumych/blink-alloc/blob/45e5d7c7fa7b9d5d00a58b539470…](https://github.com/zakarumych/blink-alloc/blob/45e5d7c7fa7b9d5d00a58b53947069330d14410b/benches/bench.rs)

> I wasn't able to reproduce many of their results showing that `blink-alloc` was faster than `bumpalo`, however, which was part of the motivation to bring a subset of the benchmarks into this repo and document reproduction steps.
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> | **`allocate(u8) x 10007`**                          | `16.65 us` (✅ **1.00x**) | `20.13 us` (❌ *1.21x slower*)      | `475.36 us` (❌ *28.55x slower*)    |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> | **`allocate([u8; 8]) x 10007`**                     | `22.09 us` (✅ **1.00x**) | `17.41 us` (✅ **1.27x faster**)    | `561.20 us` (❌ *25.41x slower*)    |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> | **`grow same align (u32 -> [u32; 2]) x 10007`**     | `29.65 us` (✅ **1.00x**) | `31.03 us` (✅ **1.05x slower**)    | `1.15 ms` (❌ *38.75x slower*)      |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> | **`shrink larger align ([u16; 4] -> u32) x 10007`** | `19.60 us` (✅ **1.00x**) | `39.14 us` (❌ *2.00x slower*)      | `1.09 ms` (❌ *55.76x slower*)      |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> | **`push(usize) x 10007`**      | `16.66 us` (✅ **1.00x**) | `15.21 us` (✅ **1.10x faster**)    | `42.36 us` (❌ *2.54x slower*)     |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> | **`reserve_exact(1) x 10007`** | `2.26 ms` (✅ **1.00x**)  | `60.24 us` (🚀 **37.44x faster**)   | `683.34 us` (🚀 **3.30x faster**)  |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> blink-alloc = { version = "=0.3.1" }
>
> — [github.com/fitzgen/bumpalo/blob/e5c128d3b81535bd2036693a699c9021e81…](https://github.com/fitzgen/bumpalo/blob/e5c128d3b81535bd2036693a699c9021e812e31f/Cargo.toml)

> version = "3.17.0"
>
> — [github.com/fitzgen/bumpalo/blob/e5c128d3b81535bd2036693a699c9021e81…](https://github.com/fitzgen/bumpalo/blob/e5c128d3b81535bd2036693a699c9021e812e31f/Cargo.toml)

> | alloc_u8                     | 10 \| 1         | 10 \| 1           | 10 \| 1   | 14 \| 3     |
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> - **blink-alloc** <!-- blink-alloc-version start -->0.4.0<!-- blink-alloc-version end -->
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> Benchmark machine: AMD Ryzen 3900x, Arch Linux, kernel 7.0.3-arch1-2
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> operation                        stumpalo              blink-alloc           bumpalo alloc_u8                         ✅  1.00x   128.8 µs  🔴  2.14x   275.0 µs  🟠  1.54x   197.8 µs
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> alloc_u32                        ✅  1.00x    74.8 µs  🟥  3.36x   251.0 µs  🟥  3.34x   250.0 µs
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> clear                            ✅  1.00x   241.6 µs  ✅  1.04x   251.9 µs  ✅  1.04x   251.0 µs
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> blink-alloc = "0.4"
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/Cargo.toml)

> let b = blink_alloc::Blink::new();         for _ in 0..NUM_ALLOCS {             black_box(b.put(v));
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/benches/comparison.rs)

</details>
