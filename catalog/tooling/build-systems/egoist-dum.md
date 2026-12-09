# dum (npm scripts runner)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Build systems and monorepo task runners](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Native replacement for npm run and npx that starts scripts without booting the npm CLI; 41.7 ms vs 333.7 ms for npm run in a 2021 hyperfine run.

| | |
|---|---|
| **Beats** | npm run (the npm CLI's script runner) |
| **Claimed result** | 'dum foo' 41.7 ms vs 'npm run foo' 333.7 ms ('8.01 ± 0.23' relative); 'Instead of waiting 200ms for your npm client to start, it will start immediately' |
| **Workload** | Running a package.json script named foo (contents not shown) through each runner |
| **Metric** | Mean wall time (hyperfine --warmup 10) |
| **Measured** | 2021-12 |
| **Last commit** | 2025-01-19 |
| **Platforms** | macOS, Linux and Windows (Homebrew, AUR, Scoop, install script) |
| **Install** | cargo install dum (or brew install egoist/tap/dum) |
| **Links** | [repository](https://github.com/egoist/dum) · [documentation](https://docs.rs/crate/dum/latest) · [benchmark](https://github.com/egoist/dum/blob/ab57a24c5a7878202b544a0dec476f17652b0101/README.md) |

## Verdict

A single hyperfine run from December 2021 shows dum running a package.json script in 41.7 ms against 333.7 ms for npm run (8.01x); avoiding npm's Node.js startup is a real saving for short scripts. But the number is five years old, from an unstated machine, and the default has moved: Node.js 22 ships node --run, a deliberately limited native script runner aimed at the same startup cost, and the saving is irrelevant for scripts that themselves run for seconds.

**Why tier C:** First-party hyperfine table with the exact command, but no hardware, OS, npm or Node.js version; the benchmarked script is not shown.

## Use it when

- Running many short package.json scripts interactively or in loops
- Older Node.js versions without node --run

## Skip it when

- Node.js 22 or later: node --run covers the common case without an extra binary
- Scripts that rely on npm lifecycle behaviour or npm-specific environment variables

## How it is fast

A small native binary reads package.json, prepends node_modules/.bin to PATH and execs the script through the shell, skipping the Node.js startup and module loading that npm run pays on every call.

## What it costs

- Another binary to install and keep in sync with package manager behaviour
- Not a full npm run: package-manager-specific features may differ

## Problems with the evidence

- One run on an unstated machine in December 2021; npm and Node.js versions not given
- Node.js 22 added node --run, a built-in runner focused on the same startup cost

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> Instead of waiting 200ms for your npm client to start, it will start immediately.
>
> — [github.com/egoist/dum/blob/ab57a24c5a7878202b544a0dec476f17652b0101…](https://github.com/egoist/dum/blob/ab57a24c5a7878202b544a0dec476f17652b0101/README.md)

> Benchmark (`hyperfine "dum foo" "npm run foo" --warmup 10`):
>
> — [github.com/egoist/dum/blob/ab57a24c5a7878202b544a0dec476f17652b0101…](https://github.com/egoist/dum/blob/ab57a24c5a7878202b544a0dec476f17652b0101/README.md)

> | `dum foo` | 41.7 ± 1.2 | 39.8 | 44.6 | 1.00 |
>
> — [github.com/egoist/dum/blob/ab57a24c5a7878202b544a0dec476f17652b0101…](https://github.com/egoist/dum/blob/ab57a24c5a7878202b544a0dec476f17652b0101/README.md)

> | `npm run foo` | 333.7 ± 2.0 | 330.0 | 336.0 | 8.01 ± 0.23 |
>
> — [github.com/egoist/dum/blob/ab57a24c5a7878202b544a0dec476f17652b0101…](https://github.com/egoist/dum/blob/ab57a24c5a7878202b544a0dec476f17652b0101/README.md)

> The Node.js implementation is intentionally more limited, in order to focus on top performance for the most common use cases.
>
> — [nodejs.org/api/cli.html](https://nodejs.org/api/cli.html)

</details>
