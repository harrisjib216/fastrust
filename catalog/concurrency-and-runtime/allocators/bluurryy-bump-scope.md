# bump-scope (bump arena with scopes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Bump arena with scopes and checkpoints; matches bumpalo or saves a few instructions per allocation, up to 3.4x fewer when the layout isn't known at compile time.

| | |
|---|---|
| **Beats** | bumpalo 3.20.4, the default Rust bump arena; blink-alloc 0.4.0 is the other column. There is no comparison with Box or the global allocator |
| **Claimed result** | Instructions \| branches per operation under Callgrind, bump-scope up / down vs bumpalo: alloc_u8 10 \| 1 / 10 \| 1 vs 10 \| 1; alloc_u32 12 \| 1 / 11 \| 1 vs 14 \| 2; alloc_u32_slice 54 \| 17 / 57 \| 17 vs 61 \| 19; Allocator allocate 14 \| 1 / 11 \| 1 vs 12 \| 2; with the layout hidden by black_box, allocate 15 \| 1 / 12 \| 1 vs 29 \| 5 and grow_same_align 25 \| 2 / 58 \| 10 vs 84 \| 15; warm_up 458 \| 62 / 465 \| 63 vs 678 \| 77. bumpalo is ahead on reset, 23 \| 2 vs 33 \| 3 / 32 \| 3, and grow_larger_align, 16 \| 2 vs 19 \| 2 / 18 \| 2. Best bump-scope variant vs bumpalo: 1.27x fewer instructions for alloc_u32, 2.4x for black_box_allocate, 3.4x for black_box_grow_same_align (derived from page data). |
| **Workload** | Single operations on a pre-sized arena (one value or slice allocated, one Allocator-trait allocate, grow, shrink or deallocate, a reset, and constructing an arena plus a first u32 allocation), measured as instructions and branches executed with gungraun under Valgrind Callgrind. The black_box variants hide the Layout from the optimizer, as Vec::push does. |
| **Metric** | instructions and branches executed |
| **Hardware** | x86_64 (Callgrind counts; CPU model not stated) |
| **OS** | Linux (x86_64-unknown-linux-musl target) |
| **Toolchain** | rustc 1.102.0-nightly (3ef0c22cd 2026-11-11), LLVM 23.1.5, x86_64-unknown-linux-musl, bench profile with debug = true; gungraun 0.20 on Valgrind |
| **Measured** | 2026-11-17 |
| **Last commit** | 2026-12-05 |
| **Platforms** | Any Rust target with alloc; no_std without the std feature; not a #[global_allocator]; BumpPool hands out one Bump per thread |
| **Install** | cargo add bump-scope (2.4.1 is the current release; the benchmarked 3.0.0 is unreleased) |
| **Links** | [repository](https://github.com/bluurryy/bump-scope) · [documentation](https://docs.rs/bump-scope) · [benchmark](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md) |

## Verdict

In instruction counts bump-scope matches bumpalo or saves one to seven instructions on typed allocations and slices, and is clearly ahead only when the compiler can't see the layout (2.4x fewer instructions for allocate, up to 3.4x for grow). bumpalo uses fewer instructions to reset and to grow to a larger alignment. The counts aren't times: bumpalo's own suite puts an allocation at about 1.7 ns, so the common case saves a fraction of a nanosecond. The released v2 README calls its allocations only "a tiny bit more optimized", which is accurate.

**Why tier A:** Public Callgrind benchmark code with the exact nightly rustc, LLVM version and target stated and a just recipe pinning the toolchain. Instruction and branch counts don't depend on the CPU model, so the unnamed CPU doesn't block reproduction. First-party.

## Use it when

- Phase-oriented or stack-like temporary allocation where you want to free everything allocated inside a scope without resetting the whole arena
- Code that grows collections inside the arena through the Allocator API, where the black_box grow path took 25 instructions against bumpalo's 84
- You want values allocated in the arena to be dropped: alloc methods return a BumpBox that runs Drop

## Skip it when

- You already use bumpalo and only allocate typed values with known layouts: the difference is zero to three instructions per allocation
- Your hot path is resetting a small arena, where bumpalo executed 23 instructions against 32 or 33
- Objects need their memory back individually, or you want a drop-in speedup for the whole program: it is an arena, not a global allocator

## How it is fast

Like bumpalo, an allocation is an alignment fix-up, a bounds check and a pointer bump inside the current chunk, with a new chunk of twice the size when it fills. bump-scope makes the bump direction (up or down) and a minimum alignment compile-time parameters: with a minimum alignment that covers the type, the alignment step disappears, and bumping upwards lets the last allocation grow and shrink in place. Its grow and shrink paths stay short when the Layout is only known at run time, which is where most of its lead over bumpalo comes from. Scopes and checkpoints rewind the pointer to an earlier position instead of resetting the whole arena.

## What it costs

- More type parameters (bump direction, minimum alignment, guaranteed-allocated) and a larger API than bumpalo
- Memory is held until a scope ends or the arena is reset or dropped
- The 3.0 line raises the MSRV to Rust 1.100.0 (2.4.1 needs 1.85.1), and the README says MSRV bumps can happen in any release
- A Bump is Send but not Sync; parallel use goes through BumpPool, which takes a Mutex to hand out arenas

## Problems with the evidence

- Instruction and branch counts, not wall-clock time; the benchmark README says fewer instructions do not necessarily mean better performance for an application.
- The tables measure the unreleased 3.0.0-dev on a nightly compiler; the v2 branch (2.4.1, the current release) has its own tables from rustc 1.98.0 with similar results, e.g. black_box_allocate 15 | 1 vs bumpalo's 27 | 4.
- The reproduction section says cargo +stable, but the tables were generated with a nightly toolchain and the justfile pins nightly-2026-11-12.
- Single-operation microbenchmarks on a pre-sized arena; chunk allocation from the base allocator is only in warm_up.
- First-party: written by bump-scope's author.

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> Take these benchmarks with a grain of salt. A smaller number of instructions or branches does not necessarily mean better performance for your application. We benchmark instructions and branches instead of wall-clock time to get consistent, precise and faster results.
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> `rustc 1.102.0-nightly (3ef0c22cd 2026-11-11)` on `x86_64-unknown-linux-musl` using `LLVM version 23.1.5`
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> - **bump-scope** <!-- bump-scope-version start -->3.0.0-dev<!-- bump-scope-version end -->
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> - **bumpalo** <!-- bumpalo-version start -->3.20.4<!-- bumpalo-version end -->
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> | name                         | bump-scope (up) | bump-scope (down) | bumpalo   | blink-alloc |
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> | alloc_u8                     | 10 \| 1         | 10 \| 1           | 10 \| 1   | 14 \| 3     |
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> | alloc_u32                    | 12 \| 1         | 11 \| 1           | 14 \| 2   | 16 \| 3     |
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> | alloc_u32_slice              | 54 \| 17        | 57 \| 17          | 61 \| 19  | 60 \| 19    |
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> | allocate                  | 14 \| 1         | 11 \| 1           | 12 \| 2  | 14 \| 3     |
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> | grow_larger_align         | 19 \| 2         | 18 \| 2           | 16 \| 2  | 18 \| 3     |
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> | black_box_allocate                  | 15 \| 1         | 12 \| 1           | 29 \| 5   | 19 \| 3     |
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> | black_box_grow_same_align           | 25 \| 2         | 58 \| 10          | 84 \| 15  | 31 \| 6     |
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> | warm_up | 458 \| 62       | 465 \| 63         | 678 \| 77  | 600 \| 68   |
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> | reset   | 33 \| 3         | 32 \| 3           | 23 \| 2    | 26 \| 3     |
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/README.md)

> cargo +nightly-2026-11-12 bench --bench bench -- --save-summary=json
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/benches/justfile)

> - Very fast, see [benches].
>
> — [github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266a…](https://github.com/bluurryy/bump-scope/blob/45b4d32adb37147fba02b23796a266addcdc2dee/README.md)

> - Allocations are a tiny bit more optimized. See [./crates/callgrind-benches][benches].
>
> — [github.com/bluurryy/bump-scope/blob/a5ef58c22afb4ef1a961e1142b29a8e…](https://github.com/bluurryy/bump-scope/blob/a5ef58c22afb4ef1a961e1142b29a8ea4371f19f/README.md)

> | black_box_allocate                  | 15 \| 1         | 12 \| 1           | 27 \| 4   | 19 \| 3     |
>
> — [github.com/bluurryy/bump-scope/blob/a5ef58c22afb4ef1a961e1142b29a8e…](https://github.com/bluurryy/bump-scope/blob/a5ef58c22afb4ef1a961e1142b29a8ea4371f19f/crates/callgrind-benches/README.md)

> | **`allocate(u8) x 10007`**                          | `16.65 us` (✅ **1.00x**) | `20.13 us` (❌ *1.21x slower*)      | `475.36 us` (❌ *28.55x slower*)    |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

</details>
