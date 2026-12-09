# scooter (find and replace, with its predecessor frep)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Interactive find-and-replace TUI with a headless mode; matches fastmod's speed headless and is about 8% faster than ripgrep + sd, not faster than fastmod.

| | |
|---|---|
| **Beats** | fastmod, and ripgrep piped to sd; GNU sed is not measured |
| **Claimed result** | Replace 'before' with 'after' across the Linux kernel: scooter --no-tui 4.491 s, fastmod 4.395 s, ripgrep + sd 4.894 s, scooter TUI 6.403 s (1.46 relative to fastmod), fd + sd 10.010 s. frep: 4.402 s vs fastmod 4.398 s |
| **Workload** | Fixed-string find and replace over a checkout of the Linux kernel repository |
| **Metric** | wall time (hyperfine mean) |
| **Last commit** | 2026-11-23 |
| **Platforms** | Linux, macOS and Windows |
| **Install** | cargo install scooter (frep is deprecated; use scooter -N) |
| **Links** | [repository](https://github.com/thomasschafer/scooter) · [benchmark](https://github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594aea4818cc5379/README.md) |

## Verdict

The README's 'scooter is fast' rests on a hyperfine table where fastmod is the fastest tool: scooter --no-tui is 1.02x fastmod's time and the default TUI mode 1.46x. It beats ripgrep + sd by about 8% (derived from page data). The fd + sd row reads exactly 10.010 s with zero spread, which looks like a timeout rather than a measurement. frep, launched separately in 2025 with the same table (frep 4.402 s vs fastmod 4.398 s), is now deprecated in favour of scooter --no-tui.

**Why tier C:** First-party hyperfine table on the Linux kernel tree; no hardware, OS or tool versions stated, and the benchmark script is not in the repository.

## Use it when

- You want to review and toggle replacements interactively before they are written
- A headless find-and-replace at fastmod speed with ripgrep-style ignore rules

## Skip it when

- Raw speed is the goal: fastmod was as fast or faster in the same table
- Scripts that already depend on sed's syntax

## How it is fast

Walks files with ripgrep's ignore crate (parallel, .gitignore-aware) and replaces in a single pass per file, instead of piping a file list from one tool into another.

## What it costs

- The TUI mode costs about 46% more time than fastmod on this workload

## Problems with the evidence

- No hardware or tool versions
- fd + sd's 10.010 s with zero variance suggests a timeout cap
- One workload: a single fixed string over one tree

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> scooter is fast. Below is a benchmark for comparison, performing a find and replace on the entire [Linux kernel](https://github.com/torvalds/linux), finding and replacing the string "before" with "after":
>
> — [github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594ae…](https://github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594aea4818cc5379/README.md)

> | `scooter` | 6.403 ± 0.093 | 6.287 | 6.543 | 1.46 ± 0.03 |
>
> — [github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594ae…](https://github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594aea4818cc5379/README.md)

> | `scooter (--no-tui)` | 4.491 ± 0.066 | 4.424 | 4.572 | 1.02 ± 0.02 |
>
> — [github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594ae…](https://github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594aea4818cc5379/README.md)

> | `ripgrep + sd` | 4.894 ± 0.061 | 4.816 | 4.964 | 1.11 ± 0.03 |
>
> — [github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594ae…](https://github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594aea4818cc5379/README.md)

> | `fastmod` | 4.395 ± 0.084 | 4.322 | 4.533 | 1.00 |
>
> — [github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594ae…](https://github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594aea4818cc5379/README.md)

> | `fd + sd` | 10.010 ± 0.000 | 10.010 | 10.011 | 2.28 ± 0.04 |
>
> — [github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594ae…](https://github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594aea4818cc5379/README.md)

> Much of the speed is thanks to using the [ripgrep](https://github.com/BurntSushi/ripgrep) file walker, found in the [ignore](https://github.com/BurntSushi/ripgrep/tree/master/crates/ignore) crate.
>
> — [github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594ae…](https://github.com/thomasschafer/scooter/blob/7855fab42a0a7beff217034d594aea4818cc5379/README.md)

> | `frep` | 4.402 ± 0.032 | 4.363 | 4.446 | 1.00 ± 0.03 |
>
> — [github.com/thomasschafer/frep/blob/aaf99a0bfa5b03e32238ddc575c39858…](https://github.com/thomasschafer/frep/blob/aaf99a0bfa5b03e32238ddc575c398589b0cc2ed/README.md)

> | `fastmod` | 4.398 ± 0.109 | 4.219 | 4.493 | 1.00 |
>
> — [github.com/thomasschafer/frep/blob/aaf99a0bfa5b03e32238ddc575c39858…](https://github.com/thomasschafer/frep/blob/aaf99a0bfa5b03e32238ddc575c398589b0cc2ed/README.md)

> This project is deprecated. You can use [scooter](https://github.com/thomasschafer/scooter) with the `--no-tui` flag instead
>
> — [github.com/thomasschafer/frep/blob/aaf99a0bfa5b03e32238ddc575c39858…](https://github.com/thomasschafer/frep/blob/aaf99a0bfa5b03e32238ddc575c398589b0cc2ed/README.md)

</details>
