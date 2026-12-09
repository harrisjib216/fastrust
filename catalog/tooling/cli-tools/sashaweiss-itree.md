# itree (interactive tree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Interactive, foldable tree viewer built on ripgrep's ignore walker, about 4x faster than tree over a large home directory.

| | |
|---|---|
| **Beats** | tree (the C directory-listing utility) |
| **Claimed result** | From $HOME: itree --no-interact 3.511s vs tree 15.005s ± 4.891s (about 4.3x, derived from page data); itree to UI 2.953s; in the repo: 0.031s vs 0.043s; ripgrep's walk alone 1.373s |
| **Workload** | Walking and printing a directory tree with ignore rules off (--no-ignore --no-exclude), from the author's home directory and from the itree repository; output shown |
| **Metric** | wall time (hyperfine mean ± σ, at least 10 runs) |
| **Measured** | 2018 |
| **Last commit** | 2018-09-06 |
| **Platforms** | Unix-like terminals (Homebrew formula for macOS) |
| **Install** | cargo install itree |
| **Links** | [repository](https://github.com/sashaweiss/itree) · [benchmark](https://github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0ca68391/README.md) |

## Verdict

Listing a whole home directory, itree in tree-emulation mode took 3.511 s against tree's 15.005 s, and 2.953 s to show its UI; on a small repository the gap is 0.031 s against 0.043 s. tree's home-directory time had a standard deviation of 4.891 s, so the headline ratio is loose, but the direction is clear.

**Why tier C:** First-party hyperfine runs with the method described; machine, OS and versions not stated.

## Use it when

- You browse large directory trees interactively and want gitignore-aware folding

## Skip it when

- You need tree's output formats (-h sizes, HTML, JSON) in scripts

## How it is fast

Uses the ignore crate's parallel directory walker from ripgrep instead of tree's single-threaded readdir and sort.

## What it costs

- Unmaintained since 2018
- An interactive TUI, not a drop-in tree replacement

## Problems with the evidence

- tree's home-directory run varied by ±4.891 s around 15.005 s
- No machine or tree version given; 2018 measurements

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | `itree --no-ignore --no-exclude --quiet` | **2.953s** ± 0.070s | **0.012s** ± 0.002s |
>
> — [github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0c…](https://github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0ca68391/README.md)

> | `itree --no-ignore --no-exclude --no-interact` | 3.511s ± 0.043s | 0.031s ± 0.010s |
>
> — [github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0c…](https://github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0ca68391/README.md)

> | `tree` | 15.005s ± 4.891s | 0.043s ± 0.014s |
>
> — [github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0c…](https://github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0ca68391/README.md)

> | `rg --no-ignore --files --quiet` | 1.373s ± 0.051s | 0.010s ± 0.014s |
>
> — [github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0c…](https://github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0ca68391/README.md)

> $ hyperfine --warmup 2 <CMD> --show-output
>
> — [github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0c…](https://github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0ca68391/README.md)

> Results shown are the mean and standard deviation reported by `hyperfine`. Each is the result of at least 10 measurements.
>
> — [github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0c…](https://github.com/sashaweiss/itree/blob/4bea57f0cf4d6fceb5d5939dda1d17be0ca68391/README.md)

</details>
