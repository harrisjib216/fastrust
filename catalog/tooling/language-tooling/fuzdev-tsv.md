# tsv (TypeScript, Svelte and CSS formatter and parser, against Prettier)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (native CLI, N-API addon and WASM)` · `0BSD` · 🟢 active

> Rust formatter that follows Prettier's Svelte style: 45x faster than Prettier on TypeScript and about 130x on Svelte and CSS, single-threaded, on 8,000 real files.

| | |
|---|---|
| **Beats** | Prettier 3.10.2 with prettier-plugin-svelte 4.2.0 under Node 26, formatting one file at a time in-process |
| **Claimed result** | AMD Ryzen 5 PRO 7530U, node 26.13.0, single-threaded, median per sweep: format Svelte (2,329 files) Prettier 11.14 s vs tsv 0.09 s (130.8x), oxfmt 10.91 s; format TypeScript (5,699 files) 21.68 s vs 0.48 s (45.3x), oxfmt 1.12 s; format CSS (188 files) 1,032.39 ms vs 7.47 ms (137.7x), oxfmt 31.66 ms |
| **Workload** | Formatting and parsing a pinned corpus of 2,331 Svelte, 5,700 TypeScript and 192 CSS files (32.2 MB) taken from SvelteKit, Svelte, Storybook, shadcn-svelte and other third-party projects |
| **Metric** | time per full sweep over the file set (p50), single thread |
| **Hardware** | AMD Ryzen 5 PRO 7530U (laptop) |
| **OS** | Linux x86_64 |
| **Toolchain** | tsv 0.10.0 N-API addon (profile-guided build); Node 26.13.0; prettier 3.10.2, prettier-plugin-svelte 4.2.0, oxfmt 0.81.0 |
| **Measured** | 2026-12-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows binaries, npm package, WASM build and a VS Code extension |
| **Install** | npm install @fuzdev/tsv, or the prebuilt CLI from releases |
| **Links** | [repository](https://github.com/fuzdev/tsv) · [documentation](https://tsv.fuz.dev/docs/benchmarks) · [benchmark](https://github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68/benches/js/results/report.node.md) |

## Verdict

On 8,223 third-party Svelte, TypeScript and CSS files, single-threaded and in-process, tsv's N-API addon formatted Svelte in 0.09 s against Prettier's 11.14 s per sweep (130.8x), TypeScript in 0.48 vs 21.68 s (45.3x) and CSS in 7.47 vs 1,032.39 ms (137.7x). It also beat oxfmt, the other native formatter, by 2.33x on TypeScript and 4.24x on CSS. The docs warn that output is close to but not identical to Prettier's, so part of each ratio is a difference in work.

**Why tier A:** First-party, but the harness, the pinned corpus snapshot, the machine, Node and every tool version are recorded in the committed report; each row runs in its own process over three passes in different orders, and a fairness-caveats section discusses what the ratios do and don't show.

## Use it when

- Svelte projects that use Prettier with Svelte's default config and want format-on-save or CI formatting to be near-instant
- Large TypeScript or CSS trees where Prettier is the slowest step

## Skip it when

- You need Prettier's exact output or configurability: tsv has one non-configurable style and documented divergences
- Your code uses JSX/TSX, Vue, Astro or other frameworks it does not format

## How it is fast

It has its own TypeScript, JavaScript, CSS and Svelte parsers and a single built-in style, so formatting is one native pass per file with no plugin loading, configuration resolution or JavaScript AST objects; Prettier's Svelte path runs its plugin and re-enters Prettier for each embedded script and style block.

## What it costs

- Opinionated: one style, no options

## Problems with the evidence

- Single-threaded, in-process numbers; CLI runs over many files will differ
- Output differs from Prettier in documented cases, so each ratio partly reflects different work
- oxfmt formats Svelte through a bundled Prettier fallback, so its Svelte row is effectively Prettier
- Young project (0.10.0) whose README calls the formatters near production-ready

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> **Machine:** AMD Ryzen 5 PRO 7530U with Radeon Graphics · linux/x86_64 · node 26.13.0
>
> — [github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68…](https://github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68/benches/js/results/report.node.md)

> | prettier   | 0.09       | 24  | 11.14   | 11.18   | 11.20   | 11.21   | 11.21   | 11.05   | 11.22   | baseline              | baseline | | tsv        | 11.74      | 163 | 0.09    | 0.09    | 0.09    | 0.09    | 0.09    | 0.08    | 0.09    | 130.8x                | 130.8x   |
>
> — [github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68…](https://github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68/benches/js/results/report.node.md)

> | oxfmt      | 0.09       | 24  | 10.91   | 10.95   | 10.97   | 10.98   | 11.00   | 10.82   | 11.00   | 1.02x                 | 1.02x    |
>
> — [github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68…](https://github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68/benches/js/results/report.node.md)

> | prettier    | 0.05       | 24 | 21.68   | 21.94   | 22.00   | 22.09   | 22.12   | 21.54   | 22.12   | baseline              | baseline | | tsv         | 2.08       | 31 | 0.48    | 0.48    | 0.48    | 0.48    | 0.48    | 0.48    | 0.48    | 45.3x                 | 45.1x    |
>
> — [github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68…](https://github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68/benches/js/results/report.node.md)

> | oxfmt       | 0.89       | 24 | 1.12    | 1.13    | 1.14    | 1.14    | 1.14    | 1.08    | 1.14    | 19.4x                 | 19.3x    |
>
> — [github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68…](https://github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68/benches/js/results/report.node.md)

> | prettier   | 0.97       | 24   | 1032.39  | 1041.69  | 1048.07  | 1053.40  | 1054.84  | 980.88   | 1055.02  | baseline              | baseline | | tsv        | 133.63     | 1811 | 7.47     | 7.54     | 7.59     | 7.62     | 7.79     | 7.42     | 10.31    | 137.7x                | 138.1x   | | tsv-wasm   | 79.40      | 1052 | 12.58    | 12.69    | 12.75    | 12.80    | 13.04    | 12.49    | 13.81…
>
> — [github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68…](https://github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68/benches/js/results/report.node.md)

> | format svelte (2329f) | **130.8x** prettier, **128.0x** oxfmt |
>
> — [github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68…](https://github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68/benches/js/results/report.node.md)

> | format typescript (5699f) | **45.3x** prettier, **2.33x** oxfmt | | format css (188f) | **137.7x** prettier, **4.24x** oxfmt |
>
> — [github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68…](https://github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68/benches/js/results/report.node.md)

> **Corpus:** 2331 Svelte (4.4 MB), 5700 TypeScript (27.0 MB), 192 CSS (0.8 MB) — 8223 files, 32.2 MB total
>
> — [github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68…](https://github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68/benches/js/results/report.node.md)

> Because residual layout decisions still differ, a format ratio is partly an   output-shape difference, not pure engine speed
>
> — [github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68…](https://github.com/fuzdev/tsv/blob/e8e88f5cac546361817a1f3ad1f765990d00da68/docs/benchmarks.md)

</details>
