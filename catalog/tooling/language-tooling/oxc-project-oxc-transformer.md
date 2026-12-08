# oxc_transformer (TypeScript/JSX transform and lowering)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Oxc's TypeScript/JSX transformer and syntax lowering; its May 2025 Rust benchmark ran parse-transform-print 3.4x-4.2x faster than swc on one thread.

| | |
|---|---|
| **Beats** | swc 25.0.0 with swc_ecma_transforms 19.0.0 (TypeScript strip, React automatic runtime, compat passes es2022 down to es2016) and swc codegen; the Node.js run compares the oxc-transform and @swc/core npm packages |
| **Claimed result** | Parse, transform (target es2015) and codegen, criterion, Oxc vs swc: cal.com.tsx single-thread 11.3 ms vs 38.1 ms (3.37x), without AST drop 11.3 ms vs 38.1 ms (3.36x), one copy per core in parallel 20.6 ms vs 83.1 ms (4.03x); typescript.js single-thread 80.3 ms vs 338.0 ms (4.21x), without drop 80.6 ms vs 337.9 ms (4.19x), parallel 130.3 ms vs 725.2 ms (5.57x). Peak RSS 26.3 MB vs 30.9 MB and 137.8 MB vs 148.5 MB. Node.js bindings on GitHub Actions ubuntu-latest (an older run of oxc-transform 0.38 vs @swc/core 1.9.3): 3.03x to 5.71x faster than swc across four files |
| **Workload** | The full pipeline a transpiler runs per file: parse, semantic analysis (Oxc) or resolver (swc), strip TypeScript, React automatic JSX, lower to ES2015, print; on cal.com.tsx and typescript.js, single-thread, with iter_with_large_drop, and one copy per physical core with rayon. The Node.js run transforms four files (124 to 10,777 lines) with and without source maps and React refresh. |
| **Metric** | time per file (criterion); peak RSS |
| **Toolchain** | Rust 1.87.0 (rust-toolchain.toml); release profile opt-level 3, lto = "fat", codegen-units = 1, panic = "abort"; mimalloc |
| **Measured** | 2025-05-24 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any Rust target; also published to npm as oxc-transform (NAPI and WASM) |
| **Install** | cargo add oxc --features transformer,codegen,semantic |
| **Links** | [repository](https://github.com/oxc-project/oxc) · [documentation](https://docs.rs/oxc_transformer) · [benchmark](https://github.com/oxc-project/bench-javascript-transformer-written-in-rust/blob/8da37d6678cff7b2ce3a461136a203e4ed59b09a/README.md) |

## Verdict

oxc's Rust benchmark ran the whole parse, transform to ES2015 and print pipeline 3.4x faster than swc on cal.com.tsx (11.3 ms vs 38.1 ms) and 4.2x faster on typescript.js (80.3 ms vs 338.0 ms) on one thread, consistent with the 'at least 3 times' claim. But that run is from May 2025 with Oxc 0.72.0 and swc 25.0.0, the machine is not named, and swc was removed from the benchmark in June 2025, so the comparison cannot be rerun from the repository as it stands. The 3x-5x Node.js figures behind oxc.rs's '4x faster' are from November 2024.

**Why tier C:** First-party criterion code with a pinned toolchain (1.87.0), a fat-LTO release profile and pinned crate versions, but the README does not say what machine produced the table.

## Use it when

- Building a Rust bundler or dev server that strips TypeScript, compiles JSX and lowers syntax per file, where transform time over thousands of files adds up
- You already parse with oxc_parser and want the transform on the same AST

## Skip it when

- You rely on swc's Wasm plugins or on a transform Oxc does not implement; check Oxc's lowering coverage first
- Your pipeline already uses swc's AST end to end; the two ASTs are not interchangeable

## How it is fast

Oxc runs all transforms in a single traversal over an arena-allocated AST, using the scope tree built once by its semantic pass, while swc applies the resolver and then each pass (TypeScript strip, React, one compat pass per ECMAScript year) as a separate walk over the tree. Arena allocation also keeps the drop cost near zero, which is why Oxc's times with and without drop are the same.

## What it costs

- Narrower plugin story than swc: no Wasm plugin system for custom transforms
- oxc crates are at 0.x with frequent breaking API changes

## Problems with the evidence

- The Rust numbers are from May 2025 (Oxc 0.72.0, swc 25.0.0); swc was disabled in the benchmark on 2025-06-13 and has not been measured there since
- The machine is not stated for the Rust run; the Node.js run is on a shared GitHub Actions runner
- First-party benchmark from the oxc project; the swc pipeline was written by Oxc's authors (adjusted in a June 2024 pull request to behave the same as Oxc)
- oxc.rs quotes '4x faster' and '20% less memory' from the Node.js run, which measures NAPI packages rather than the Rust crates and dates from November 2024

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> The benchmark measures the whole parse -> transform -> codegen pipeline as a real-word scenario.  The numbers indicate that Oxc is at least 3 times faster than Swc.
>
> — [github.com/oxc-project/bench-javascript-transformer-written-in-rust…](https://github.com/oxc-project/bench-javascript-transformer-written-in-rust/blob/8da37d6678cff7b2ce3a461136a203e4ed59b09a/README.md)

> | no-drop       | `11.3 ms` (1.00x) | `38.1 ms` (3.36x) | | parallel      | `20.6 ms` (1.00x) | `83.1 ms` (4.03x) | | single-thread | `11.3 ms` (1.00x) | `38.1 ms` (3.37x) |
>
> — [github.com/oxc-project/bench-javascript-transformer-written-in-rust…](https://github.com/oxc-project/bench-javascript-transformer-written-in-rust/blob/8da37d6678cff7b2ce3a461136a203e4ed59b09a/README.md)

> | no-drop       | `80.6 ms` (1.00x)  | `337.9 ms` (4.19x) | | parallel      | `130.3 ms` (1.00x) | `725.2 ms` (5.57x) | | single-thread | `80.3 ms` (1.00x)  | `338.0 ms` (4.21x) |
>
> — [github.com/oxc-project/bench-javascript-transformer-written-in-rust…](https://github.com/oxc-project/bench-javascript-transformer-written-in-rust/blob/8da37d6678cff7b2ce3a461136a203e4ed59b09a/README.md)

> ./files/cal.com.tsx oxc 26.3 mb swc 30.9 mb  ./files/typescript.js oxc 137.8 mb swc 148.5 mb
>
> — [github.com/oxc-project/bench-javascript-transformer-written-in-rust…](https://github.com/oxc-project/bench-javascript-transformer-written-in-rust/blob/8da37d6678cff7b2ce3a461136a203e4ed59b09a/README.md)

> oxc = { version = "0.72.0", features = ["transformer", "codegen", "semantic"] }  swc = "25.0.0"
>
> — [github.com/oxc-project/bench-javascript-transformer-written-in-rust…](https://github.com/oxc-project/bench-javascript-transformer-written-in-rust/blob/8da37d6678cff7b2ce3a461136a203e4ed59b09a/Cargo.toml)

> swc_ecma_transforms = { version = "19.0.0", features = ["compat"] }
>
> — [github.com/oxc-project/bench-javascript-transformer-written-in-rust…](https://github.com/oxc-project/bench-javascript-transformer-written-in-rust/blob/8da37d6678cff7b2ce3a461136a203e4ed59b09a/Cargo.toml)

> channel = "1.87.0"
>
> — [github.com/oxc-project/bench-javascript-transformer-written-in-rust…](https://github.com/oxc-project/bench-javascript-transformer-written-in-rust/blob/8da37d6678cff7b2ce3a461136a203e4ed59b09a/rust-toolchain.toml)

> TransformOptions::from_target("es2015").unwrap()
>
> — [github.com/oxc-project/bench-javascript-transformer-written-in-rust…](https://github.com/oxc-project/bench-javascript-transformer-written-in-rust/blob/8da37d6678cff7b2ce3a461136a203e4ed59b09a/src/lib.rs)

> es2022(Default::default(), unresolved_mark),                             es2021(),                             es2020(Default::default(), unresolved_mark),                             es2019(),                             es2018(Default::default()),                             es2017(Default::default(), unresolved_mark),                             es2016(),
>
> — [github.com/oxc-project/bench-javascript-transformer-written-in-rust…](https://github.com/oxc-project/bench-javascript-transformer-written-in-rust/blob/8da37d6678cff7b2ce3a461136a203e4ed59b09a/src/lib.rs)

> // pub mod swc {
>
> — [github.com/oxc-project/bench-javascript-transformer-written-in-rust…](https://github.com/oxc-project/bench-javascript-transformer-written-in-rust/blob/f242c32c47d2cd31a45e366caac4a2fdb53c7109/src/lib.rs)

> Oxc is 3x - 5x faster than swc, and 20x - 50x faster than Babel.
>
> — [github.com/oxc-project/bench-transformer/blob/c02a2b15b9a03e603b2df…](https://github.com/oxc-project/bench-transformer/blob/c02a2b15b9a03e603b2dfae3f78d37a56b09f903/README.md)

> oxc - src/transform.bench.ts > UserSettings.tsx (sourceMap: false, reactDev: false, target: es2015)     5.71x faster than swc
>
> — [github.com/oxc-project/bench-transformer/blob/c02a2b15b9a03e603b2df…](https://github.com/oxc-project/bench-transformer/blob/c02a2b15b9a03e603b2dfae3f78d37a56b09f903/README.md)

> oxc - src/transform.bench.ts > parser.ts (sourceMap: true, reactDev: false, target: esnext)     3.03x faster than swc
>
> — [github.com/oxc-project/bench-transformer/blob/c02a2b15b9a03e603b2df…](https://github.com/oxc-project/bench-transformer/blob/c02a2b15b9a03e603b2dfae3f78d37a56b09f903/README.md)

> "@swc/core": "^1.9.3"
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/package.json)

> "oxc-transform": "^0.38.0"
>
> — [github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9a…](https://github.com/oxc-project/bench-transformer/blob/a0dbe31a08c0311909d9ab0ca794d29f3fad3b11/package.json)

> Compared to swc, oxc transformer is 4x faster, uses 20% less memory, and is 35 MB smaller in package size (from swc's 37MB).
>
> — [oxc.rs/docs/guide/benchmarks](https://oxc.rs/docs/guide/benchmarks)

</details>
