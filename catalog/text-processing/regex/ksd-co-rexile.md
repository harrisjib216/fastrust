# ReXile (regex engine tuned for fast compilation, against the regex crate)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Regular expressions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Small safe-Rust regex engine with lookaround and backreferences that claims 10-100x faster pattern compilation than regex, without published current measurements; matching is mixed.

| | |
|---|---|
| **Beats** | The regex crate (pinned at 1.13.1 as a dev-dependency for benchmarks) |
| **Claimed result** | README: compilation 10-100x faster; compiling \d+ and [a-zA-Z_]\w* 40-100x faster; loading 1000 patterns ~100x faster (0.02s vs ~2s); simple-pattern matching ~1.3-3x faster; complex captures/(?i) 2-4x slower. Crate description: 22x faster compilation. Old results (January 22, 2026): \d+ 2.76ns vs 10.21ns; \w+ 3.03ns vs 8.63ns; simple literal 20.23ns vs 8.80ns (2.30x slower); version in 10k no-match text 4453.56ns vs 93.78ns (47.49x slower) |
| **Workload** | Compiling common patterns and matching them on short strings, log lines and 1-10 KB texts |
| **Metric** | time per compile or match (perf_compare example and Criterion) |
| **Hardware** | Unstated |
| **OS** | Linux (old results) |
| **Toolchain** | Rust 1.84+ --release (old results); regex 1.13.1 as the benchmark baseline |
| **Measured** | 2026-01-22 |
| **Last commit** | 2026-09-24 |
| **Platforms** | Any Rust target; safe Rust, depends on memchr and aho-corasick |
| **Install** | cargo add rexile |
| **Links** | [repository](https://github.com/KSD-CO/rexile) · [documentation](https://docs.rs/rexile) · [benchmark](https://github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbeb33/PERFORMANCE_RESULTS.md) |

## Verdict

The current README asserts compilation 10-100x (40-100x for simple patterns) faster than regex and 1000 patterns loaded in 0.02 s vs ~2 s, but publishes no table, machine or toolchain for it; the crate description says 22x. The only detailed results file is marked as old (January 2026, v0.2) and shows matching mixed: 1.2-3.7x faster on \d+, \w+, short version strings and one long email text (derived from page data), but 2.3x-47x slower on literals, URLs, emails and long texts. The README itself concedes complex captures and case-insensitive patterns are 2-4x slower. Fast compilation is plausible for a smaller engine without Unicode classes, but the size of the gain is unmeasured in public.

**Why tier C:** First-party; runnable comparison examples and Criterion benches against regex are in the repository, but no current results with hardware or toolchain are published and the only results file is stale.

## Use it when

- Rule engines or DSLs that compile thousands of simple dynamic patterns at startup
- You need lookaround or backreferences, which regex does not support

## Skip it when

- Matching throughput matters on complex patterns or long inputs, where regex was far faster
- You need Unicode property classes, named groups or scoped flags, which ReXile does not support

## How it is fast

It skips building full automata: patterns are classified into literal, alternation, character-class and sequence matchers with memchr/aho-corasick prefilters, and a DFA is compiled only selectively, so construction is cheap; the price is weaker matching on complex patterns and long texts.

## What it costs

- Backtracking features (lookaround, backreferences) give up regex's linear-time guarantee

## Problems with the evidence

- No published compile-time table, hardware or toolchain for the headline claim
- The detailed results file is labelled as old (v0.2) and predates many changes
- The README's '10-100x' and the crate description's '22x' disagree

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> | ⚡ Compilation | **10-100x faster** | | 🚀 Matching (simple patterns) | **~1.3-3x faster** |
>
> — [github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbe…](https://github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbeb33/README.md)

> - Compiling `\d+`, `[a-zA-Z_]\w*`, and similar patterns: **40-100x faster** than `regex`.
>
> — [github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbe…](https://github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbeb33/README.md)

> - Matching complex captures/sequences (`(\w+)@(\w+)`, `(?i)`): **2-4x slower** — an accepted trade-off. - Loading 1000 patterns at startup: **~100x faster** (0.02s vs ~2s).
>
> — [github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbe…](https://github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbeb33/README.md)

> description = "A blazing-fast regex engine with 22x faster compilation and optimized case-insensitive matching"
>
> — [github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbe…](https://github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbeb33/Cargo.toml)

> regex = "=1.13.1"  # Differential tests and benchmark baseline only
>
> — [github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbe…](https://github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbeb33/Cargo.toml)

> > **Note for v0.2.0:** This file contains old benchmark results. See README.md for current performance metrics.
>
> — [github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbe…](https://github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbeb33/PERFORMANCE_RESULTS.md)

> Tested on: January 22, 2026 Platform: Linux Rust Version: 1.84+
>
> — [github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbe…](https://github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbeb33/PERFORMANCE_RESULTS.md)

> | **Word Pattern (\w+)** | **3.03ns** | 8.63ns | **0.35x** | **+64.8%** | | **Digit Pattern (\d+)** | **2.76ns** | 10.21ns | **0.27x** | **+73.0%** |
>
> — [github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbe…](https://github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbeb33/PERFORMANCE_RESULTS.md)

> | Simple Literal | 20.23ns | 8.80ns | 2.30x | Acceptable |
>
> — [github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbe…](https://github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbeb33/PERFORMANCE_RESULTS.md)

> | Version (no match, 10k) | 4453.56ns | 93.78ns | 47.49x | Needs optimization |
>
> — [github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbe…](https://github.com/KSD-CO/rexile/blob/62f7afc9a8cd6122848c631a0118eccf0cdbeb33/PERFORMANCE_RESULTS.md)

</details>
