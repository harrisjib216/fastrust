# oxc_parser (JavaScript and TypeScript parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Arena-allocated JavaScript/TypeScript parser from the oxc project; about 2.7x-2.8x faster than swc_ecma_parser in its own November 2026 run, but slower than SWC's rewrite, SWC Next.

| | |
|---|---|
| **Beats** | swc_ecma_parser 47.0.2, SWC's production parser; also SWC Next 0.7.0 (swc_next_ecma_parser), SWC's rewrite, and earlier Biome's biome_js_parser |
| **Claimed result** | Criterion mean on a MacBook Pro M3 Max, 14 cores (2026-11-17), Oxc vs swc_ecma_parser vs SWC Next: cal.com.tsx single-thread 2.8 ms vs 7.6 ms vs 1.8 ms, without AST drop 2.8 ms vs 6.3 ms vs 1.8 ms, 14 copies in parallel 5.4 ms vs 15.4 ms vs 3.3 ms; typescript.js single-thread 17.5 ms vs 48.8 ms vs 14.5 ms, without drop 17.9 ms vs 39.8 ms vs 14.4 ms, parallel 29.0 ms vs 106.0 ms vs 21.9 ms. Peak RSS 11.6 MB vs 16.6 MB vs 7.9 MB (cal.com.tsx) and 53.3 MB vs 92.0 MB vs 35.6 MB (typescript.js). Oxc is 2.7x and 2.8x faster than swc_ecma_parser on one thread, 2.25x and 2.2x without drop and 2.85x and 3.7x in parallel, while SWC Next is 1.2x to 1.66x faster than Oxc (derived from page data). The earlier run on an M3 Max (Oxc 0.15.0, swc_ecma_parser 0.146.2): cal.com.tsx 3.4 ms vs 14.4 ms (4.28x), typescript.js 26.4 ms vs 91.0 ms (3.45x) |
| **Workload** | Parsing two fixtures into an AST: cal.com.tsx (1.06 MB of TSX) and typescript.js (8.2 MB of JavaScript); single-thread with AST drop timed, iter_with_large_drop without it, and one copy per physical core in parallel with rayon; mimalloc as the global allocator |
| **Metric** | time per parse (criterion mean); peak RSS for the memory table |
| **Hardware** | MacBook Pro M3 Max, 14 cores |
| **OS** | macOS 27.0.1 |
| **Toolchain** | Rust 1.100.0 (rust-toolchain.toml); release profile opt-level 3, lto = "fat", codegen-units = 1, panic = "abort"; criterion2 3.0.5; mimalloc-safe 0.1.70 |
| **Measured** | 2026-11-17 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; also published to npm as oxc-parser (NAPI and WASM) |
| **Install** | cargo add oxc_parser oxc_allocator oxc_span (or cargo add oxc --features ...) |
| **Links** | [repository](https://github.com/oxc-project/oxc) · [documentation](https://docs.rs/oxc_parser) · [benchmark](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/9dc757153c416f39b6350ce68b44a0f26bcee287/README.md) |

## Verdict

In the November 2026 run of oxc's own parser benchmark, Oxc 0.159.0 parsed cal.com.tsx in 2.8 ms against swc_ecma_parser's 7.6 ms and typescript.js in 17.5 ms against 48.8 ms, about 2.7x to 2.8x faster on one thread and 2.2x when AST drop time is left out. That is less than the 'at least 3x faster than swc' oxc.rs still states, which comes from the June 2024 run (4.28x and 3.45x). SWC's rewrite, SWC Next, was faster than Oxc in all six cases in the same run.

**Why tier A:** Criterion code, Cargo.lock, rust-toolchain.toml (1.100.0) and a fat-LTO release profile are in a public repository, and the README names the machine (MacBook Pro M3 Max, 14 cores), OS, crate versions and sample count. It is first-party: the repository belongs to the oxc project.

## Use it when

- Building JavaScript or TypeScript tooling in Rust (linters, bundlers, codemods) where parse time over many files matters
- You parse thousands of files and AST drop time matters, as in a bundler: the arena frees each tree at once

## Skip it when

- You already depend on swc's transform and codegen crates, whose AST types differ from Oxc's; switching parsers means switching the pipeline
- Parse speed alone decides it: SWC Next was 1.2x to 1.66x faster than Oxc in the same run, though it is at 0.x and newer

## How it is fast

Oxc allocates the whole AST in a bump arena (oxc_allocator), so building nodes is a pointer bump and freeing the tree is one deallocation instead of a recursive drop; that is why its single-thread and no-drop times match while swc's differ by about 9 ms on typescript.js. Spans are u32 offsets, identifiers borrow from the source text, and the lexer is hand-tuned with byte-class tables. SWC Next, which beat Oxc here, uses the same arena design.

## What it costs

- The AST lives in an arena tied to an Allocator lifetime, which makes ASTs harder to store or move between threads than owned trees
- oxc crates are at 0.x with frequent breaking releases (0.159 to 0.162 within three weeks)

## Problems with the evidence

- First-party benchmark in the oxc organisation; the headline on oxc.rs ('at least 3x faster than swc') dates from the June 2024 run and was not updated when the November 2026 run showed 2.7x to 2.8x
- Two fixtures only, both large; small files are not measured
- The README lists Oxc 0.159.0 and swc_ecma_parser 47.0.2 for the run, while Cargo.toml has since moved to 0.162.0 and 48.1.1 without a re-run
- Biome was dropped from the comparison in 2024 because its parser builds a lossless CST, which the README says is not an apples-to-apples comparison

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> SWC Next was fastest in all six CPU cases in the latest run. In single-thread mode, Oxc took 1.20–1.55x as long and SWC took 3.36–4.30x as long as SWC Next.
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/9dc757153c416f39b6350ce68b44a0f26bcee287/README.md)

> ### MacBook Pro M3 Max, 14 cores (2026-11-17)
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/9dc757153c416f39b6350ce68b44a0f26bcee287/README.md)

> Measured on macOS 27.0.1 with Rust 1.100.0, Oxc 0.159.0, `swc_ecma_parser` 47.0.2, SWC Next 0.7.0, `mimalloc-safe` 0.1.70 and Criterion2 3.0.5. The run uses 100 samples per case; parallel iterations parse 14 copies of the fixture.
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/9dc757153c416f39b6350ce68b44a0f26bcee287/README.md)

> | no-drop       | `2.8 ms` (1.56x) | `6.3 ms` (3.55x)  | `1.8 ms` (1.00x) | | parallel      | `5.4 ms` (1.66x) | `15.4 ms` (4.71x) | `3.3 ms` (1.00x) | | single-thread | `2.8 ms` (1.55x) | `7.6 ms` (4.30x)  | `1.8 ms` (1.00x) |
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/9dc757153c416f39b6350ce68b44a0f26bcee287/README.md)

> | no-drop       | `17.9 ms` (1.25x) | `39.8 ms` (2.77x)  | `14.4 ms` (1.00x) | | parallel      | `29.0 ms` (1.32x) | `106.0 ms` (4.83x) | `21.9 ms` (1.00x) | | single-thread | `17.5 ms` (1.20x) | `48.8 ms` (3.36x)  | `14.5 ms` (1.00x) |
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/9dc757153c416f39b6350ce68b44a0f26bcee287/README.md)

> | cal.com.tsx | `11.6 MB` (1.47x) | `16.6 MB` (2.10x) | `7.9 MB` (1.00x) | | typescript.js | `53.3 MB` (1.50x) | `92.0 MB` (2.58x) | `35.6 MB` (1.00x) |
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/9dc757153c416f39b6350ce68b44a0f26bcee287/README.md)

> In the latest `typescript.js` run, SWC takes 48.8ms with dropping versus 39.8ms without dropping.
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/9dc757153c416f39b6350ce68b44a0f26bcee287/README.md)

> lto           = "fat" codegen-units = 1
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/9dc757153c416f39b6350ce68b44a0f26bcee287/Cargo.toml)

> channel = "1.100.0"
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/9dc757153c416f39b6350ce68b44a0f26bcee287/rust-toolchain.toml)

> The numbers indicate that Oxc is at least 3 times faster than Swc and 5 times faster than Biome.
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/c1119b7bf96a2c44244b1eacb1cd99c6b236cc54/README.md)

> | single-thread | `3.4 ms` (1.00x) | `14.4 ms` (4.28x) | `18.3 ms` (5.42x) |
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/c1119b7bf96a2c44244b1eacb1cd99c6b236cc54/README.md)

> | single-thread | `26.4 ms` (1.00x) | `91.0 ms` (3.45x)  | `139.3 ms` (5.28x) |
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/c1119b7bf96a2c44244b1eacb1cd99c6b236cc54/README.md)

> oxc = "0.15.0"
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/c1119b7bf96a2c44244b1eacb1cd99c6b236cc54/Cargo.toml)

> swc_ecma_parser = { version = "0.146.2", features = ["typescript"] }
>
> — [github.com/oxc-project/bench-javascript-parser-written-in-rust/blob…](https://github.com/oxc-project/bench-javascript-parser-written-in-rust/blob/c1119b7bf96a2c44244b1eacb1cd99c6b236cc54/Cargo.toml)

> Oxc's parser is at least 3x faster than swc and 5x faster than Biome.
>
> — [oxc.rs/docs/guide/benchmarks](https://oxc.rs/docs/guide/benchmarks)

</details>
