# zsh-patina (Zsh command-line syntax highlighting through a Rust daemon)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Zsh syntax highlighting done by a shared Rust daemon using syntect; about 5x lower input lag and 6x lower command lag than zsh-syntax-highlighting in zsh-bench.

| | |
|---|---|
| **Beats** | zsh-syntax-highlighting, the standard pure-Zsh highlighting plugin (fast-syntax-highlighting as the faster Zsh alternative) |
| **Claimed result** | zsh-bench, zsh-patina vs zsh-syntax-highlighting vs fast-syntax-highlighting: first_prompt_lag_ms 7.757 / 9.953 / 11.586; first_command_lag_ms 8.556 / 14.728 / 12.688; command_lag_ms 0.036 / 0.229 / 0.051; input_lag_ms 1.041 / 5.265 / 2.161; exit_time_ms 9.809 / 10.876 / 14.755. |
| **Workload** | zsh-bench interactive-shell latency measurements with a clean .zshrc containing only compinit -C and the plugin's initialization |
| **Metric** | latency (ms): first prompt, first command, per-command, per-keystroke input lag, exit time |
| **Hardware** | AMD Ryzen 9 9900X 12-core, Samsung SSD 990 PRO, 64 GB RAM |
| **OS** | Ubuntu 24.04 LTS |
| **Measured** | 2026-11-25 |
| **Last commit** | 2026-12-05 |
| **Platforms** | macOS and Linux (Homebrew, .deb, AUR, Nixpkgs, Cargo), Windows via Scoop |
| **Install** | brew install zsh-patina, then add eval "$(zsh-patina activate)" to .zshrc |
| **Links** | [repository](https://github.com/michel-kraemer/zsh-patina) · [documentation](https://github.com/michel-kraemer/zsh-patina/blob/ff811e86179bf3670fec381945b55fe2005f6c4b/README.md) · [benchmark](https://github.com/michel-kraemer/zsh-patina/blob/ff811e86179bf3670fec381945b55fe2005f6c4b/README.md) |

## Verdict

In the author's zsh-bench run (November 2026) zsh-patina had the lowest lag on every metric: input lag 1.041 ms against 5.265 ms for zsh-syntax-highlighting (about 5x) and 2.161 ms for fast-syntax-highlighting (about 2x), command lag 0.036 ms against 0.229 ms (about 6x) (derived from page data). Startup (first prompt, exit) gains are small, 1 to 5 ms, and all three plugins are already under the threshold of perception for most commands.

**Why tier C:** First-party; zsh-bench is a public harness and the machine, SSD, RAM and OS are stated with a clean .zshrc, but the figures are the fastest of five runs per plugin and no versions of the compared plugins or toolchain are given.

## Use it when

- You notice typing lag with zsh-syntax-highlighting, especially on long command lines
- You want IDE-style grammar-based highlighting of the command line

## Skip it when

- You cannot run a background daemon (locked-down or very minimal environments)
- Your current highlighter's lag is already imperceptible; fast-syntax-highlighting's command lag (0.051 ms) is close

## How it is fast

Highlighting is computed outside Zsh by a background daemon shared between sessions that keeps the syntax definitions and theme loaded and highlights with syntect (Sublime Text grammars); the Zsh side only sends the buffer and applies returned regions, instead of tokenizing in interpreted Zsh script on every keystroke.

## What it costs

- A long-lived daemon process that must be restarted after configuration or theme changes
- Highlighting differs from zsh-syntax-highlighting's rules and styles

## Problems with the evidence

- Fastest of five runs per plugin, not a median
- One machine; the author advises rerunning zsh-bench on your own setup
- Versions of zsh-syntax-highlighting and fast-syntax-highlighting are not stated

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> first_prompt_lag_ms | **7.757** | 9.953 | 11.586 first_command_lag_ms | **8.556** | 14.728 | 12.688 command_lag_ms |  **0.036** | 0.229 | 0.051 input_lag_ms | **1.041** | 5.265 | 2.161 exit_time_ms | **9.809** | 10.876 | 14.755
>
> — [github.com/michel-kraemer/zsh-patina/blob/ff811e86179bf3670fec38194…](https://github.com/michel-kraemer/zsh-patina/blob/ff811e86179bf3670fec381945b55fe2005f6c4b/README.md)

> I ran all benchmarks 5 times to make sure the numbers are consistent. I have copied the results from the fastest run for each plugin here. The benchmarks were executed on an AMD Ryzen 9 9900X 12-Core Processor with a Samsung SSD 990 PRO, 64 GB RAM, and Ubuntu 24.04 LTS.
>
> — [github.com/michel-kraemer/zsh-patina/blob/ff811e86179bf3670fec38194…](https://github.com/michel-kraemer/zsh-patina/blob/ff811e86179bf3670fec381945b55fe2005f6c4b/README.md)

> The only thing that was included in the `.zshrc` file was `compinit -C` and the code required to initialize the individual plugins.
>
> — [github.com/michel-kraemer/zsh-patina/blob/ff811e86179bf3670fec38194…](https://github.com/michel-kraemer/zsh-patina/blob/ff811e86179bf3670fec381945b55fe2005f6c4b/README.md)

> The plugin spawns a small background daemon written in Rust. The daemon is shared between Zsh sessions and caches the syntax definition and color theme.
>
> — [github.com/michel-kraemer/zsh-patina/blob/ff811e86179bf3670fec38194…](https://github.com/michel-kraemer/zsh-patina/blob/ff811e86179bf3670fec381945b55fe2005f6c4b/README.md)

</details>
