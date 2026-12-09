# statemap (Rust rewrite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🔴 abandoned

> Joyent's statemap renderer, rewritten from C to naive Rust in 2018 and measured 1.4x to 1.5x faster than the careful C version, mostly thanks to std's cache-friendly B-tree.

| | |
|---|---|
| **Beats** | statemap's previous implementation: a carefully written C core (intrusive AVL tree) in a node.js add-on, compiled with GCC 7.3.0 -O2 |
| **Claimed result** | Laptop, pg-zfs.out (3943472 records, 24999 rectangles): C/node.js real 0m11.800s vs Rust real 0m8.072s, described as my naive Rust was ~32% faster than my carefully implemented C (the node.js-only version took 1m23.092s). SmartOS rerun on one core: cpu_clk_unhalted.thread_p 32,166,437,125 (GCC) vs 23,127,271,226 (Rust), -28.1%; inst_retired.any_p 49,110,875,829 vs 48,752,136,699, -0.7%; CPI drops from 0.65 to 0.47. That is 1.39x to 1.46x faster (derived from page data). |
| **Workload** | Ingesting a ~30 MB compressed trace of 3.5M state changes, coalescing it to 25,000 rectangles and rendering a ~6 MB SVG statemap |
| **Metric** | time and CPU cycles |
| **Hardware** | Xeon E3-1270 v3 (Haswell, 3.5 GHz), one logical CPU of one core, for the counter run; the first timing was on the author's laptop |
| **OS** | SmartOS (counter run) |
| **Toolchain** | rustc 1.29.0 --release; C built with GCC 7.3.0 -O2 (Clang also tried) |
| **Measured** | 2018-09-28 |
| **Last commit** | 2020-03-20 |
| **Platforms** | Any platform Rust targets (command-line tool producing SVG) |
| **Install** | Build from the repository with cargo build --release (not published on crates.io) |
| **Links** | [repository](https://github.com/joyent/statemap) · [benchmark](https://bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-rust/) |

## Verdict

The naive Rust rewrite rendered the same 3.9-million-record input in 8.072 s against 11.800 s for the C/node.js version (about 1.46x), and a controlled single-core rerun on a Xeon E3-1270 v3 confirmed it: 23.1 billion vs 32.2 billion cycles (-28.1%) for nearly the same instruction count. The author attributes much of the gap to std's B-tree (BTreeSet) beating the C version's intrusive AVL tree on cache behaviour, and says Clang improved the C build only a little.

**Why tier C:** First-party; toolchains (GCC 7.3.0 -O2, rustc 1.29.0 --release) and the server are stated and both implementations are in the public repository, but the input trace is private and each counter is a single run.

## Use it when

- Rendering large statemaps from DTrace or other state-transition traces, where the old C/node.js path was slow

## Skip it when

- You expect ongoing maintenance: the repository has been idle since 2020

## How it is fast

Rectangles awaiting coalescing are kept ordered in a std BTreeSet, whose multi-key nodes fit cache lines better than the C version's binary AVL tree, cutting L1 misses by 92% and L2 hits by 94% for the same instruction count; serde parses the JSON input.

## What it costs

- Uses more stores and memory traffic per instruction than the C version (all_stores +69.4%)

## Problems with the evidence

- The laptop comparison's C version still rendered SVG in node.js, so it is not pure C against pure Rust
- Single runs per counter on one private input trace
- The author attributes much of the gap to data-structure choice (B-tree vs intrusive AVL tree), not to the language
- At some rectangle counts the Rust version showed spikes from HashMap probing before resizes, fixed in the experiment by switching to BTreeMap

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-09</summary>

> % time ./statemap-js/bin/statemap ./pg-zfs.out > js.svg  real	1m23.092s
>
> — [bcantrill.dtrace.org/2018/09/18/falling-in-love-with-rust/](https://bcantrill.dtrace.org/2018/09/18/falling-in-love-with-rust/)

> % time ./statemap-c/bin/statemap ./pg-zfs.out > c.svg  real	0m11.800s
>
> — [bcantrill.dtrace.org/2018/09/18/falling-in-love-with-rust/](https://bcantrill.dtrace.org/2018/09/18/falling-in-love-with-rust/)

> $ time ./statemap.rs/target/release/statemap ./pg-zfs.out > rs.svg 3943472 records processed, 24999 rectangles  real	0m8.072s
>
> — [bcantrill.dtrace.org/2018/09/18/falling-in-love-with-rust/](https://bcantrill.dtrace.org/2018/09/18/falling-in-love-with-rust/)

> Yes, you read that correctly: my naive Rust was ~32% faster than my carefully implemented C.
>
> — [bcantrill.dtrace.org/2018/09/18/falling-in-love-with-rust/](https://bcantrill.dtrace.org/2018/09/18/falling-in-love-with-rust/)

> I rewrote the hot loop in C, and then dropped that into a node.js add-on (allowing the SVG-rendering code to remain in JavaScript).
>
> — [bcantrill.dtrace.org/2018/09/18/falling-in-love-with-rust/](https://bcantrill.dtrace.org/2018/09/18/falling-in-love-with-rust/)

> To explore this, I ran some statemap rendering tests on SmartOS on a single-socket Haswell server (Xeon E3-1270 v3) running at 3.50GHz. The C version was compiled with GCC 7.3.0 with -O2 level optimizations; the Rust version was compiled with 1.29.0 with --release.
>
> — [bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-r…](https://bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-rust/)

> cpustat was used to gather CPU performance counter data, with one number denoting one run with pic0 programmed to that CPU performance counter. The input file (~30MB compressed) contains 3.5M state changes, and in the default config will generate a ~6MB SVG.
>
> — [bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-r…](https://bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-rust/)

> cpu_clk_unhalted.thread_p 32,166,437,125 23,127,271,226 -28.1%
>
> — [bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-r…](https://bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-rust/)

> inst_retired.any_p 49,110,875,829 48,752,136,699 -0.7%
>
> — [bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-r…](https://bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-rust/)

> mem_uops_retired.all_stores 3,911,589,945 6,627,038,769 69.4%
>
> — [bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-r…](https://bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-rust/)

> The cycles per instruction (CPI) drops from 0.65 to 0.47, indicating much better memory behavior
>
> — [bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-r…](https://bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-rust/)

> For the C version, this is a binary search tree (an AVL tree), but Rust (interestingly) doesn’t offer a binary search tree – and it is instead implemented with a BTreeSet, which implements a B-tree.
>
> — [bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-r…](https://bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-rust/)

> it improved things a little but not enough to approach the performance of the Rust implementation.
>
> — [bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-r…](https://bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-rust/)

> for statemaps, the default number of rectangles is 25,000.
>
> — [bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-r…](https://bcantrill.dtrace.org/2018/09/28/the-relative-performance-of-c-and-rust/)

</details>
