# loc (lines-of-code counter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Early Rust cloc replacement that was ~100x faster than cloc in 2016; its author now points users to tokei and scc.

| | |
|---|---|
| **Beats** | cloc (Perl) and tokei, as of about 2016 |
| **Claimed result** | DragonFly BSD source (~9 million lines): loc 1.09 seconds, tokei 5.3 seconds, cloc 1 minute, 50 seconds (about 100x faster than cloc, derived from page data); a 400k-file directory in just under 7 seconds vs 1m14s for tokei |
| **Workload** | Counting lines of code in the DragonFly BSD source tree and a 400k-file node_modules-heavy directory. |
| **Metric** | time |
| **Measured** | 2016 |
| **Last commit** | 2022-02-20 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install loc |
| **Links** | [repository](https://github.com/cgag/loc) · [documentation](https://docs.rs/loc) · [benchmark](https://github.com/cgag/loc/blob/1e0c7f434ddfd51439e1d4eb126f31b7a04229d9/README.md) |

## Verdict

The README's timing of the DragonFly BSD tree, 1.09 s against 1 minute 50 s for cloc (about 100x, derived from page data) and 5.3 s for tokei, is from about 2016. The author has since written that the benchmarks are quite old, that tokei is smarter and more accurate, and that scc is faster and more accurate than loc; the last release is from 2018.

**Why tier D:** First-party anecdote: two directory timings with no hardware, versions or method, which the author calls out of date.

## Use it when

- Rarely: tokei or scc cover the same job and are maintained

## Skip it when

- You need accurate counts for nested comments or embedded languages
- You want a maintained tool

## How it is fast

Native code, files read and counted in parallel across threads, and a simple per-language state machine for comments instead of cloc's Perl regular expressions.

## What it costs

- Simpler comment handling than tokei, so counts can differ

## Problems with the evidence

- Numbers from about 2016 with no hardware or versions; tokei and cloc have changed since
- The author's 2018 and 2019 notes say tokei is more accurate and scc is faster and more accurate
- Last crates.io release 0.5.0 in August 2018

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Counting just the dragonflybsd codebase (~9 million lines):   - loc: 1.09 seconds   - tokei: 5.3 seconds   - cloc: 1 minute, 50 seconds
>
> — [github.com/cgag/loc/blob/1e0c7f434ddfd51439e1d4eb126f31b7a04229d9/R…](https://github.com/cgag/loc/blob/1e0c7f434ddfd51439e1d4eb126f31b7a04229d9/README.md)

> I can count my 400k file `src` directory (thanks npm) in just under 7 seconds with loc, in a 1m14s with tokei, and I'm not even willing to try with cloc.
>
> — [github.com/cgag/loc/blob/1e0c7f434ddfd51439e1d4eb126f31b7a04229d9/R…](https://github.com/cgag/loc/blob/1e0c7f434ddfd51439e1d4eb126f31b7a04229d9/README.md)

> Also these benchmarks are quite old. I doubt cloc has changed but tokei probably has.
>
> — [github.com/cgag/loc/blob/1e0c7f434ddfd51439e1d4eb126f31b7a04229d9/R…](https://github.com/cgag/loc/blob/1e0c7f434ddfd51439e1d4eb126f31b7a04229d9/README.md)

> you guy should definitely look at [SCC](https://github.com/boyter/scc).  It's faster and more accurate than this
>
> — [github.com/cgag/loc/blob/1e0c7f434ddfd51439e1d4eb126f31b7a04229d9/R…](https://github.com/cgag/loc/blob/1e0c7f434ddfd51439e1d4eb126f31b7a04229d9/README.md)

> It's a rust implementation of [cloc](http://cloc.sourceforge.net/), but it's more than 100x faster.
>
> — [github.com/cgag/loc/blob/1e0c7f434ddfd51439e1d4eb126f31b7a04229d9/R…](https://github.com/cgag/loc/blob/1e0c7f434ddfd51439e1d4eb126f31b7a04229d9/README.md)

</details>
