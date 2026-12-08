# Biome formatter (Prettier-compatible code formatter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Prettier-compatible formatter in Rust; an independent December 2026 run had it 30x-33x faster than Prettier on whole repositories and about 9x on single files.

| | |
|---|---|
| **Beats** | Prettier 3.10.1, the default JavaScript/TypeScript formatter |
| **Claimed result** | hyperfine median wall time, Neoverse-N2 with 4 threads (2026-12-03), Prettier 3.10.1 vs Biome 2.6.9: React app (Outline, 2,686 files) 24.09 s vs 802 ms; VS Code (19,873 files) 323.15 s vs 9.71 s; one large file over stdin (TypeScript's parser.ts) 817 ms vs 88 ms; pre-commit hook with 5 files 448 ms vs 50 ms. That is 30x, 33x, 9.3x and 9.0x faster (derived from page data). Oxfmt 0.81.0 took 383 ms, 3.52 s, 49 ms and 45 ms. Biome's own claim: ~25 times faster than Prettier and single-threaded ~7 times faster, on a MacBook Pro (13-inch, M1, 2020) |
| **Workload** | Formatting a fresh copy of real repositories in place (only file types every compared tool formats natively), with every tool given the same style options: a 5-file pre-commit set and the 2,686-file Outline React app, VS Code's 19,873 files, and one 540 KB TypeScript file from stdin to stdout |
| **Metric** | wall time (hyperfine median); peak RSS |
| **Hardware** | Arm Neoverse-N2, 4 threads (GitHub Actions runner on Azure) |
| **OS** | Linux 7.0.0-1020-azure |
| **Toolchain** | Node.js v26.14.0; Biome 2.6.9 npm package (Node.js launcher, then native binary); Prettier 3.10.1 |
| **Measured** | 2026-12-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Prebuilt binaries for Linux, macOS and Windows (x64 and arm64) through npm; the formatter crates (biome_js_formatter and others) are published but internal |
| **Install** | npm install --save-dev --save-exact @biomejs/biome (or a standalone binary); cargo add biome_js_formatter for the unstable internal crate |
| **Links** | [repository](https://github.com/biomejs/biome) · [documentation](https://biomejs.dev/formatter/) · [benchmark](https://github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763325ae423092b2322e/README.md) |

## Verdict

Biome says it is ~25x faster than Prettier, from its own M1 benchmark that was removed from the repository in May 2026. oxc's formatter benchmark (December 2026, Neoverse-N2, 4 threads) independently measured Biome 2.6.9 at 802 ms against Prettier's 24.09 s on the 2,686-file Outline app and 9.71 s against 323.15 s on VS Code's 19,873 files, 30x and 33x faster, and about 9x on a single large file or five staged files, where startup dominates (derived from page data). In the same run Oxfmt was 1.1x to 2.8x faster than Biome.

**Why tier A:** Independent of Biome: a public hyperfine harness from the oxc project (a competitor) with pinned corpora, tool versions, CPU, kernel and Node.js stated, and results written by CI. Biome's own '~25x' comes from a first-party benchmark with only the machine stated.

## Use it when

- Formatting large JavaScript/TypeScript repositories in CI or pre-commit hooks where Prettier takes tens of seconds
- You want Prettier-compatible output (Biome reports 97% compatibility) without a Node.js formatter in the loop

## Skip it when

- You depend on Prettier plugins (Tailwind class sorting, Svelte, Astro and similar) that Biome does not run
- Raw formatting speed is the goal: Oxfmt was 1.1x to 2.8x faster than Biome in the same run
- You need a stable Rust API: the formatter crates are internal and change without notice

## How it is fast

Biome is a native binary that walks the tree and formats files in parallel across threads, while Prettier runs as JavaScript in Node.js (Biome's old benchmark compared against parallel-prettier and xargs -P to give Prettier parallelism). Its parsers build a lossless syntax tree in Rust and the formatter emits an intermediate document that a printer lays out, as Prettier does, but without JavaScript's per-node allocation and startup costs. On one file the gap shrinks to about 9x because Node.js launcher startup (44 ms for Biome, 104 ms for Prettier) is a large share.

## What it costs

- About 97% Prettier compatibility, so switching can reformat some code
- No support for Prettier's plugin ecosystem

## Problems with the evidence

- The benchmark is run by the oxc project, whose own formatter it promotes; Biome appears only 'for reference' and only in the four scenarios where it formats every file
- Biome's own '~25x' comes from a benchmark on an M1 MacBook Pro that was deleted from the Biome repository on 2026-05-13; the homepage still cites it
- CI runners differ between scenarios, so compare tools within a scenario only
- The speed-up on whole repositories depends on core count: the run had 4 threads, and Biome's old README says the gap reached 100x on a 10-core M1 Max

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-08</summary>

> 2026-12-03 07:27 UTC · Neoverse-N2, 4 threads · Linux 7.0.0-1020-azure · Node.js v26.14.0
>
> — [github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763…](https://github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763325ae423092b2322e/README.md)

> Prettier 3.10.1 (plugin-oxc 0.2.4) · Oxfmt 0.81.0 · bun 1.4.5 · tidy 2.1.2 · Biome 2.6.9
>
> — [github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763…](https://github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763325ae423092b2322e/README.md)

> | Pre-commit hook: 5 staged files (Outline)                            |     448 ms ±4% |            382 ms ±1% |  45 ms ±3% |          9.9x | | Saving in an editor: one large file (TypeScript's parser.ts, 540 KB) |     817 ms ±2% |            585 ms ±2% |  49 ms ±2% |         16.5x | | React app (Outline)                                                  |    24.09 s ±5% |           19.60 s ±1% | …
>
> — [github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763…](https://github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763325ae423092b2322e/README.md)

> | Large TypeScript monorepo (VS Code)                                  | 323.15 s ±0.5% |          267.93 s ±2% | 3.52 s ±2% |         91.8x |
>
> — [github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763…](https://github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763325ae423092b2322e/README.md)

> | Pre-commit hook: 5 staged files (Outline)                            |  45 ms ±3% |             ≈ 0 | 7.4 ms ±5% | 4.3 ms ±4% |  50 ms ±2% | | Saving in an editor: one large file (TypeScript's parser.ts, 540 KB) |  49 ms ±2% |          8.9 ms |  13 ms ±3% |  29 ms ±1% |  88 ms ±2% | | React app (Outline)                                                  | 383 ms ±3% |          339 ms | 357 ms ±3%…
>
> — [github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763…](https://github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763325ae423092b2322e/README.md)

> | Prettier              | Node.js                                   | 104 ms ±2% |             69 MB |
>
> — [github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763…](https://github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763325ae423092b2322e/README.md)

> | Biome                 | Node.js launcher, then the native binary  |  44 ms ±6% |             48 MB |
>
> — [github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763…](https://github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763325ae423092b2322e/README.md)

> 2,686: ts 1,688 · tsx 789 · js 67 · json 62 · md 30 · yml 24 · mjs 18 · html 5 · mts 2 · yaml 1
>
> — [github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763…](https://github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763325ae423092b2322e/README.md)

> 19,873: ts 16,297 · json 1,142 · yaml 677 · css 579 · md 440 · tsx 254 · yml 144 · html 107 · js 106 · mts 98 · mjs 13 · cjs 5 · scss 4 · jsonc 3 · less 3 · jsx 1
>
> — [github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763…](https://github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763325ae423092b2322e/README.md)

> - On CI, each scenario runs on its own runner: compare tools within a scenario, not across them
>
> — [github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763…](https://github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763325ae423092b2322e/README.md)

> // - `reference`: also run bun fmt, tidy and Biome (only where they format every language, frameworks' included)
>
> — [github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763…](https://github.com/oxc-project/bench-formatter/blob/fa2d55d072eebb440e69763325ae423092b2322e/config.mjs)

> Setup: MacBook Pro (13-inch, M1, 2020)
>
> — [github.com/biomejs/biome/blob/e71f58490f3121432d1bc24ae5330ecf96391…](https://github.com/biomejs/biome/blob/e71f58490f3121432d1bc24ae5330ecf96391a40/benchmark/README.md)

> * Biome's ~25 times faster than Prettier
>
> — [github.com/biomejs/biome/blob/e71f58490f3121432d1bc24ae5330ecf96391…](https://github.com/biomejs/biome/blob/e71f58490f3121432d1bc24ae5330ecf96391a40/benchmark/README.md)

> * Biome single-threaded is ~7 times faster than Prettier.
>
> — [github.com/biomejs/biome/blob/e71f58490f3121432d1bc24ae5330ecf96391…](https://github.com/biomejs/biome/blob/e71f58490f3121432d1bc24ae5330ecf96391a40/benchmark/README.md)

> For example, Biome is 100 times faster than Prettier on an M1 Max with 10 cores.
>
> — [github.com/biomejs/biome/blob/e71f58490f3121432d1bc24ae5330ecf96391…](https://github.com/biomejs/biome/blob/e71f58490f3121432d1bc24ae5330ecf96391a40/benchmark/README.md)

> Faster than Prettier in the official benchmark
>
> — [biomejs.dev/](https://biomejs.dev/)

> that scores 97% compatibility with Prettier
>
> — [biomejs.dev/](https://biomejs.dev/)

</details>
