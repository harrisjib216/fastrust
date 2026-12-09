# mise (polyglot tool version manager, formerly rtx)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust replacement for asdf whose docs long said asdf shims cost ~120 ms per call against mise's ~5 ms per prompt; unmeasured by others, pre-Go-asdf, and now withdrawn.

| | |
|---|---|
| **Beats** | asdf with its shims (the Bash implementation; asdf was rewritten in Go in 0.16.0, January 2025) |
| **Claimed result** | mise docs (until 2026.10.0): asdf shims add ~120ms to every runtime call; mise hook-env takes ~10ms on my machine, 4ms if there are no changes, 14ms if it's a full reload; tl;dr asdf adds overhead (~120ms) when calling a runtime, mise adds a small amount of overhead (~5ms) when the prompt loads. asdf maintainer (Bash asdf, i7-5500U): asdf exec, run by every shim, 150 milliseconds |
| **Workload** | Running a managed tool (for example node) under asdf, where a shim calls asdf exec to resolve the version on each invocation, against mise activate, where mise hook-env rewrites PATH at each prompt or directory change and the tool is then run directly |
| **Metric** | added latency per command or per prompt (ms) |
| **Hardware** | mise figures: not stated (the author's machine). asdf figure: Lenovo ThinkPad E550, Intel Core i7-5500U at 2.40 GHz |
| **OS** | asdf figure: Ubuntu laptop; mise figures not stated |
| **Toolchain** | Bash asdf (releases up to 0.10.x for the 2022 measurement); mise version not stated (the text is in the docs at least from June 2024); current mise 2026.12.5, asdf 0.16+ in Go |
| **Measured** | 2024-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | curl https://mise.run \| sh, brew install mise, or cargo install mise; then eval "$(mise activate zsh)" (or bash, fish) in the shell rc file |
| **Links** | [repository](https://github.com/jdx/mise) · [documentation](https://mise.jdx.dev/) · [benchmark](https://github.com/jdx/mise/blob/40d3b24401883050ccd1d8762dd547ee3b7518b9/docs/dev-tools/comparison-to-asdf.md) |

## Verdict

From at least mid-2024 until October 2026 mise's comparison page said asdf's shims add about 120 ms to every runtime call, while mise activate adds none to the call and about 5 ms when the prompt loads (hook-env: 4 ms with no changes, 14 ms for a full reload). The asdf half is backed by asdf's own maintainer, who measured asdf exec, which every shim runs, at about 150 ms on a 2015 laptop in 2022. But the mise figures are unsourced single numbers from the author's machine, the comparison is between two designs (per-call shims against a prompt hook) rather than two implementations of one, mise's own shims also resolve the version on every call and were never measured, asdf was rewritten in Go in January 2025, and mise removed the numbers from its docs in 2026.10.0 without replacing them. No independent mise-against-asdf timing exists.

**Why tier C:** First-party figures with no method, hardware, versions or script; the asdf-side figure is from asdf's maintainer, with hyperfine and the laptop stated, but measures asdf alone in 2022.

## Use it when

- You call managed tools many times in scripts or builds and asdf's shim overhead adds up; with mise activate the tools run directly
- You want asdf's .tool-versions workflow plus environment variables and tasks in one tool

## Skip it when

- You rely on shims (editors, GUI apps, non-interactive scripts): mise's shims also resolve the version on every call, and their cost is unmeasured
- You are on asdf 0.16 or later and its shim cost no longer bothers you: the ~120 ms figure is from the Bash implementation

## How it is fast

mise activate installs a prompt hook: before each prompt (and on cd) mise hook-env, a native binary, reads the project's config and rewrites PATH so node, python and the rest are run directly with no wrapper. Bash asdf instead put a shim script in front of every tool, and each call ran asdf exec, a Bash program that parsed .tool-versions files and resolved the version before exec-ing the real binary.

## What it costs

- mise hook-env runs at every prompt and directory change, so its cost moves from tool calls to the prompt
- Without mise activate (editors, cron, CI shells) you need shims or mise exec, which bring back per-call resolution

## Problems with the evidence

- The ~120 ms, ~10 ms, 4 ms, 14 ms and ~5 ms figures have no method, hardware or version; the text is in the docs from at least June 2024 and is not dated
- Two different costs are compared: asdf's per-command shim overhead against mise's per-prompt hook; the per-command figure for mise's own shims was never given
- asdf 0.16.0 (January 2025) replaced the Bash implementation with Go, which its changelog says was meant to be faster; mise's docs kept the Bash-era figure until 2026.10.0, and no measurement of Go asdf against mise has been published
- mise's current comparison page describes the difference only qualitatively
- The asdf maintainer's 150 ms is a 2022 measurement of asdf alone on a 2015 dual-core laptop

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> These shims have terrible performance, adding ~120ms to every runtime call. `mise activate` does not use shims and instead updates `PATH` so that it doesn't have any overhead when simply calling binaries.
>
> — [github.com/jdx/mise/blob/40d3b24401883050ccd1d8762dd547ee3b7518b9/d…](https://github.com/jdx/mise/blob/40d3b24401883050ccd1d8762dd547ee3b7518b9/docs/dev-tools/comparison-to-asdf.md)

> mise does call an internal command `mise hook-env` every time the directory has changed, but because it's written in Rust, this is very quick—taking ~10ms on my machine. 4ms if there are no changes, 14ms if it's a full reload.
>
> — [github.com/jdx/mise/blob/40d3b24401883050ccd1d8762dd547ee3b7518b9/d…](https://github.com/jdx/mise/blob/40d3b24401883050ccd1d8762dd547ee3b7518b9/docs/dev-tools/comparison-to-asdf.md)

> tl;dr: asdf adds overhead (~120ms) when calling a runtime, mise adds a small amount of overhead (~5ms) when the prompt loads.
>
> — [github.com/jdx/mise/blob/40d3b24401883050ccd1d8762dd547ee3b7518b9/d…](https://github.com/jdx/mise/blob/40d3b24401883050ccd1d8762dd547ee3b7518b9/docs/dev-tools/comparison-to-asdf.md)

> These shims have terrible performance, adding ~120ms to every runtime call. `mise activate` does not use shims and instead
>
> — [github.com/jdx/mise/blob/c6f6130a03205ee1f9b63142244a8ebff4d1e918/d…](https://github.com/jdx/mise/blob/c6f6130a03205ee1f9b63142244a8ebff4d1e918/docs/dev-tools/comparison-to-asdf.md)

> asdf resolves a tool through a shim each time you call it. mise also has shims for programs that need a stable executable path; they resolve the version on every call, as asdf's do.
>
> — [github.com/jdx/mise/blob/49a47ba353fc335059b7666cb1012944df2c7431/d…](https://github.com/jdx/mise/blob/49a47ba353fc335059b7666cb1012944df2c7431/docs/dev-tools/comparison-to-asdf.md)

> asdf exec is probably the most important of the commands I’ve benchmarked as it is invoked when any asdf shim is executed.
>
> — [stratus3d.com/blog/2022/08/11/asdf-performance/](https://stratus3d.com/blog/2022/08/11/asdf-performance/)

> Still, 150 milliseconds is a lot of overhead when it affects every shim.
>
> — [stratus3d.com/blog/2022/08/11/asdf-performance/](https://stratus3d.com/blog/2022/08/11/asdf-performance/)

> Intel(R) Core(TM) i7-5500U CPU @ 2.40GHz
>
> — [stratus3d.com/blog/2022/08/11/asdf-performance/](https://stratus3d.com/blog/2022/08/11/asdf-performance/)

> ## [0.16.0](https://github.com/asdf-vm/asdf/compare/v0.15.0...v0.16.0) (2025-01-30)
>
> — [github.com/asdf-vm/asdf/blob/ab17b93dffe53d675500cb6480a18c384c527a…](https://github.com/asdf-vm/asdf/blob/ab17b93dffe53d675500cb6480a18c384c527a7b/CHANGELOG.md)

> The primary goal of the rewrite was to create a codebase that was faster, simpler and easier to maintain.
>
> — [github.com/asdf-vm/asdf/blob/ab17b93dffe53d675500cb6480a18c384c527a…](https://github.com/asdf-vm/asdf/blob/ab17b93dffe53d675500cb6480a18c384c527a7b/CHANGELOG.md)

</details>
