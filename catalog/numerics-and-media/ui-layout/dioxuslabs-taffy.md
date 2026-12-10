# taffy (Flexbox, Grid and Block layout)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [UI layout](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Pure-Rust CSS Flexbox, Grid and Block layout used by Servo, Bevy, Zed and Slint; 1.2x to 1.6x faster than Yoga on most Flexbox trees and over 10x on deep auto-sized ones.

| | |
|---|---|
| **Beats** | Yoga v3.2.1 (C++, compiled with -O3) through the yoga 0.5.0 Rust bindings |
| **Claimed result** | Layout time, Yoga v3.2.1 vs taffy e747f6e. yoga 'huge nested': 1,000 nodes 328.24 µs vs 250.23 µs; 10,000 nodes 3.2892 ms vs 2.6947 ms; 100,000 nodes 41.686 ms vs 32.871 ms. Wide trees: 1,000 468.66 µs vs 471.14 µs; 10,000 4.8667 ms vs 4.8032 ms; 100,000 63.304 ms vs 58.111 ms. Absolutely positioned leaves: 1,000 408.51 µs vs 259.91 µs; 10,000 4.3898 ms vs 2.7890 ms; 100,000 56.490 ms vs 41.270 ms. Deep, random size: 4,000 1.7937 ms vs 1.8160 ms; 10,000 4.4436 ms vs 4.5843 ms; 100,000 63.555 ms vs 69.952 ms. Deep, auto size: 4,000 32.872 ms vs 4.7357 ms; 10,000 103.19 ms vs 11.894 ms; 100,000 2.3502 s vs 164.24 ms. Super deep: 150 nodes at depth 50 61.132 ms vs 179.02 µs; 300 nodes at depth 100 'did not finish (>9min)' vs 366.89 µs. That is 1.31x, 1.22x and 1.27x faster on huge nested; 0.99x, 1.01x and 1.09x on wide; 1.57x, 1.57x and 1.37x on absolute leaves; 0.99x, 0.97x and 0.91x (taffy up to 1.10x slower) on deep random trees; 6.9x, 8.7x and 14.3x on deep auto-sized trees; 341x on super deep (ratios derived from page data) |
| **Workload** | Computing Flexbox layout for pre-built trees (tree creation not timed): Yoga's 'huge nested' tree, wide two-level trees, absolutely positioned leaves, binary trees 12 to 17 levels deep with random or auto (flex-grow 1, 10px margin) sizes, and 'super deep' trees 50 and 100 levels deep; criterion time per layout. |
| **Metric** | time per layout |
| **Hardware** | 2021 MacBook Pro, Apple M1 Pro |
| **Toolchain** | Yoga v3.2.1 compiled by the yoga 0.5.0 crate as C++20 with -O3; rustc version and flags not stated |
| **Measured** | 2026-10 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any; no_std with alloc |
| **Install** | cargo add taffy |
| **Links** | [repository](https://github.com/DioxusLabs/taffy) · [documentation](https://docs.rs/taffy) · [benchmark](https://github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388106173/README.md#benchmarks-vs-yoga) |

## Verdict

In the maintainers' October 2026 run, taffy computed Flexbox layout 1.2x to 1.6x faster than Yoga 3.2.1 on the yoga 'huge nested' and absolutely-positioned-leaves trees, level to 1.09x faster on wide trees, and 7x to 14x faster on deep auto-sized trees, where Yoga's time grows sharply; a 50-level tree took Yoga 61 ms against taffy's 179 µs. It lost only on deep randomly sized trees, by 1% to 10%.

**Why tier C:** First-party numbers with the machine and both library versions stated and the criterion suite public in the repository, but no rustc version or flags are given.

## Use it when

- You are building a UI framework or renderer in Rust and would otherwise bind Yoga, especially with deeply nested auto-sized flex containers.
- You need CSS Grid or Block layout as well as Flexbox; Yoga implements only Flexbox.

## Skip it when

- Your trees are wide and shallow, or deep with mostly explicit sizes: taffy was level with Yoga on wide trees and 1% to 10% slower on deep trees whose node sizes were randomly chosen, mostly fixed lengths.
- You need byte-for-byte compatibility with React Native's layout, which is Yoga's reference behaviour.
- You need text layout: neither library measures text, and you must supply a measure function.

## How it is fast

Each node keeps a small cache of nine layout results keyed by the known dimensions and available space it was measured with, so the repeated measure-then-lay-out passes Flexbox makes over nested auto-sized children hit the cache instead of recursing again. The README gives no explanation for the gap, but it is largest exactly where re-measurement compounds with depth.

## What it costs

- A different implementation of the CSS spec than Yoga, so edge cases can lay out differently from React Native.
- Per-node layout caches use memory on every node.

## Problems with the evidence

- Benchmarks are run and published by taffy's maintainers; Yoga is reached through community Rust bindings, though layout itself is one FFI call per tree.
- The rows at 100,000 nodes need the benches crate's `large` feature, and the Yoga super-deep rows its `yoga-super-deep` feature, because Yoga is so slow there.
- The README's previous table (Yoga at commit ba27f9d through yoga 0.4.0, taffy 0.3, 2023) had Yoga faster on wide trees at 10,000 and 100,000 nodes (7.1007 ms vs 8.3395 ms and 135.78 ms vs 247.42 ms); taffy has since closed that gap.
- The super-deep benchmark changed shape between the two tables, so its 2023 and 2026 rows are not comparable.
- The only third-party figure found is a one-line claim in the November 2026 README of Rosin, a competing Rust GUI library with its own layout solver: its ~10,000-node stress tree, which it calls comparable to Yoga's 'huge nested 10k', lays out in ~1.8 ms on an M1 MacBook Air, '~2.3x faster than Yoga and Taffy'; it gives no separate taffy or Yoga timings or versions, so it does not separate the two.

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-10</summary>

> - Run on a 2021 MacBook Pro with M1 Pro processor using [criterion](https://github.com/bheisler/criterion.rs) - The benchmarks measure layout computation only. They do not measure tree creation. - Yoga benchmarks were run via the [yoga](https://github.com/bschwind/yoga-rs) crate (Rust bindings), version 0.5.0
>
> — [github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388…](https://github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388106173/README.md)

> | Benchmark                     | Node Count | Depth | Yoga ([v3.2.1])        | Taffy ([e747f6e]) |
>
> — [github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388…](https://github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388106173/README.md)

> | yoga 'huge nested'            | 1,000      | 3     | 328.24 µs              | 250.23 µs         | | yoga 'huge nested'            | 10,000     | 4     | 3.2892 ms              | 2.6947 ms         | | yoga 'huge nested'            | 100,000    | 5     | 41.686 ms              | 32.871 ms         | | big trees (wide)              | 1,000      | 2     | 468.66 µs              | 471.14 µs         | …
>
> — [github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388…](https://github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388106173/README.md)

> | big trees (deep, random size) | 4,000      | 12    | 1.7937 ms              | 1.8160 ms         | | big trees (deep, random size) | 10,000     | 14    | 4.4436 ms              | 4.5843 ms         | | big trees (deep, random size) | 100,000    | 17    | 63.555 ms              | 69.952 ms         | | big trees (deep, auto size)   | 4,000      | 12    | 32.872 ms              | 4.7357 ms         | …
>
> — [github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388…](https://github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388106173/README.md)

> [v3.2.1]: https://github.com/facebook/yoga/commit/042f5013152eb81c1552dec945b88f7b95ca350f [e747f6e]: https://github.com/DioxusLabs/taffy/commit/e747f6e5b94e7b0586d807aeb681b48f9a005f04
>
> — [github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388…](https://github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388106173/README.md)

> // Yoga is particularly slow at these benchmarks, so we gate them behind a separate feature flag
>
> — [github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388…](https://github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388106173/benches/benches/flexbox.rs)

> | wide/10_000 nodes (2-level hierarchy)        | 7.1007 ms | 7.1008 ms | 8.3395 ms | +17.44%               | | wide/100_000 nodes (2-level hierarchy)       | 135.78 ms | 241.34 ms | 247.42 ms | -                     |
>
> — [github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388…](https://github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388106173/benches/results-2023-02-08.md)

> - Upgrade to Yoga  [v3.2.1](https://github.com/facebook/yoga/commit/042f5013152eb81c1552dec945b88f7b95ca350f) (committed on: 13th Dec 2024)
>
> — [github.com/bschwind/yoga-rs/blob/4a11d713c2f24ca5430b18105ceb53ff99…](https://github.com/bschwind/yoga-rs/blob/4a11d713c2f24ca5430b18105ceb53ff99c98434/CHANGELOG.md)

> .std("c++20") 		.flag("-fno-omit-frame-pointer") 		.flag("-fexceptions") 		.flag("-Wall") 		.flag("-O3")
>
> — [github.com/bschwind/yoga-rs/blob/4a11d713c2f24ca5430b18105ceb53ff99…](https://github.com/bschwind/yoga-rs/blob/4a11d713c2f24ca5430b18105ceb53ff99c98434/build.rs)

> /// The number of cache entries for each node in the tree const CACHE_SIZE: usize = 9;
>
> — [github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388…](https://github.com/DioxusLabs/taffy/blob/6d53ad8f1512974d8bdeb9d1a298702388106173/src/tree/cache.rs)

> It lays out ~10,000 nodes in ~1.8ms on an M1 MacBook Air, which is ~2.3x faster than [Yoga](https://github.com/facebook/yoga) and [Taffy](https://github.com/DioxusLabs/taffy).
>
> — [github.com/sailbrush/rosin/blob/8e9ab709c441e1424197f562361462068fc…](https://github.com/sailbrush/rosin/blob/8e9ab709c441e1424197f562361462068fcee598/README.md)

> // Comparable to the yoga 'huge nested 10k' benchmark.
>
> — [github.com/sailbrush/rosin/blob/8e9ab709c441e1424197f562361462068fc…](https://github.com/sailbrush/rosin/blob/8e9ab709c441e1424197f562361462068fcee598/rosin/examples/stress.rs)

</details>
