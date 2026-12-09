# inferno (flame graph stack collapsers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `CDDL-1.0` · 🟢 active

> A Rust port of the FlameGraph toolkit whose stack collapsers run ~20x faster than Brendan Gregg's Perl stackcollapse scripts, by its own hyperfine comparison.

| | |
|---|---|
| **Beats** | Brendan Gregg's FlameGraph Perl scripts: stackcollapse-perf.pl, stackcollapse.pl (DTrace) and stackcollapse-sample.awk |
| **Claimed result** | inferno-collapse-perf ~20x faster than stackcollapse-perf.pl and inferno-collapse-dtrace ~20x faster than stackcollapse.pl; the sample collapser ~10x faster. Criterion on an AMD Ryzen 5 2600X: collapse/perf/1 182.53 MiB/s, collapse/perf/12 620.41 MiB/s; collapse/dtrace/1 159.20 MiB/s. |
| **Workload** | Collapsing the FlameGraph repository's example perf and DTrace stack files (and a large macOS sample file) into folded stacks, timed end to end with hyperfine (--warmup 20, 50 runs). |
| **Metric** | time (wall clock, CLI) |
| **Hardware** | Not stated for the ratio; criterion throughput on an AMD Ryzen 5 2600X desktop and an Intel Core i7-8650U laptop |
| **Toolchain** | cargo build --release; rustc not stated; Perl and awk versions not stated |
| **Measured** | 2019-07 |
| **Last commit** | 2026-11-15 |
| **Platforms** | Any target with std; collapsers for perf, DTrace, macOS sample, VTune, Visual Studio, ghcprof and others |
| **Install** | cargo install inferno (or cargo add inferno for the library) |
| **Links** | [repository](https://github.com/jonhoo/inferno) · [documentation](https://docs.rs/inferno) · [benchmark](https://github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f7af3/README.md) |

## Verdict

The README claims ~20x faster perf and DTrace collapsing and ~10x faster sample collapsing than the FlameGraph scripts, and ships compare.sh, a hyperfine run of both on the FlameGraph repository's own example stacks. The claim is old (2019) and published as a rounded ratio without the hyperfine output, but a compiled single-pass parser beating a Perl regex loop by an order of magnitude is unsurprising, and cargo-flamegraph and many profilers use inferno for this reason.

**Why tier C:** First-party, rounded ratios with no hardware or hyperfine output published; the comparison script and inputs are public and runnable.

## Use it when

- You collapse large perf or DTrace captures, or generate flame graphs in CI or from a Rust tool (it is what cargo-flamegraph uses)
- You want flame graph generation as a library call rather than a Perl dependency

## Skip it when

- Captures are small enough that the Perl scripts finish in a second or two
- You rely on an exotic stackcollapse-* script inferno has not ported

## How it is fast

Compiled, single-pass line parsers instead of Perl regular expressions, with byte-level parsing and hashing of stack frames, and optional multi-threaded collapsing of perf and DTrace input (the /N criterion rows).

## What it costs

- Output is meant to match the Perl tools, but options and edge cases can lag behind the upstream scripts

## Problems with the evidence

- The ~20x and ~10x figures date from 2019 and are rounded; compare.sh's hyperfine output and the machine are not published
- The 12-core criterion throughput comes from inferno's multi-threaded collapse, which the Perl scripts do not have, so it is not a single-thread comparison

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> `inferno-collapse-perf` is ~20x faster than `stackcollapse-perf.pl` and `inferno-collapse-dtrace` is ~20x faster than `stackcollapse.pl` (see `compare.sh`).
>
> — [github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f…](https://github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f7af3/README.md)

> In general, Inferno's perf and dtrace collapsers are ~20x faster than `stackcollapse-*`, and the sample collapser is ~10x faster.
>
> — [github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f…](https://github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f7af3/README.md)

> My desktop computer (AMD Ryzen 5 2600X) gets (`/N` means `N` cores):
>
> — [github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f…](https://github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f7af3/README.md)

> collapse/dtrace/1       time:   [8.2767 ms 8.2817 ms 8.2878 ms]                         thrpt:  [159.08 MiB/s 159.20 MiB/s 159.29 MiB/s]
>
> — [github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f…](https://github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f7af3/README.md)

> collapse/perf/1         time:   [16.386 ms 16.401 ms 16.416 ms]                         thrpt:  [182.37 MiB/s 182.53 MiB/s 182.70 MiB/s] collapse/perf/12        time:   [4.8056 ms 4.8254 ms 4.8460 ms]                         thrpt:  [617.78 MiB/s 620.41 MiB/s 622.97 MiB/s]
>
> — [github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f…](https://github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f7af3/README.md)

> hyperfine --warmup 20 -m 50 "$BIN/inferno-collapse-perf --all $f" "./flamegraph/stackcollapse-perf.pl --all $f"
>
> — [github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f…](https://github.com/jonhoo/inferno/blob/3ff817f82f89041ca790c8c4c145ef90682f7af3/compare.sh)

</details>
