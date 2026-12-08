# Language tooling (parsers, compilers, formatters, bundlers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** swc for JavaScript/TypeScript and the RustPython-derived parser for Python; where a Rust crate replaces a JavaScript tool, that tool (Prettier, cssnano, Rollup, enhanced-resolve).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Biome formatter (Prettier-compatible code formatter)**](biomejs-biome-formatter.md) | Prettier-compatible formatter in Rust; an independent December 2026 run had it 30x-33x faster than Prettier on whole repositories and about 9x on single files. | A | ✅ Holds up |
| [**oxc_minifier (JavaScript minifier)**](oxc-project-oxc-minifier.md) | Oxc's JavaScript minifier; an independent benchmark ran it 3.4x-4.7x faster than swc's minifier on 12 real bundles with output within about 1.7% of swc's size. | B | ✅ Holds up |
| [**ruff_python_parser (hand-written Python parser)**](astral-sh-ruff-parser.md) | Ruff's hand-written recursive descent Python parser; 2.2x-2.4x faster than the LALRPOP parser derived from RustPython's that it replaced, and now used by RustPython too. | C | ✅ Holds up |
| [**oxc_parser (JavaScript and TypeScript parser)**](oxc-project-oxc-parser.md) | Arena-allocated JavaScript/TypeScript parser from the oxc project; about 2.7x-2.8x faster than swc_ecma_parser in its own November 2026 run, but slower than SWC's rewrite, SWC Next. | A | 🟡 Holds up in part |
| [**Lightning CSS (CSS parser, transformer and minifier)**](parcel-bundler-lightningcss.md) | CSS parser, transformer and minifier in Rust (formerly @parcel/css); an independent 2022 run minified 12 stylesheets 44x faster than cssnano and 4.4x faster than esbuild. | B | 🟡 Holds up in part |
| [**oxc_resolver (Node.js module resolution)**](oxc-project-oxc-resolver.md) | Rust port of webpack's enhanced-resolve; its synchronous call ran 7.6x faster than enhanced-resolve in oxc's current CI run, down from the 30x still quoted, and its async API was slower. | C | 🟡 Holds up in part |
| [**oxc_transformer (TypeScript/JSX transform and lowering)**](oxc-project-oxc-transformer.md) | Oxc's TypeScript/JSX transformer and syntax lowering; its May 2025 Rust benchmark ran parse-transform-print 3.4x-4.2x faster than swc on one thread. | C | 🟡 Holds up in part |
| [**Rolldown (JavaScript bundler)**](rolldown-rolldown.md) | Rust bundler with Rollup's API, built on Oxc; its homepage claims about 25x over Rollup, but its own CI no longer measures Rollup and shows it only 1.1x-1.3x faster than esbuild. | C | 🟡 Holds up in part |
