# im_ternary_tree (TernaryTreeList persistent sequence)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Persistent collections](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Persistent 2-3 ternary tree list with finger-tree-style shallow ends; 1.4-3.2x faster than rpds' persistent vector at bulk build and tail push/pop, up to 33x slower at random reads.

| | |
|---|---|
| **Beats** | rpds 1.2.1 VectorSync (32-way persistent vector) and ListSync (persistent linked list); im/imbl not measured |
| **Claimed result** | 10k usize elements vs rpds: bulk build 218.00 µs vs 338.51 µs (1.55× faster); persistent tail append 1.179 ms vs 3.819 ms (3.24× faster); tail delete 2.063 ms vs 2.952 ms (1.43× faster); random reads 815.12 µs vs 24.873 µs (32.8× slower); 1k random updates 555.39 µs vs 429.08 µs (1.29× slower); head append 1.241 ms vs 538.62 µs for ListSync (2.30× slower); head delete 2.054 ms vs 205.66 µs (9.99× slower) |
| **Workload** | 10,000 usize elements: bulk build, persistent push/pop at head and tail, 10k random reads, 1k random-position updates and full iteration, all through immutable (non-_mut) APIs |
| **Metric** | Time per batch (Criterion point estimate) |
| **Hardware** | Apple M1 Pro (8 cores, 16 GB) |
| **OS** | macOS (Darwin 25.5.0), arm64 |
| **Toolchain** | rustc 1.94.0, Criterion 0.6.0 |
| **Measured** | 2026-08-26 |
| **Last commit** | 2026-08-26 |
| **Platforms** | Any Rust target (edition 2024) |
| **Install** | cargo add im_ternary_tree |
| **Links** | [repository](https://github.com/calcit-lang/ternary-tree.rs) · [documentation](https://docs.rs/im_ternary_tree) · [benchmark](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/docs/performance-optimization-2026-08-26.md) |

## Verdict

In the author's August 2026 comparison the ternary tree beats rpds VectorSync on bulk construction (1.55x), persistent tail append (3.24x) and tail delete (1.43x), but it is 32.8x slower on random reads, 1.29x slower on point updates, 1.42x slower to iterate, and 2.30x and 9.99x slower than ListSync on head push and pop. It is a reasonable double-ended persistent sequence, not a faster general persistent vector.

**Why tier A:** Criterion benchmark (benches/immutable_comparison) in the repository, with hardware, OS, rustc and Criterion versions and the exact commands stated; run by the crate's author.

## Use it when

- You need one immutable sequence that supports push and pop at both ends, slicing and concatenation
- Workloads are dominated by appending to or trimming the tail of a persistent list

## Skip it when

- Random access or point updates dominate: rpds' 32-way vector is 1.3-33x faster there
- You only push and pop at the head: a persistent linked list is 2.3-10x faster
- Mutation is acceptable: Vec and VecDeque are faster than any persistent structure

## How it is fast

Keeps the left and right ends of the tree shallow, finger-tree style, so pushes and pops at either end touch few nodes, and builds from an owned Vec in one pass without cloning elements; subtrees are shared through Arc.

## What it costs

- Atomic reference counting (Arc) on every shared node
- Elements in the middle of the tree may be deeply nested, so middle access and updates are slower than at the ends

## Problems with the evidence

- Compared against rpds only; the im/imbl vectors (RRB trees) most Rust code uses for persistent sequences were not measured
- Single machine, author-run, published with the optimisation write-up the numbers were produced for; the document is in Chinese
- The crate is still at version 0.0.x

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> 日期：2026-08-26
>
> — [github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db…](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/docs/performance-optimization-2026-08-26.md)

> 平台：Apple M1 Pro（8 核、16 GB），macOS Darwin 25.5.0，arm64
>
> — [github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db…](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/docs/performance-optimization-2026-08-26.md)

> 工具链：`rustc 1.94.0`，Criterion 0.6.0
>
> — [github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db…](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/docs/performance-optimization-2026-08-26.md)

> 对比对象为 `rpds 1.2.1`：
>
> — [github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db…](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/docs/performance-optimization-2026-08-26.md)

> | 从 `Vec`/iterator 批量构造 10k | 218.00 µs | `VectorSync` | 338.51 µs | ternary **1.55× 快** |
>
> — [github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db…](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/docs/performance-optimization-2026-08-26.md)

> | persistent 尾部追加 10k | 1.179 ms | `VectorSync` | 3.819 ms | ternary **3.24× 快** |
>
> — [github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db…](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/docs/performance-optimization-2026-08-26.md)

> | persistent 头部追加 10k | 1.241 ms | `ListSync` | 538.62 µs | ternary **2.30× 慢** |
>
> — [github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db…](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/docs/performance-optimization-2026-08-26.md)

> | 1k 次随机位置更新 | 555.39 µs | `VectorSync` | 429.08 µs | ternary **1.29× 慢** |
>
> — [github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db…](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/docs/performance-optimization-2026-08-26.md)

> | 10k 次随机读取 | 815.12 µs | `VectorSync` | 24.873 µs | ternary **32.8× 慢** |
>
> — [github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db…](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/docs/performance-optimization-2026-08-26.md)

> | persistent 尾部删除 10k | 2.063 ms | `VectorSync` | 2.952 ms | ternary **1.43× 快** |
>
> — [github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db…](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/docs/performance-optimization-2026-08-26.md)

> | persistent 头部删除 10k | 2.054 ms | `ListSync` | 205.66 µs | ternary **9.99× 慢** |
>
> — [github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db…](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/docs/performance-optimization-2026-08-26.md)

> Elements in the middle of the tree may be deeply nested, resulting in slower performance for accessing or modifying them.
>
> — [github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db…](https://github.com/calcit-lang/ternary-tree.rs/blob/3411b927debebbddfacf1db92f8f22f55dc7f84f/README.md)

</details>
