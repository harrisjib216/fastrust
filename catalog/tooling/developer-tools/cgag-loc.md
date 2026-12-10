# loc (lines-of-code counter)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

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

**Why tier B:** The README figures are a dated first-party anecdote, but an independent hyperfine comparison by scc's author (a competitor), with machine, versions and repositories stated, measured loc against tokei on the Linux kernel in 2018 and found them level, contradicting the README's roughly 5x lead over tokei (1.09 s vs 5.3 s on DragonFly BSD).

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
- Independently, Ben Boyter (author of the competing counter scc) timed loc 0.5.0 against tokei 8.0.0 with hyperfine on a 32-vCPU DigitalOcean droplet in late 2018: on the Linux kernel loc took 556.7 ms ± 145.7 ms against 549.7 ms for tokei, and on ten copies of the kernel 5.399 s against 5.294 s, so after tokei's own speedups loc was no faster, while doing less work (it does not track strings, which tokei does).

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-10</summary>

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

> All GNU/Linux tests were run on Digital Ocean 32 vCPU Compute optimized droplet with 64 GB of RAM and a 400 GB SSD.
>
> — [boyter.org/posts/sloc-cloc-code-performance/](https://boyter.org/posts/sloc-cloc-code-performance/)

> I compiled tokei and loc on the machine used for testing using the latest version of Rust 1.29.
>
> — [boyter.org/posts/sloc-cloc-code-performance/](https://boyter.org/posts/sloc-cloc-code-performance/)

> Linux Kernel 7876320f88802b22d4e2daf7eb027dd14175a0f8 Program Runtime scc 623.5 ms ± 22.1 ms scc (no complexity) 471.1 ms ± 18.0 ms tokei 549.7 ms ± 30.8 ms loc 556.7 ms ± 145.7 ms
>
> — [boyter.org/posts/sloc-cloc-code-performance/](https://boyter.org/posts/sloc-cloc-code-performance/)

> scc 4.760 s ± 0.060 s scc (no complexity) 3.462 s ± 0.024 s tokei 5.294 s ± 0.206 s loc 5.399 s ± 0.399 s
>
> — [boyter.org/posts/sloc-cloc-code-performance/](https://boyter.org/posts/sloc-cloc-code-performance/)

> However this means both tokei and scc are at a disadvantage as they both check the presence of strings which neither loc nor as far as I can tell polyglot do.
>
> — [boyter.org/posts/sloc-cloc-code-performance/](https://boyter.org/posts/sloc-cloc-code-performance/)

</details>
