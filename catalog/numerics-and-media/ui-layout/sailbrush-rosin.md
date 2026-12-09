# Rosin (layout solver)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [UI layout](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> GUI library whose Subform-style single-pass layout claims to lay out 10,000 nodes in 1.8 ms, 2.3x faster than Yoga and Taffy.

| | |
|---|---|
| **Beats** | Yoga (C++ flexbox) and Taffy |
| **Claimed result** | ~10,000 nodes laid out in ~1.8ms on an M1 MacBook Air, ~2.3x faster than Yoga and Taffy |
| **Workload** | Lay out about 10,000 nested nodes on window resize (stress example with 11,112 nodes, comparable to Yoga's 'huge nested 10k' benchmark) |
| **Metric** | time per layout pass |
| **Hardware** | Apple M1 MacBook Air |
| **OS** | macOS |
| **Measured** | 2026-02 |
| **Last commit** | 2026-11-27 |
| **Platforms** | macOS first; other desktop platforms in progress |
| **Install** | cargo add rosin |
| **Links** | [repository](https://github.com/sailbrush/rosin) · [documentation](https://docs.rs/crate/rosin) · [benchmark](https://github.com/sailbrush/rosin/blob/8e9ab709c441e1424197f562361462068fcee598/README.md) |

## Verdict

The README says Rosin lays out about 10,000 nodes in about 1.8 ms on an M1 MacBook Air, about 2.3x faster than Yoga and Taffy, measured with a stress example of 11,112 nodes modelled on Yoga's 'huge nested 10k' benchmark. No Yoga or Taffy timings, versions or harness are published, and Rosin solves a simpler Subform-style single-pass layout rather than flexbox, so the two do different work.

**Why tier C:** First-party figure with the stress example in the repository; the comparison numbers for Yoga and Taffy aren't shown.

## Use it when

- You are building a Rust desktop GUI and accept Rosin's own layout model

## Skip it when

- You need CSS flexbox or grid semantics, which Yoga and Taffy implement
- You need a stable, cross-platform toolkit today

## How it is fast

Layout is solved in a single pass similar to Flutter's constraint model, with frequently used data kept in contiguous arrays; flexbox engines such as Yoga and Taffy may measure children several times per pass.

## What it costs

- Non-standard layout model
- Young library with a changing API

## Problems with the evidence

- Yoga and Taffy timings, versions and machine aren't published
- Different layout algorithm from flexbox, so the work per node differs
- The README says the code has yet to be seriously optimised

## Evidence

<details>
<summary>2 quotes from the sources, checked 2026-12-09</summary>

> It lays out ~10,000 nodes in ~1.8ms on an M1 MacBook Air, which is ~2.3x faster than [Yoga](https://github.com/facebook/yoga) and [Taffy](https://github.com/DioxusLabs/taffy).
>
> — [github.com/sailbrush/rosin/blob/8e9ab709c441e1424197f562361462068fc…](https://github.com/sailbrush/rosin/blob/8e9ab709c441e1424197f562361462068fcee598/README.md)

> // Create 11,112 nodes that need their layout recalculated on resize. // Comparable to the yoga 'huge nested 10k' benchmark.
>
> — [github.com/sailbrush/rosin/blob/8e9ab709c441e1424197f562361462068fc…](https://github.com/sailbrush/rosin/blob/8e9ab709c441e1424197f562361462068fcee598/rosin/examples/stress.rs)

</details>
