# atone (incrementally resized Vec/VecDeque)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A VecDeque-like vector that spreads each resize across later pushes, cutting the worst single push from 2.4 ms (Vec) to 26 µs at the same mean cost, in its README benchmark.

| | |
|---|---|
| **Beats** | std Vec and VecDeque, which move every element at once when they grow |
| **Claimed result** | Vec max: 2.440556ms, mean: 25ns; VecDeque max: 4.512806ms, mean: 25ns; atone::Vc max: 25.789µs, mean: 26ns. Worst-case push about 95x lower than Vec and 175x lower than VecDeque (derived from page data). |
| **Workload** | Many back-to-back pushes onto a growing vector, timing each push individually. |
| **Metric** | latency (max and mean per push) |
| **Measured** | 2020-07 |
| **Last commit** | 2026-11-15 |
| **Platforms** | Any target; MSRV 1.73 |
| **Install** | cargo add atone |
| **Links** | [repository](https://github.com/jonhoo/atone) · [documentation](https://docs.rs/atone) · [benchmark](https://github.com/jonhoo/atone/blob/f078bcc1eb42a69bdc138ae5ce8faf6713f3d6bd/README.md) |

## Verdict

Its claim is about tail latency, not throughput, and the README's push benchmark shows exactly that: the worst single push fell from 2.44 ms (Vec) and 4.51 ms (VecDeque) to 25.8 µs, about 95x and 175x, while the mean stayed at 25-26 ns. It is a simple, single-run benchmark, and access and iteration are marginally slower while a resize is in progress.

**Why tier C:** First-party, one run of a "silly, but illustrative" benchmark (benches/vroom.rs) with no hardware or toolchain stated.

## Use it when

- A vector keeps growing over a long-running service and tail latency matters more than raw throughput

## Skip it when

- You need contiguous memory or slices: atone is backed by VecDeques and offers no &[T] view
- You can preallocate (Vec::with_capacity) or throughput dominates; the mean push is no faster

## How it is fast

When it runs out of capacity it allocates the larger buffer but moves only a few elements per subsequent push, keeping both the old and new VecDeques until the move completes, so no single push pays for copying the whole vector.

## What it costs

- Access and iteration are marginally slower during a resize because they check two buffers
- Slightly larger on the stack than Vec

## Problems with the evidence

- A single illustrative run from 2020 with no machine stated
- The old buffer is kept until the incremental move finishes, so memory is reclaimed later than with Vec

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> Vec max: 2.440556ms, mean: 25ns VecDeque max: 4.512806ms, mean: 25ns atone::Vc max: 25.789µs, mean: 26ns
>
> — [github.com/jonhoo/atone/blob/f078bcc1eb42a69bdc138ae5ce8faf6713f3d6…](https://github.com/jonhoo/atone/blob/f078bcc1eb42a69bdc138ae5ce8faf6713f3d6bd/README.md)

> There is a silly, but illustrative benchmark in `benches/vroom.rs`. It just runs lots of pushes back-to-back, and measures how long each one takes.
>
> — [github.com/jonhoo/atone/blob/f078bcc1eb42a69bdc138ae5ce8faf6713f3d6…](https://github.com/jonhoo/atone/blob/f078bcc1eb42a69bdc138ae5ce8faf6713f3d6bd/README.md)

> Access operations are marginally slower as they must check two vectors.
>
> — [github.com/jonhoo/atone/blob/f078bcc1eb42a69bdc138ae5ce8faf6713f3d6…](https://github.com/jonhoo/atone/blob/f078bcc1eb42a69bdc138ae5ce8faf6713f3d6bd/README.md)

> it is backed by `VecDeque`s, which means that this is the case even after the resize has completed.
>
> — [github.com/jonhoo/atone/blob/f078bcc1eb42a69bdc138ae5ce8faf6713f3d6…](https://github.com/jonhoo/atone/blob/f078bcc1eb42a69bdc138ae5ce8faf6713f3d6bd/README.md)

</details>
