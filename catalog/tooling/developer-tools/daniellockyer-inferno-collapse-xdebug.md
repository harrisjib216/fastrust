# inferno collapse-xdebug (unmerged Rust port of stackcollapse-xdebug.php)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `CDDL-1.0` · 🔴 abandoned

> Rust port of the stackcollapse-xdebug.php flame-graph folder, reported about 10x faster than PHP in 2019 but never merged into inferno or released.

| | |
|---|---|
| **Beats** | stackcollapse-xdebug.php, the PHP script that folds Xdebug function traces into FlameGraph stacks |
| **Claimed result** | Initial hyperfine runs: 3x speedup; page load 7.0 seconds (PHP) vs 2.3 seconds (Rust); after patches 4.7x, then 5x, then 91ms, 'about 10x faster than the PHP version' (February 2019) |
| **Workload** | Collapsing Xdebug function-trace files into folded stacks for flame graphs (trace size not stated) |
| **Metric** | time |
| **Measured** | 2019-02 |
| **Last commit** | 2019-09-02 |
| **Platforms** | Portable (a binary in a fork of inferno) |
| **Install** | Build from the collapse-xdebug branch of github.com/daniellockyer/inferno (cargo build --release --bin collapse-xdebug); not in released inferno |
| **Links** | [repository](https://github.com/daniellockyer/inferno) · [documentation](https://daniellockyer.com/rewriting-stackcollapse-xdebug/) · [benchmark](https://daniellockyer.com/rewriting-stackcollapse-xdebug/) |

## Verdict

The author's port went from a 3x speedup in its first hyperfine runs to 'about 10x faster than the PHP version' (91 ms) after contributed patches, and cut a flame-graph page's load time from 7.0 to 2.3 seconds. None of the runs give the trace size, machine or PHP version, and the PHP timing behind the 10x is never shown. The code never left a branch of the author's inferno fork (last commit September 2019), so there is no released tool to adopt.

**Why tier D:** A short first-party post and embedded tweets; ratios and one absolute time, with no input, hardware or PHP version.

## Use it when

- You fold large Xdebug traces into flame graphs often enough that the PHP script hits time limits, and can build from a fork

## Skip it when

- You need a maintained tool: the port lives only on an unmerged 2019 branch
- Your traces are small enough that the PHP script finishes quickly

## How it is fast

A compiled single pass over the trace file: the port replaced intermediate collect() calls with iterator chains, removed repeated allocations and duplicate calculations, and split lines more efficiently, where the PHP script interprets each line.

## What it costs

- Must be built from source from a fork that tracks inferno 0.8

## Problems with the evidence

- No trace size, machine or PHP version given; the 10x rests on a 91 ms Rust time with no PHP time shown
- Measured against PHP 7-era interpreters in February 2019

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> My initial tests (using hyperfine) saw a 3x speedup:
>
> — [daniellockyer.com/rewriting-stackcollapse-xdebug/](https://daniellockyer.com/rewriting-stackcollapse-xdebug/)

> I switched out the PHP version for my Rust version on my frontend and saw a drop in load time from 7.0 seconds to 2.3 seconds, a similar result.
>
> — [daniellockyer.com/rewriting-stackcollapse-xdebug/](https://daniellockyer.com/rewriting-stackcollapse-xdebug/)

> I'm also in the process of merging a PR someone sent to get up to 4.7x faster than the PHP version.
>
> — [daniellockyer.com/rewriting-stackcollapse-xdebug/](https://daniellockyer.com/rewriting-stackcollapse-xdebug/)

> We're now at 5x the PHP speed!
>
> — [daniellockyer.com/rewriting-stackcollapse-xdebug/](https://daniellockyer.com/rewriting-stackcollapse-xdebug/)

> I received another pull request which brought it down to 91ms, or about 10x faster than the PHP version!
>
> — [daniellockyer.com/rewriting-stackcollapse-xdebug/](https://daniellockyer.com/rewriting-stackcollapse-xdebug/)

> February 08, 2019
>
> — [daniellockyer.com/rewriting-stackcollapse-xdebug/](https://daniellockyer.com/rewriting-stackcollapse-xdebug/)

> The code is currently sitting in my fork of the inferno repository but I hope to get it merged when the project matures.
>
> — [daniellockyer.com/rewriting-stackcollapse-xdebug/](https://daniellockyer.com/rewriting-stackcollapse-xdebug/)

</details>
