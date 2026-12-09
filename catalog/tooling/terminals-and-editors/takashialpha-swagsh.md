# swagsh (POSIX sh with most bash extensions, in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-or-later` · 🟢 active

> Interactive and scripting shell running POSIX sh and most bash extensions; the README claims 1.2x to 6.6x faster than bash, as rounded ratios with no timings or harness.

| | |
|---|---|
| **Beats** | GNU bash (dash and busybox ash discussed qualitatively) |
| **Claimed result** | vs bash, hyperfine --shell=none: recursive function calls ~6.6x faster, parameter expansion ~3.6x, function calls ~3.2x, arithmetic/conditional loops ~2.7x, case/glob matching ~2.5x, filesystem globbing ~2.1x, startup ~1.4x, pipelines and command substitution ~1.2-1.4x. |
| **Workload** | Unpublished shell-script microbenchmarks: loops, function calls and recursion, parameter expansion, case/glob matching, filesystem globbing, pipelines and command substitution |
| **Metric** | wall time ratio vs bash |
| **OS** | Linux x86-64 |
| **Toolchain** | hyperfine --shell=none |
| **Last commit** | 2026-11-16 |
| **Platforms** | Linux (tracks the latest stable Rust) |
| **Install** | cargo install swagsh, or paru -S swagsh |
| **Links** | [repository](https://github.com/takashialpha/swagsh) · [documentation](https://github.com/takashialpha/swagsh/blob/9485774977da0357a3c54786a0f4e919cbff4531/README.md) · [benchmark](https://github.com/takashialpha/swagsh/blob/9485774977da0357a3c54786a0f4e919cbff4531/README.md) |

## Verdict

The README reports only rounded ratios against bash (about 6.6x faster on recursive function calls, 2.7x on arithmetic loops, 1.4x on startup, 1.2-1.4x on process-spawn-heavy pipelines) with no timings, scripts, bash version or machine beyond 'Linux x86-64', and the repository ships no benchmark harness. Against dash it claims wins on interpretation-heavy work but concedes two categories, again without numbers. Plausible for an interpreter compared with bash, but not checkable.

**Why tier D:** First-party summary table of approximate ratios; no absolute times, workloads' source, versions or hardware; no harness in the repository.

## Use it when

- You want a bash-like interactive shell and can test the speed on your own scripts

## Skip it when

- You need full bash compatibility (BASH_VERSION is unset and several behaviours differ on purpose)
- Your scripts are dominated by external commands, where the claimed gain is 1.2x-1.4x

## How it is fast

Not described in measurable detail; the README attributes wins to interpretation overhead (bash's interpreter is slow on loops, function calls and expansions), while process-spawn-bound work gains little.

## What it costs

- Not a drop-in bash: documented intentional differences
- Requires the latest stable Rust to build

## Problems with the evidence

- Ratios only, rounded, with no absolute times, bash version or hardware
- No benchmark scripts in the repository to reproduce
- dash is reported faster in two categories (very large scripts, thousands of variables) without numbers

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> Measured with `hyperfine --shell=none` on Linux x86-64, across a battery of workloads
>
> — [github.com/takashialpha/swagsh/blob/9485774977da0357a3c54786a0f4e91…](https://github.com/takashialpha/swagsh/blob/9485774977da0357a3c54786a0f4e919cbff4531/README.md)

> | Recursive function calls | **~6.6x faster** | | Parameter expansion (`${var...}`) | **~3.6x faster** | | Function calls | **~3.2x faster** | | Arithmetic/conditional loops | **~2.7x faster** | | `case`/glob pattern matching | **~2.5x faster** | | Real filesystem globbing | **~2.1x faster** | | Startup | **~1.4x faster** | | Pipelines, command substitution (process-spawn heavy) | **~1.2-1.4x fast…
>
> — [github.com/takashialpha/swagsh/blob/9485774977da0357a3c54786a0f4e91…](https://github.com/takashialpha/swagsh/blob/9485774977da0357a3c54786a0f4e919cbff4531/README.md)

> The two categories where `dash` still comes out ahead (parsing a very large script, and a workload built around thousands of distinct variables) are real, modest, and understood
>
> — [github.com/takashialpha/swagsh/blob/9485774977da0357a3c54786a0f4e91…](https://github.com/takashialpha/swagsh/blob/9485774977da0357a3c54786a0f4e919cbff4531/README.md)

> `BASH_VERSION` is unset; scripts can check `SWAGSH_VERSION` instead.
>
> — [github.com/takashialpha/swagsh/blob/9485774977da0357a3c54786a0f4e91…](https://github.com/takashialpha/swagsh/blob/9485774977da0357a3c54786a0f4e919cbff4531/README.md)

</details>
