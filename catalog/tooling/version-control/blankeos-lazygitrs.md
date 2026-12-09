# lazygitrs (Rust fork of the lazygit terminal UI)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> Personal Rust 'slopfork' of lazygit; its one benchmark times --version startup, so the speed claim is untested on real git work.

| | |
|---|---|
| **Beats** | lazygit, the Go terminal UI for git that lazygitrs reimplements |
| **Claimed result** | hyperfine: lazygitrs --version 4.2 ms ± 1.3 ms vs lazygit --version 13.5 ms ± 2.5 ms; 3.24 ± 1.16 times faster |
| **Workload** | Starting each binary with --version and exiting |
| **Metric** | wall time (hyperfine mean) |
| **Hardware** | Unstated |
| **Last commit** | 2026-12-05 |
| **Platforms** | macOS and Linux (Homebrew, npm, cargo); needs git and gh |
| **Install** | cargo install lazygitrs, or brew install blankeos/tap/lazygitrs |
| **Links** | [repository](https://github.com/blankeos/lazygitrs) · [benchmark](https://github.com/blankeos/lazygitrs/blob/f5bd6d4cf15304b0aea7af8e7b99e14b1094cf3e/README.md) |

## Verdict

The only published measurement is hyperfine timing `--version`: 4.2 ms against 13.5 ms (3.24 ± 1.16x). That measures process startup of a binary that prints a string and exits; it says nothing about loading a repository, refreshing status, rendering large diffs or scrolling long logs, which is where a git TUI is slow. No machine is stated and no repository workload is timed, so 'a faster lazygit' is unsupported.

**Why tier D:** First-party hyperfine output with no hardware, versions or workload beyond printing the version string.

## Use it when

- You like the author's changes to lazygit's workflow and keybindings

## Skip it when

- You want a faster lazygit on large repositories: there is no evidence either way
- You depend on lazygit's config compatibility, which the author says will drift

## How it is fast

A native Rust binary starts without the Go runtime's initialisation; whether its git operations or rendering are faster than lazygit's is not measured.

## What it costs

- Config compatibility with lazygit is not promised long term

## Problems with the evidence

- Only --version is benchmarked
- The author describes it as a personal tool, not a community project

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> A faster, memory-safe, more ergonomic slopfork of lazygit
>
> — [github.com/blankeos/lazygitrs/blob/f5bd6d4cf15304b0aea7af8e7b99e14b…](https://github.com/blankeos/lazygitrs/blob/f5bd6d4cf15304b0aea7af8e7b99e14b1094cf3e/README.md)

> Benchmark 1: lazygitrs --version   Time (mean ± σ):       4.2 ms ±   1.3 ms
>
> — [github.com/blankeos/lazygitrs/blob/f5bd6d4cf15304b0aea7af8e7b99e14b…](https://github.com/blankeos/lazygitrs/blob/f5bd6d4cf15304b0aea7af8e7b99e14b1094cf3e/README.md)

> Benchmark 2: lazygit --version   Time (mean ± σ):      13.5 ms ±   2.5 ms
>
> — [github.com/blankeos/lazygitrs/blob/f5bd6d4cf15304b0aea7af8e7b99e14b…](https://github.com/blankeos/lazygitrs/blob/f5bd6d4cf15304b0aea7af8e7b99e14b1094cf3e/README.md)

> 3.24 ± 1.16 times faster than lazygit --version
>
> — [github.com/blankeos/lazygitrs/blob/f5bd6d4cf15304b0aea7af8e7b99e14b…](https://github.com/blankeos/lazygitrs/blob/f5bd6d4cf15304b0aea7af8e7b99e14b1094cf3e/README.md)

> This is mostly a "for me" tool — built for my own workflow.
>
> — [github.com/blankeos/lazygitrs/blob/f5bd6d4cf15304b0aea7af8e7b99e14b…](https://github.com/blankeos/lazygitrs/blob/f5bd6d4cf15304b0aea7af8e7b99e14b1094cf3e/README.md)

</details>
