# stumpalo (bump allocator)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `BSD-3-Clause` · 🟢 active

> A bump allocator with a six-instruction fast path; about 3.3x faster than bumpalo on fixed-size allocations, at parity on runtime-length slices and strings.

| | |
|---|---|
| **Beats** | bumpalo 3.x (bumpalo = "3" dev-dependency), the default Rust bump arena; blink-alloc 0.4 is the other column |
| **Claimed result** | Time per 100,000 allocations relative to the fastest library (stumpalo / blink-alloc / bumpalo): alloc_u8 1.00x 128.8 µs / 2.14x 275.0 µs / 1.54x 197.8 µs; alloc_u32 1.00x 74.8 µs / 3.36x 251.0 µs / 3.34x 250.0 µs; alloc_multiple_u64 1.00x 633.0 µs / 3.23x / 3.25x 2055.3 µs; alloc_struct_24 1.00x 108.3 µs / 1.94x / 1.97x 213.6 µs; alloc_str_lit_8 1.00x 122.3 µs / 2.02x / 1.82x 222.3 µs; clear_and_reuse 1.00x 75.1 µs / 3.35x / 3.35x 251.8 µs. Where stumpalo loses: alloc_slice_u8_8 1.11x 248.0 µs vs bumpalo 1.00x 222.5 µs; alloc_str_8 1.11x 246.5 µs vs bumpalo 221.9 µs; alloc_slice_u64_128 1.07x vs bumpalo 1.08x and blink-alloc 1.00x |
| **Workload** | benches/comparison.rs: 100,000 allocations per sample of fixed-size integers, arrays, structs from 13 bytes to two chunks, runtime-length slices and strings, compile-time-length slices and literals, plus clear and clear-and-reuse; 10 warm-up runs, 60 samples with 6 discarded, each library measured in its own forked process, mimalloc as the global allocator. |
| **Metric** | time per batch of 100,000 allocations |
| **Hardware** | AMD Ryzen 9 3900X |
| **OS** | Arch Linux, kernel 7.0.3-arch1-2 |
| **Toolchain** | cargo bench with the default bench profile (no LTO or target-cpu set); rustc version not stated |
| **Measured** | 2026-06-02 |
| **Last commit** | 2026-11-28 |
| **Platforms** | Any target with alloc; zero dependencies, optional allocator-api2 and nightly features |
| **Install** | cargo add stumpalo |
| **Links** | [repository](https://codeberg.org/414owen/stumpalo) · [documentation](https://docs.rs/stumpalo) · [benchmark](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md) |

## Verdict

In the README's comparison run stumpalo is fastest or within noise on most of the ~110 operations, and its wins are large where the size is known at compile time: about 3.3x on alloc_u32/u64 and alloc_multiple_u32/u64, and 1.5x to 2.5x on small structs, arrays and string or slice literals. Runtime-length slices and strings are at parity, with bumpalo up to 1.11x faster on alloc_slice_u8_8 and alloc_str_8.

**Why tier A:** First-party, but the comparison benchmark (benches/comparison.rs, run by cargo bench) is in the repository and the CPU, OS and kernel are stated; the rustc version is not, and the default bench profile is used.

## Use it when

- Arena-allocating many small values whose types are known at compile time (AST nodes, IR, per-frame scratch data)
- You can pass compile-time lengths: alloc_sized_slice_copy and alloc_str_lit are where the gap to bumpalo is largest
- You want scoped sub-arenas (with_scope) that free on return

## Skip it when

- Allocations are mostly runtime-length slices or strings, where bumpalo matched or beat it by up to 11%
- You depend on bumpalo's collections and ecosystem integrations (bumpalo::collections, crates that take &Bump)

## How it is fast

The arena holds pointers to the top and bottom of the current chunk directly instead of a pointer to a chunk header, removing one level of indirection on every allocation, and it bumps downward. Size and alignment known at compile time are folded into the fast path (alloc_sized_slice_copy, alloc_str_lit), so the common case compiles to a handful of instructions and one branch; chunks are recycled on clear.

## What it costs

- A newer crate with a smaller user base than bumpalo
- The fastest paths need the dedicated sized/literal methods rather than the generic ones

## Problems with the evidence

- First-party micro-benchmark on one desktop CPU, written by the author; no other workload is measured
- The results table dates from the 2026-06-02 commit that added the benchmark; the crate is now 1.0.1 and the table has not been rerun
- Allocation throughput only: no end-to-end program, and the global allocator in the benchmark is mimalloc
- The README benchmark compares against bumpalo 3.x and blink-alloc 0.4 as resolved by Cargo.lock at the time, versions not printed in the table

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> alloc_u8                         ✅  1.00x   128.8 µs  🔴  2.14x   275.0 µs  🟠  1.54x   197.8 µs
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> alloc_u32                        ✅  1.00x    74.8 µs  🟥  3.36x   251.0 µs  🟥  3.34x   250.0 µs
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> alloc_multiple_u64               ✅  1.00x   633.0 µs  🟥  3.23x  2044.3 µs  🟥  3.25x  2055.3 µs
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> alloc_slice_u8_8                 🟢  1.11x   248.0 µs  🟡  1.27x   283.2 µs  ✅  1.00x   222.5 µs
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> alloc_slice_u64_128              🟢  1.07x 14956.8 µs  ✅  1.00x 14003.1 µs  🟢  1.08x 15073.6 µs
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> alloc_struct_24                  ✅  1.00x   108.3 µs  🔴  1.94x   209.6 µs  🔴  1.97x   213.6 µs
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> alloc_str_8                      🟢  1.11x   246.5 µs  ✅  1.05x   232.7 µs  ✅  1.00x   221.9 µs
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> alloc_str_lit_8                  ✅  1.00x   122.3 µs  🔴  2.02x   246.5 µs  🔴  1.82x   222.3 µs
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> clear_and_reuse                  ✅  1.00x    75.1 µs  🟥  3.35x   251.6 µs  🟥  3.35x   251.8 µs
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> Benchmark machine: AMD Ryzen 3900x, Arch Linux, kernel 7.0.3-arch1-2
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> Each library measurement runs in its own forked process to eliminate heap-fragmentation interference.
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

> const NUM_ALLOCS: usize = 100_000; const WARMUP: usize = 10; const SAMPLES: usize = 60; const OUTLIERS: usize = 6;
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/benches/comparison.rs)

> bumpalo = "3" blink-alloc = "0.4"
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/Cargo.toml)

> other libraries contain a pointer to a chunk, whose header contains pointers to their top. stumpalo goes through one less layer of indirection to read the top.
>
> — [owen.cafe/posts/stumpalo/](https://owen.cafe/posts/stumpalo/)

> Num allocs: 100000
>
> — [codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc…](https://codeberg.org/414owen/stumpalo/raw/commit/c8c4e40d6341f17ac0a34eaebc89375d6432661a/README.md)

</details>
