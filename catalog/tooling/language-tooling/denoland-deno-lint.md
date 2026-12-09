# deno_lint (JavaScript/TypeScript linter crate behind deno lint)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> The Rust crate behind deno lint; its 2020 README run linted the oak server about 112x faster than ESLint 7, a gap that on a 50-file project is mostly ESLint's Node.js start-up.

| | |
|---|---|
| **Beats** | ESLint 7 (^7.1.0) with @typescript-eslint 3 (^3.1.0) and a matching rule set, started through npm run eslint |
| **Claimed result** | Mean of 5 measured runs linting oak's TypeScript files: deno_lint 21.07500200000004 ms vs ESLint 2369.0146612000003 ms (totals 105.3750100000002 ms vs 11845.073306000002 ms); about 112x faster (derived from page data) |
| **Workload** | benchmarks.ts expands every .ts file in a checkout of the oak HTTP server (about 50 files), then times 5 runs of the dlint example binary built in release mode and 5 runs of `npm run eslint` on the same files, each as a child process with output discarded, using Deno's std bench helper. The README says both use the same set of rules. |
| **Metric** | time |
| **OS** | Ubuntu (CI) |
| **Toolchain** | cargo build --release of the dlint example; rustc version not stated. ESLint ^7.1.0 with @typescript-eslint/parser ^3.1.0 and TypeScript ^3.9.3 under Node.js (version not stated) |
| **Measured** | 2020-11 |
| **Last commit** | 2026-09-25 |
| **Platforms** | Linux, macOS and Windows; ships inside the Deno CLI as deno lint |
| **Install** | deno lint from the Deno CLI, or cargo add deno_lint to build a linter in Rust |
| **Links** | [repository](https://github.com/denoland/deno_lint) · [documentation](https://docs.rs/deno_lint) · [benchmark](https://github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1d697a9b2/README.md) |

## Verdict

The README's run linted the oak server in 21.1 ms with deno_lint against 2369.0 ms with ESLint, about 112x (derived from page data), but on a project of about 50 files a whole-process timing is mostly Node.js, npm and ESLint start-up against a native binary, the ESLint side was ESLint 7 from 2020, and deno_lint removed the section from its README in June 2026 without a newer run.

**Why tier C:** First-party; benchmarks.ts, the ESLint config and the package.json are public, but the numbers are one CI run on Ubuntu with no CPU, rustc or Node.js version recorded, and 5 runs per tool.

## Use it when

- Linting JavaScript or TypeScript where whole-run latency matters: on save, in pre-commit hooks, or in CI for small projects
- You already use Deno, where deno lint is this crate
- Writing a custom JavaScript/TypeScript linter in Rust on top of swc's AST

## Skip it when

- You rely on ESLint's third-party plugins, shareable configs or type-aware @typescript-eslint rules
- You want a current comparison: the only published one is against ESLint 7 in 2020, and it was removed from the README

## How it is fast

Files are parsed by swc (through deno_ast) into a native AST and the rules run as compiled Rust over it, so there is no Node.js process to start, no npm wrapper, and no plugins, parser or config modules to resolve and load before the first file is read.

## What it costs

- Rules are compiled into the crate; ESLint's plugin ecosystem and shareable configs don't run on it
- A smaller built-in rule set than ESLint plus its common plugins

## Problems with the evidence

- Measured in November 2020 against ESLint ^7.1.0 and @typescript-eslint ^3.1.0; ESLint has since shipped v8 and v9 with flat config, and the README section was removed in June 2026
- ESLint was launched through `npm run eslint`, so npm's own start-up is inside every ESLint timing
- About 50 files: on a project this small the totals are dominated by start-up, so the ratio says little about throughput on a large codebase
- One CI run of 5 iterations per tool, no CPU, rustc or Node.js version recorded

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Blazing fast, see comparison with ESLint:
>
> — [github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1…](https://github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1d697a9b2/README.md)

> "name": "deno_lint",     "totalMs": 105.3750100000002,     "runsCount": 5,     "measuredRunsAvgMs": 21.07500200000004,
>
> — [github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1…](https://github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1d697a9b2/README.md)

> "name": "eslint",     "totalMs": 11845.073306000002,     "runsCount": 5,     "measuredRunsAvgMs": 2369.0146612000003,
>
> — [github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1…](https://github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1d697a9b2/README.md)

> _Benchmarks are run during CI on Ubuntu, using the same set of rules for both linters. Test subject is [`oak` server](https://github.com/oakserver/oak) consisting of about 50 files.
>
> — [github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1…](https://github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1d697a9b2/README.md)

> const proc = new Deno.Command("npm", {       args: ["run", "eslint", ...files],
>
> — [github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1…](https://github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1d697a9b2/benchmarks/benchmarks.ts)

> const RUN_COUNT = 5;
>
> — [github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1…](https://github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1d697a9b2/benchmarks/benchmarks.ts)

> "@typescript-eslint/parser": "^3.1.0",     "eslint": "^7.1.0"
>
> — [github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1…](https://github.com/denoland/deno_lint/blob/24d78a0376841a29e28fd37ffb2f01c1d697a9b2/benchmarks/package.json)

</details>
