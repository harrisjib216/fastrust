# ferromark (Markdown to HTML)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Arena-based CommonMark and GFM renderer that its authors measured at 2.35x-2.72x pulldown-cmark's throughput and 5x-7x comrak's.

| | |
|---|---|
| **Beats** | pulldown-cmark 0.13.4 (Parser::new_ext plus html::push_html, with tables, strikethrough and task lists in the extension lane); comrak and markdown-rs in the same run |
| **Claimed result** | Ferromark throughput relative to each library, 57 documents, fresh calls (reuse): Linux on AMD EPYC, pulldown-cmark 2.35x (2.43x), Comrak 5.10x (5.51x), markdown-rs 106.55x (118.08x); macOS on Apple M4 Pro, pulldown-cmark 2.72x (2.77x), Comrak 7.14x (8.45x) |
| **Workload** | Render 57 frozen Markdown documents (37 to 113,609 bytes) to HTML through each library's public API, one engine at a time in alternating 10 ms windows, three process rounds, aggregated as an equal-document geometric mean. Fresh mode builds and drops the parser and an owned output for every call; reuse keeps state where the API allows. Optional syntax is off apart from tables, strikethrough and task lists in the extension lane. |
| **Metric** | throughput |
| **Hardware** | AMD EPYC VM, 15.4 GB RAM (Blacksmith runner); Apple M4 Pro VM, 24 GB RAM |
| **OS** | Linux 6.6.141; macOS 26.3 |
| **Toolchain** | rustc 1.99.0-nightly (2026-07-19), -C target-cpu=generic, opt-level 3, fat LTO, codegen-units 1, panic abort, no PGO; all engines allocate through mimalloc |
| **Measured** | 2026-10-01 |
| **Last commit** | 2026-11-30 |
| **Platforms** | portable; native Node.js bindings |
| **Install** | cargo add ferromark |
| **Links** | [repository](https://github.com/sebastian-software/ferromark) · [documentation](https://docs.rs/ferromark) · [benchmark](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/README.md) |

## Verdict

Its October 2026 reports measure 2.35x pulldown-cmark's throughput on a Linux EPYC VM and 2.72x on an Apple M4 Pro VM over 57 documents on which the two produce the same HTML, with pinned sources, compiler, flags and raw samples published. The measurements are all first-party and on a corpus the authors chose, but the method is unusually careful and the gap is consistent across both platforms and both the fresh and reuse modes.

**Why tier A:** Public harness, pinned engine sources and lock file, rustc version, RUSTFLAGS and profile settings, and the host CPU, memory and OS are all in the published report.

## Use it when

- Markdown rendering is a measurable cost: static site builds over many documents, or rendering on request
- You want an inspectable tree (unlike pulldown-cmark's event stream) without comrak's cost
- You also render Markdown from Node.js and want one engine for both

## Skip it when

- You need an MSRV below 1.95
- You need the pull-parser event stream that much of the Rust ecosystem (mdBook, rustdoc-style tooling) is written against
- You need GitHub-identical rendering: comrak is what crates.io, docs.rs and GitLab use

## How it is fast

It parses into an arena-allocated tree (bumpalo) rather than a heap of boxed nodes, reuses buffers between calls, finds special characters with memchr and SIMD byte scans, and keeps short strings inline. The v2 engine started from the OX-Content parser, which was itself only 1.3x-1.4x behind it in the same run.

## What it costs

- MSRV 1.95
- A young crate: 2.0.0, 3.0.0 and 4.0.0 shipped within seven weeks (2026-09-21 to 2026-11-06), with breaking API changes in each
- About 90 unsafe occurrences in the source

## Problems with the evidence

- All numbers are first-party, on a corpus the authors chose; no independent benchmark includes ferromark yet
- Measured with ferromark 2.4.0's engine (source 9af95fc3); the crate is now 4.1.0, whose changelog says plain rendering keeps its defaults but publishes no newer comparison
- Every engine was built on a pinned nightly with target-cpu=generic and allocated through mimalloc, not the system allocator most applications use
- Both hosts are shared virtual machines, and the reports call their balanced timing profile thinner evidence than their standard one; the ratios agree across the two platforms
- Comrak and markdown-rs were measured through separate adapters in the same campaign and differ in features (comrak builds a full AST with GFM extensions)

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> | Native | pulldown-cmark | 57/57 | 2.35× | 2.43× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/README.md)

> | Native | markdown-rs | 57/57 | 106.55× | 118.08× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/README.md)

> | Native | Comrak | 57/57 | 5.10× | 5.51× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/README.md)

> Machine: AMD EPYC, 15.4 GB RAM, Linux 6.6.141. Measurement dates: 2026-10-01, source `9af95fc3`.
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/README.md)

> Inspect round spread before making a performance claim; the balanced profile has less timing evidence than standard.
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/README.md)

> | Native | pulldown-cmark | 57/57 | 2.72× | 2.77× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-macos-arm64/README.md)

> | Native | Comrak | 57/57 | 7.14× | 8.45× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-macos-arm64/README.md)

> Machine: Apple M4 Pro (Virtual), 24 GB RAM, macOS 26.3.
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-macos-arm64/README.md)

> | pulldown-cmark | 0.13.4 from the seeded lock |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/native/PROVENANCE.md)

> Rust: `rustc 1.99.0-nightly (9f36de775 2026-07-19)`
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/native/PROVENANCE.md)

> `RUSTFLAGS`: `-C target-cpu=generic`; optimization level 3, fat LTO, 1 codegen unit, panic abort. No PGO in the default build.
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/native/PROVENANCE.md)

> every engine already allocates through the same mimalloc
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/native/PROVENANCE.md)

> pulldown_cmark::Parser::new_ext(source, self.options),
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/native/harness/worker.rs)

> options.set(pulldown_cmark::Options::ENABLE_TABLES, gfm);
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/native/harness/worker.rs)

> name = "ferromark" version = "2.4.0"
>
> — [github.com/sebastian-software/ferromark/blob/9af95fc3175bc7c2a19968…](https://github.com/sebastian-software/ferromark/blob/9af95fc3175bc7c2a199682ba3e6a1c276bfdad9/Cargo.toml)

> Rust requires **1.95 or newer**.
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/README.md)

> Arena allocation, reusable buffers, specialized byte   scans, and SIMD reduce parser and renderer work.
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/README.md)

> Ferromark v2 starts from the MIT-licensed OX-Content source snapshot below.
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/UPSTREAM.md)

> | Native | OX-Content* | 57/57 | 1.40× | 1.37× |
>
> — [github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039d…](https://github.com/sebastian-software/ferromark/blob/eb4bbf03428f5017ab039dc667e6bf37e9acdc16/docs/reports/2026-10-01-blacksmith-linux-x86-64/README.md)

</details>
