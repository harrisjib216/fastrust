# ImportLint (@import-lint: oxc-based Rust linter for package-private exports, replacing eslint-plugin-import-access)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> An oxc-based Rust replacement for eslint-plugin-import-access that lints a 5,000-file tree in 157 ms instead of 24 s, by not building a TypeScript program.

| | |
|---|---|
| **Beats** | eslint-plugin-import-access running in type-aware ESLint with @typescript-eslint/parser (projectService), the tool it reimplements |
| **Claimed result** | 5,158-file tree: 157.5 ms ± 15.9 ms vs eslint-plugin-import-access 24.365 s ± 0.422 s (~155x) |
| **Workload** | Cold lint of a generated 5,000-file TypeScript tree for package-private import violations |
| **Metric** | Hyperfine mean wall time |
| **Hardware** | AMD Ryzen 7 PRO 6850U laptop (16 logical cores) |
| **OS** | Linux under WSL2 (6.18.33.2-microsoft-standard-WSL2) |
| **Toolchain** | rustc 1.95.0, release profile; hyperfine 1.20.0; ESLint 9 with @typescript-eslint/parser |
| **Measured** | 2026-07-11 |
| **Last commit** | 2026-09-26 |
| **Platforms** | Prebuilt npm binaries per platform (e.g. @import-lint/linux-x64-gnu); VS Code extension |
| **Install** | npm install -D @import-lint/cli |
| **Links** | [repository](https://github.com/uhyo/import-lint) · [documentation](https://www.npmjs.com/package/@import-lint/cli) · [benchmark](https://github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7e1625f/docs/benchmarks.md) |

## Verdict

Hyperfine on a generated 5,158-file tree: 157.5 ms against 24.365 s, about 155x. The benchmark doc says plainly that this is not like-for-like. The ESLint plugin builds a full TypeScript program through projectService, while ImportLint only parses syntax with oxc and resolves JSDoc access annotations itself. It is still the comparison a user migrating from the plugin experiences. The doc also says the numbers come from a WSL2 laptop and should be read as directional.

**Why tier A:** scripts/bench.sh reproduces both sides; CPU, WSL2 kernel, rustc 1.95.0, hyperfine version and run counts are stated, with a documented bug fix to make the ESLint run lint every file. First-party.

## Use it when

- You enforce package-private exports with eslint-plugin-import-access and type-aware ESLint makes it slow

## Skip it when

- You need the plugin's exact semantics everywhere: the README lists deliberate differences
- You want production stability: the README calls it a beta, vibe-coded product

## How it is fast

It parses each file once with oxc, reads @package/@private JSDoc annotations and resolves imports itself, in parallel. It never builds the TypeScript program that type-aware ESLint needs.

## What it costs

- A separate tool and editor extension outside ESLint

## Problems with the evidence

- Not like-for-like: the baseline does type-aware parsing
- WSL2 laptop, directional numbers
- Generated tree

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> This tool is **~155x faster than the reference `eslint-plugin-import-access`** on the same 5,000-file tree (157 ms vs. 24.4 s)
>
> — [github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7…](https://github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7e1625f/README.md)

> | 5k | 5,158 | `import-lint` (this run) | 157.5 ms ± 15.9 ms | 141.7 ms … 199.6 ms | 17 | | 5k | 5,158 | `eslint-plugin-import-access` (reference, type-aware) | **24.365 s ± 0.422 s** | 24.072 s … 24.849 s | 3 |
>
> — [github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7…](https://github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7e1625f/docs/benchmarks.md)

> This isn't a fully apples-to-apples comparison — the reference plugin runs through full TypeScript-type-aware ESLint parsing (`projectService: true`)
>
> — [github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7…](https://github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7e1625f/docs/benchmarks.md)

> - CPU: AMD Ryzen 7 PRO 6850U with Radeon Graphics (16 logical cores, `nproc` = 16)
>
> — [github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7…](https://github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7e1625f/docs/benchmarks.md)

> - `rustc 1.95.0`, `cargo 1.95.0`, release profile (`cargo build --release`)
>
> — [github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7…](https://github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7e1625f/docs/benchmarks.md)

> dated 2026-07-11
>
> — [github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7…](https://github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7e1625f/docs/benchmarks.md)

> license = "MIT"
>
> — [github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7…](https://github.com/uhyo/import-lint/blob/08ec626f250c84517b8313970aa72407b7e1625f/Cargo.toml)

</details>
