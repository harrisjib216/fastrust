# obstack (stack-like arena allocator, against Box per node)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Memory allocators](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> A stack-like arena allocator for values of any type that its README says builds and frees a linked list about 10x faster than Box.

| | |
|---|---|
| **Beats** | Box (the system allocator) for each cons cell |
| **Claimed result** | Building and summing a 10,000-cell cons list: approximately 10x faster than allocating each cell with Box, per the README's tl;dr; no timings published |
| **Workload** | Push 10,000 cons cells (each pointing at the previous one), then walk the list and sum it, once per iteration |
| **Metric** | time per iteration (bencher crate) |
| **Measured** | 2017-08 |
| **Last commit** | 2020-09-04 |
| **Platforms** | Any target with std |
| **Install** | cargo add obstack |
| **Links** | [repository](https://github.com/petertodd/rust-obstack) · [documentation](https://docs.rs/obstack) · [benchmark](https://github.com/petertodd/rust-obstack/blob/2a6c76e073cb2b339938f9f01d36ff758d0145b3/README.md) |

## Verdict

The only figure is a README summary of 'approximately 10x' for building and walking a linked list against Box, with no timings published. An arena beating one malloc per node is expected; the relevant comparison today is with bumpalo or typed-arena, which isn't made.

**Why tier D:** A one-line directional summary; the benchmark code is public but its results aren't.

## Use it when

- You allocate many small, mixed-type values that all die together

## Skip it when

- You want a maintained arena: bumpalo or typed-arena do the same job
- Values need to be freed individually

## How it is fast

Values are bump-allocated into segments that double in size, so a push is a pointer bump with an occasional segment allocation, and everything is freed at once when the Obstack drops, instead of one malloc and free per node.

## What it costs

- Memory is reclaimed only when the whole Obstack is dropped
- References are tied to the Obstack's lifetime

## Problems with the evidence

- No timings published, only an approximate ratio
- Not compared with other arenas
- Last changed in 2020

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> tl;dr: Approximately 10x faster to allocate and deallocate a linked-list.
>
> — [github.com/petertodd/rust-obstack/blob/2a6c76e073cb2b339938f9f01d36…](https://github.com/petertodd/rust-obstack/blob/2a6c76e073cb2b339938f9f01d36ff758d0145b3/README.md)

> const CONS_ITERS: usize = 10000;
>
> — [github.com/petertodd/rust-obstack/blob/2a6c76e073cb2b339938f9f01d36…](https://github.com/petertodd/rust-obstack/blob/2a6c76e073cb2b339938f9f01d36ff758d0145b3/benches/bench.rs)

> tip = BoxCons::Cell(i, Box::new(old_tip));
>
> — [github.com/petertodd/rust-obstack/blob/2a6c76e073cb2b339938f9f01d36…](https://github.com/petertodd/rust-obstack/blob/2a6c76e073cb2b339938f9f01d36ff758d0145b3/benches/bench.rs)

> tip = RefCons::Cell(i, stack.push(old_tip));
>
> — [github.com/petertodd/rust-obstack/blob/2a6c76e073cb2b339938f9f01d36…](https://github.com/petertodd/rust-obstack/blob/2a6c76e073cb2b339938f9f01d36ff758d0145b3/benches/bench.rs)

</details>
