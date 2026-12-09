# Peisar (Markdown parser in Rust for Node.js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust with napi-rs bindings` · `Apache-2.0` · 🟢 active

> CommonMark/GFM Markdown parser written in Rust for Node.js; about 2x marked's throughput in its own benchmark, though its memory comparison leaves out native memory.

| | |
|---|---|
| **Beats** | marked (the pure-JavaScript Markdown parser), with markdown-it, showdown and micromark+GFM also measured |
| **Claimed result** | Ops/s, peisar vs marked: Base (528 B) 20,588 vs 9,653; Medium (4,542 B) 2,625 vs 1,329; Large (18,220 B) 723 vs 358 (about 2.0-2.1x, derived from page data). Average peak heap: 0.14 vs 4.71 MiB (base), 0.35 vs 15.29 MiB (large). |
| **Workload** | End-to-end Markdown-to-HTML rendering of a GFM sample (headings, task list, table, code block, autolinks) and 8x and 32x repetitions of it, output validated before timing |
| **Metric** | Throughput (ops/s) and average peak V8 heap (MiB) |
| **Toolchain** | Node.js 24.22.1; Peisar 1.2.3 |
| **Measured** | 2026-11 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Node.js (npm package with prebuilt native addons); Rust crate |
| **Install** | npm install peisar |
| **Links** | [repository](https://github.com/phothinmg/peisar) · [documentation](https://docs.rs/peisar) · [benchmark](https://github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d902ac981/peisar-book/src/docs/benchmarks.md) |

## Verdict

The throughput lead over marked is consistent at about 2x on all three document sizes (20,588 vs 9,653 ops/s on 528 B, 723 vs 358 on 18 KB), so the speed claim holds for this GFM sample. The memory claim does not: the benchmark reports V8 heapUsed, which does not count memory the Rust addon allocates outside the JavaScript heap, so Peisar's 0.14 MiB against marked's 4.71 MiB compares different things. The script also records RSS but the published page leaves it out.

**Why tier C:** First-party tinybench script in the repository and Node.js version stated, but no CPU or OS, and the figures were taken with Peisar 1.2.3 while the package is now 2.2.

## Use it when

- Server-side rendering of many Markdown documents in Node.js where marked or markdown-it is a measured hotspot

## Skip it when

- You rely on the marked or markdown-it plugin ecosystems or their exact output
- Browser or edge runtimes without native addons
- You picked it for memory: the published heap figures exclude its native allocations

## How it is fast

Parsing and HTML rendering run in compiled Rust; only the source string goes in and the HTML string comes back across Node-API, so the per-node objects and regex passes of JavaScript parsers stay off the V8 heap.

## What it costs

- Native addon per platform
- Smaller extension ecosystem than marked or markdown-it

## Problems with the evidence

- Heap figures come from process.memoryUsage().heapUsed, which excludes the Rust addon's own allocations; RSS is measured but not published
- Measured with Peisar 1.2.3; the package is now 2.2 and the page has not been regenerated for it
- No hardware or OS given; one synthetic sample document repeated to make the larger sizes

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | Base (528 B) | 20,588 | 9,653 | 7,886 | 2,155 | 901 |
>
> — [github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d90…](https://github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d902ac981/peisar-book/src/docs/benchmarks.md)

> | Medium (4,542 B) | 2,625 | 1,329 | 1,001 | 345 | 111 |
>
> — [github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d90…](https://github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d902ac981/peisar-book/src/docs/benchmarks.md)

> | Large (18,220 B) | 723 | 358 | 261 | 80 | 25 |
>
> — [github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d90…](https://github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d902ac981/peisar-book/src/docs/benchmarks.md)

> | Base | 0.14 | 4.71 | 6.07 | 20.25 | 58.62 |
>
> — [github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d90…](https://github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d902ac981/peisar-book/src/docs/benchmarks.md)

> | Large | 0.35 | 15.29 | 21.01 | 63.88 | 86.15 |
>
> — [github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d90…](https://github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d902ac981/peisar-book/src/docs/benchmarks.md)

> - Peisar 1.2.3 on Node.js 24.22.1 for the results below
>
> — [github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d90…](https://github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d902ac981/peisar-book/src/docs/benchmarks.md)

> | Scenario | peisar | marked | markdown-it | showdown | micromark |
>
> — [github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d90…](https://github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d902ac981/peisar-book/src/docs/benchmarks.md)

> peakHeapUsed = Math.max(peakHeapUsed, current.heapUsed);
>
> — [github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d90…](https://github.com/phothinmg/peisar/blob/72006c4128e4a795504fc86b7685c30d902ac981/bench/src/index.js)

</details>
