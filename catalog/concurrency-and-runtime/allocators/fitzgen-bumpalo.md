# bumpalo (bump arena allocator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Bump arena for phase-oriented allocation; 2.5x faster than the system allocator for Vec push in its own suite, with a 28-55x headline inflated by the baseline's bookkeeping.

| | |
|---|---|
| **Beats** | std::alloc::System (the platform malloc, OS not stated) called through the unstable Allocator API, wrapped in a HashMap that records every live allocation so the arena-style reset can be emulated; blink-alloc 0.3.1 is the other column (the crate now pins 0.4.0, but the tables were generated before that bump) |
| **Claimed result** | Allocator-API microbenchmarks, Bump vs wrapped System: allocate(u8) x 10007 16.65 us vs 475.36 us (28.55x slower), allocate(u128) 15.97 us vs 618.64 us (38.73x slower), shrink same align 19.66 us vs 1.09 ms (55.61x slower), reset after 10007 allocations 163.62 ns vs 127.35 us (778.30x slower), first allocation 24.16 ns vs 74.88 ns (3.10x slower); Vec push(usize) x 10007 16.66 us vs 42.36 us (2.54x slower); Vec reserve_exact(1) x 10007 2.26 ms vs 683.34 us, System 3.30x faster. |
| **Workload** | 10007 small allocations, grows, shrinks and a reset per iteration through the Allocator trait, plus a Vec<usize> filled with push and a Vec<u32> grown with reserve_exact inside each allocator; criterion. |
| **Metric** | time |
| **Toolchain** | Nightly Rust (cargo +nightly bench with the allocator_api feature), criterion 0.3; rustc version not stated |
| **Measured** | 2025-04 |
| **Last commit** | 2026-11-13 |
| **Platforms** | Any Rust target with alloc; no_std; not a #[global_allocator] |
| **Install** | cargo add bumpalo (features collections and boxed for Vec, String and Box in the arena) |
| **Links** | [repository](https://github.com/fitzgen/bumpalo) · [documentation](https://docs.rs/bumpalo) · [benchmark](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md) |

## Verdict

Bump allocation is clearly faster per allocation, but the 28x to 55x gaps are inflated: every System allocation also pays a RefCell<HashMap> insert or remove, which the author says makes System look worse than it would be. The closest thing to real use, pushing 10007 items into a Vec, is 2.54x, and growing a Vec with reserve_exact is 3.30x slower than System.

**Why tier C:** Public criterion benchmark in the repository with reproduction steps (nightly, allocator_api feature), but no CPU, OS, libc or rustc version is stated.

## Use it when

- Many short-lived allocations that die together: per-request or per-frame scratch data, AST and IR nodes in compilers, temporary graphs
- You can reset and reuse one arena across iterations, where its reset was 163.62 ns against 127.35 us for freeing 10007 allocations one by one

## Skip it when

- Objects have independent lifetimes or need their memory back individually: nothing is reclaimed until the whole arena is reset or dropped
- Vectors that grow by repeated reallocation, where reserve_exact was 3.30x slower than System in the author's own table
- You want a drop-in speedup for the whole program: bumpalo is not a global allocator, and only code written against Bump or the Allocator API uses it

## How it is fast

Allocating is a bounds check and a pointer bump inside the current chunk (bumpalo bumps downward and rounds down to the alignment), with no size classes, free lists or locks: a Bump is Send but not Sync. Freeing individual objects is a no-op; reset returns older chunks to the global allocator and rewinds the pointer in the newest one, so its cost depends on the number of chunks, not the number of objects. When a chunk fills, a new one about twice as large comes from the global allocator.

## What it costs

- Drop does not run for values allocated directly in the arena; only bumpalo::boxed::Box runs destructors
- Memory is held until reset or drop, so peak memory can be higher than with malloc and free
- Arena lifetimes spread through the code ('bump references), and std collections need nightly allocator_api or the allocator-api2 feature; otherwise bumpalo's forked Vec and String are used
- A Bump is not Sync: one arena per thread

## Problems with the evidence

- The System column adds a RefCell<HashMap> insert or remove to every allocation and free, which the README says makes the system allocator look worse than it would in real programs
- No CPU, OS or libc stated, so it is unknown which malloc the System column measured
- Microbenchmarks only, as the README says; there is no application-level comparison with Box or Vec on the global allocator
- The tables were last regenerated in April 2025 (bumpalo 3.17.0) and use the nightly-only Allocator trait

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> | **`allocate(u8) x 10007`**                          | `16.65 us` (✅ **1.00x**) | `20.13 us` (❌ *1.21x slower*)      | `475.36 us` (❌ *28.55x slower*)    |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> | **`allocate(u128) x 10007`**                        | `15.97 us` (✅ **1.00x**) | `16.41 us` (✅ **1.03x slower**)    | `618.64 us` (❌ *38.73x slower*)    |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> | **`shrink same align ([u32; 2] -> u32) x 10007`**   | `19.66 us` (✅ **1.00x**) | `20.39 us` (✅ **1.04x slower**)    | `1.09 ms` (❌ *55.61x slower*)      |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> | **`first u32 allocation`** | `24.16 ns` (✅ **1.00x**) | `21.65 ns` (✅ **1.12x faster**)    | `74.88 ns` (❌ *3.10x slower*)    |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> | **`reset after allocate(u32) x 10007`** | `163.62 ns` (✅ **1.00x**) | `192.34 ns` (❌ *1.18x slower*)     | `127.35 us` (❌ *778.30x slower*)    |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> | **`push(usize) x 10007`**      | `16.66 us` (✅ **1.00x**) | `15.21 us` (✅ **1.10x faster**)    | `42.36 us` (❌ *2.54x slower*)     |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> | **`reserve_exact(1) x 10007`** | `2.26 ms` (✅ **1.00x**)  | `60.24 us` (🚀 **37.44x faster**)   | `683.34 us` (🚀 **3.30x faster**)  |
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> First, in order to implement a `reset` method for the system allocator and deallocate everything that was allocated within a certain region of code, I had to add additional bookkeeping to dynamically track every live allocation. That bookkeeping generally won't be present in real programs, which will instead use things like `Drop` implementations, so it makes the system allocator's results look wo…
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> Finally, all these benchmarks are synthetic. They are micro benchmarks.
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> $ cargo +nightly bench --bench allocator_api --features allocator_api
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/README.md)

> live: RefCell<HashMap<NonNull<u8>, Layout>>,
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/benches/allocator_api.rs)

> blink-alloc = { version = "=0.3.1" }
>
> — [github.com/fitzgen/bumpalo/blob/e5c128d3b81535bd2036693a699c9021e81…](https://github.com/fitzgen/bumpalo/blob/e5c128d3b81535bd2036693a699c9021e812e31f/Cargo.toml)

> criterion = "0.3.6"
>
> — [github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a…](https://github.com/fitzgen/bumpalo/blob/482e18d57f386fe3e0ecabc08ee448b561a14239/Cargo.toml)

</details>
