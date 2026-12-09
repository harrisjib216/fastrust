# beach_map (BeachMap slot map)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A slot map that keeps values in a dense vector; its author reported 8x faster iteration but 3x slower insertion than slotmap's SlotMap in 2019.

| | |
|---|---|
| **Beats** | The slotmap crate's SlotMap and HopSlotMap (2019) |
| **Claimed result** | Iteration 8 times faster than SlotMap; insertion 3 times slower than SlotMap and 1.5 times slower than HopSlotMap; removal similar |
| **Workload** | Unstated 'small tests' of insert, remove and iterate. |
| **Metric** | relative time |
| **Measured** | 2019-03 |
| **Last commit** | 2025-11-24 |
| **Platforms** | Anywhere Rust builds; optional rayon parallel iteration |
| **Install** | cargo add beach_map |
| **Links** | [repository](https://github.com/leudz/beach_map) · [documentation](https://docs.rs/beach_map) · [benchmark](https://users.rust-lang.org/t/beachmap-a-slotmap-implementation/26785) |

## Verdict

The only figures are the author's 2019 'small tests on my computer': iteration 8 times faster than SlotMap, but insertion 3 times slower than SlotMap and 1.5 times slower than HopSlotMap, with removal similar. That is the expected trade-off of keeping values densely packed, there is no code, hardware or data behind it, and slotmap's own DenseSlotMap makes the same trade.

**Why tier D:** Informal ratios in a forum announcement; no benchmark code, sizes, hardware or versions.

## Use it when

- Iteration over all values dominates and you still need stable versioned handles
- You want rayon parallel iteration over a slot map's values

## Skip it when

- Insert-heavy workloads, where the author measured 1.5x to 3x slower insertion
- You are comparing against slotmap's DenseSlotMap, which uses the same dense layout and was not in the comparison

## How it is fast

As described in 2019, ids hold an index plus a version (and double as a free list) and point into a dense data vector, so iteration is a plain walk over contiguous values with no holes to skip, while each keyed access goes through one extra indirection. Removal swap_removes the value, moving the last element into the hole.

## What it costs

- Extra indirection on every keyed access
- Removal moves the last element, so value order is not stable

## Problems with the evidence

- 2019 numbers from 'small tests on my computer' with no code or setup published
- Compared with SlotMap and HopSlotMap but not with DenseSlotMap, the slotmap type built for fast iteration
- The crate has changed since (now 0.3.1)

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> I made some small tests on my computer to see how my implementation compare performance wise:
>
> — [users.rust-lang.org/t/beachmap-a-slotmap-implementation/26785](https://users.rust-lang.org/t/beachmap-a-slotmap-implementation/26785)

> Insertion 3 times slower than SlotMap and 1.5 times slower than HopSlotMap
>
> — [users.rust-lang.org/t/beachmap-a-slotmap-implementation/26785](https://users.rust-lang.org/t/beachmap-a-slotmap-implementation/26785)

> Removal similar
>
> — [users.rust-lang.org/t/beachmap-a-slotmap-implementation/26785](https://users.rust-lang.org/t/beachmap-a-slotmap-implementation/26785)

> Iteration 8 times faster
>
> — [users.rust-lang.org/t/beachmap-a-slotmap-implementation/26785](https://users.rust-lang.org/t/beachmap-a-slotmap-implementation/26785)

> The implementation is simple, you have 3 vectors: ids, slots and data.
>
> — [users.rust-lang.org/t/beachmap-a-slotmap-implementation/26785](https://users.rust-lang.org/t/beachmap-a-slotmap-implementation/26785)

> version = "0.3.1"
>
> — [github.com/leudz/beach_map/blob/584442a236aa3fdb01fe08e0a594ea9bc28…](https://github.com/leudz/beach_map/blob/584442a236aa3fdb01fe08e0a594ea9bc283a551/Cargo.toml)

> let value = Some(self.data.swap_remove(data_index));
>
> — [github.com/leudz/beach_map/blob/584442a236aa3fdb01fe08e0a594ea9bc28…](https://github.com/leudz/beach_map/blob/584442a236aa3fdb01fe08e0a594ea9bc283a551/src/lib.rs)

</details>
