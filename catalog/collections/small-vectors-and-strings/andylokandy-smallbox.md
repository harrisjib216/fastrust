# smallbox (inline small Box)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A Box that stores values up to a chosen size inline and only heap-allocates larger ones: about 7x faster than Box for small values, slower than Box when it spills.

| | |
|---|---|
| **Beats** | std Box::new (a heap allocation per value) |
| **Claimed result** | Median create-and-drop time: small item - Box 7.391 ns vs SmallBox 0.995 ns (S1 space) and 1.005 ns (S64); large [usize; 64] item - Box 14.2 ns vs SmallBox 14.9 ns inline in S64 and 25 ns spilled to the heap from S1. Small items about 7.4x faster; spilled large items about 1.8x slower (derived from page data). |
| **Workload** | Constructing and dropping a SmallBox or Box holding a bool or a [usize; 64] array, with inline space of 1 or 64 words |
| **Metric** | time per construction (divan median) |
| **Hardware** | AMD Ryzen 9 7950X3D 16-core |
| **OS** | Ubuntu 22.04 |
| **Measured** | 2025-07 |
| **Last commit** | 2026-10-29 |
| **Platforms** | Any Rust target; no_std; unsized coercion (SmallBox<dyn Trait>) needs the nightly coerce feature or the smallbox! macro |
| **Install** | cargo add smallbox |
| **Links** | [repository](https://github.com/andylokandy/smallbox) · [documentation](https://docs.rs/smallbox) · [benchmark](https://github.com/andylokandy/smallbox/blob/b1ed5857c5a081236d3bba7ad4289a2c7e8e7e33/README.md) |

## Verdict

Its own benchmark shows the win and the cost: creating a box for a small item is about 7x faster than Box (0.995 ns vs 7.391 ns median) because it stays inline, but a value that does not fit the inline space is about 1.8x slower than Box (25 ns vs 14.2 ns), and a large inline space is no faster than Box for a 512-byte item.

**Why tier A:** First-party divan benchmark with the code in benches/, and the CPU (Ryzen 9 7950X3D) and OS (Ubuntu 22.04) stated; no rustc version.

## Use it when

- Many short-lived boxed trait objects or closures that are usually small
- Avoiding allocator traffic in hot paths or no_std code

## Skip it when

- Values usually exceed the inline space: the spill path was about 1.8x slower than Box
- You move the box often: the inline buffer is copied on every move

## How it is fast

The value is written into an inline buffer of the chosen size (S1, S4, S64 words) when it fits, so construction and drop involve no allocator call; larger values fall back to a heap allocation.

## What it costs

- SmallBox<T, S> is always at least the size of its inline space, even when the value spilled to the heap
- Moving a SmallBox copies the inline buffer, unlike moving a Box pointer

## Problems with the evidence

- Measures only construction and drop, not access or moves
- Single machine, no rustc version

## Evidence

<details>
<summary>1 quote from the sources, checked 2026-12-08</summary>

> # Benchmark  The test platform is Ubuntu 2204 on AMD Ryzen 9 7950X3D 16-Core Processor.  ``` compare                             fastest       │ slowest       │ median        │ mean          │ samples │ iters ├─ box_large_item                   13.96 ns      │ 14.44 ns      │ 14.2 ns       │ 14.16 ns      │ 100     │ 12800 ├─ box_small_item                   7.313 ns      │ 7.512 ns      │ 7.391 n…
>
> — [github.com/andylokandy/smallbox/blob/b1ed5857c5a081236d3bba7ad4289a…](https://github.com/andylokandy/smallbox/blob/b1ed5857c5a081236d3bba7ad4289a2c7e8e7e33/README.md)

</details>
