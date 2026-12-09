# skim (sk, fuzzy finder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust fzf alternative; in its own runs it was 1.9x to 4x faster than fzf 0.70 at 10M to 100M lines, but tied at 100K and slower at 1M.

| | |
|---|---|
| **Beats** | fzf 0.70.0 (the Go command-line fuzzy finder), run the same way in tmux |
| **Claimed result** | skim 4.0.0: sk is now beating fzf in interactive matching for time, peak memory usage and CPU usage; 10 million path-like items, query test, 50 runs: average 3.827s vs 5.421s for fzf 0.70.0, peak memory 1589.2 MB vs 2015.3 MB, peak CPU 528.9% vs 1301.1%. skim 4.3.0: up to 4x as fast as fzf with 100M items. Average time sk v4.3.0 vs fzf 0.70.0: 100K items 0.1753 vs 0.1756 s; 1M items 0.1969 vs 0.1773 s (fzf faster; RAM 286.5 vs 156.9 MB); 10M items 0.984 vs 1.868 s; 100M items 10.113 vs 40.840 s. That is 1.0x, 0.90x, 1.9x and 4.0x (derived from page data). |
| **Workload** | The interactive sk or fzf UI started inside a tmux session and fed a generated file of path-like ASCII lines (100K to 100M items) with the query 'test'; time until the status line's matched count stops changing, plus peak RSS and CPU |
| **Metric** | time to a stable result (s), peak memory, peak CPU |
| **Toolchain** | sk v4.0.0 and v4.3.0 release builds; fzf 0.70.0 |
| **Measured** | 2026-03-31 |
| **Last commit** | 2026-12-02 |
| **Platforms** | Linux, macOS and Windows (since 4.1.0); also usable as a library |
| **Install** | cargo install skim, a release binary, or your package manager (brew install sk) |
| **Links** | [repository](https://github.com/skim-rs/skim) · [documentation](https://docs.rs/skim) · [benchmark](https://newreleases.io/project/github/skim-rs/skim/release/v4.3.0) |

## Verdict

skim 4.0 announced that sk now beats fzf on time, peak memory and CPU, and 4.3.0 said up to 4x as fast with 100M items. Its own 4.3.0 tables bear out the large-input end (0.984 vs 1.868 s at 10M items, 10.113 vs 40.840 s at 100M), but at 100K items the two tied at 0.175 s, and at 1M items fzf was faster (0.1773 vs 0.1969 s) and used less CPU and about half the memory. The 4.0 claim of lower memory and CPU holds only from 10M items up.

**Why tier C:** First-party. The benchmark harness (benches/cli.rs and a justfile recipe) is in the repository and the fzf version is given, but no hardware, OS or run count is stated for the 4.3.0 tables, and nobody outside the project has published a run.

## Use it when

- You filter very large inputs (10 million lines or more), where its own runs show it ahead of fzf
- You want a fuzzy finder embedded as a Rust library

## Skip it when

- Typical interactive lists of up to a million lines: fzf was as fast or faster in skim's own runs, with less memory and CPU
- You rely on fzf-specific options or plugins; skim's flags differ in places

## How it is fast

Since 4.3.0 skim reads input and matches it on one custom thread pool with a coordinator shared between the reader and the matcher, replacing a single-threaded reader plus a rayon matcher, so ingestion of very large inputs overlaps with matching. Its default matcher since 4.0 is Arinae, its own fzf-style scorer.

## What it costs

- Higher CPU and memory than fzf at small and medium input sizes in its own runs (185.2% vs 50.7% CPU and 92.5 vs 36.7 MB at 100K items)
- The default matcher changed in 4.0 (to Arinae), so ranking can differ from fzf's

## Problems with the evidence

- Only first-party runs, with no hardware or OS stated for the 4.3.0 tables and nobody outside the project reproducing them
- The harness polls a tmux pane until the matched count stops changing, so sub-second results at 100K items may reflect the polling floor more than either tool
- The 4.3.0 tables are in the GitHub release notes, read here through the newreleases.io mirror; the CHANGELOG keeps only the 4.0.0 run
- fzf 0.70.0 only; one query ('test') on synthetic path-like ASCII lines

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> `sk` is now beating `fzf` in interactive matching for time, peak memory usage and CPU usage !
>
> — [github.com/skim-rs/skim/blob/10b5b2cb4642a0f58e258730b5b75079cf9566…](https://github.com/skim-rs/skim/blob/10b5b2cb4642a0f58e258730b5b75079cf9566b2/CHANGELOG.md)

> It uses a 10 million path-like ASCII items input file, and the query `test`.
>
> — [github.com/skim-rs/skim/blob/10b5b2cb4642a0f58e258730b5b75079cf9566…](https://github.com/skim-rs/skim/blob/10b5b2cb4642a0f58e258730b5b75079cf9566b2/CHANGELOG.md)

> === Results: sk v4.0.0 [baseline] === Completed runs: 50 / 50 Average items matched: 2895782 / 10000000  (min: 2895782, max: 2895782) Average time: 3.827s  (min: 3.576s, max: 4.090s) Average items/second: 2615767  (min: 2445033, max: 2796365) Average peak memory usage: 1589.2 MB  (min: 1518.6 MB, max: 1661.2 MB) Average peak CPU usage: 528.9%  (min: 457.0%, max: 740.0%)
>
> — [github.com/skim-rs/skim/blob/10b5b2cb4642a0f58e258730b5b75079cf9566…](https://github.com/skim-rs/skim/blob/10b5b2cb4642a0f58e258730b5b75079cf9566b2/CHANGELOG.md)

> === Results: fzf 0.70.0 === Completed runs: 50 / 50 Average items matched: 2895782 / 10000000  (min: 2895782, max: 2895782) +0.0% Average time: 5.421s  (min: 4.814s, max: 6.111s)  +41.7% Average items/second: 1848269  (min: 1636444, max: 2077385)  -29.3% Average peak memory usage: 2015.3 MB  (min: 1860.7 MB, max: 2173.9 MB) +26.8% Average peak CPU usage: 1301.1%  (min: 1229.0%, max: 1431.0%)  +146…
>
> — [github.com/skim-rs/skim/blob/10b5b2cb4642a0f58e258730b5b75079cf9566…](https://github.com/skim-rs/skim/blob/10b5b2cb4642a0f58e258730b5b75079cf9566b2/CHANGELOG.md)

> //! Measures ingestion + matching rate by running sk (or any compatible binary) //! inside a tmux session, streaming generated (or pre-existing) test data into //! it, and polling the status line until the matched count stabilises.
>
> — [github.com/skim-rs/skim/blob/10b5b2cb4642a0f58e258730b5b75079cf9566…](https://github.com/skim-rs/skim/blob/10b5b2cb4642a0f58e258730b5b75079cf9566b2/benches/cli.rs)

> This release brings a custom thread pool & coordinator shared between the reader & matcher (instead of a single-threaded reader and rayon for the matcher). In practice, this makes skim up to 4x as fast as fzf with 100M items in our benchmarks
>
> — [newreleases.io/project/github/skim-rs/skim/release/v4.3.0](https://newreleases.io/project/github/skim-rs/skim/release/v4.3.0)

> 100K items Binary Avg Time (s) Avg CPU (%) Avg RAM (MB) fzf 0.70.0 0.1756 50.7 36.7 sk v4.2.0 0.1755 173.0 104.9 sk v4.3.0 0.1753 185.2 92.5
>
> — [newreleases.io/project/github/skim-rs/skim/release/v4.3.0](https://newreleases.io/project/github/skim-rs/skim/release/v4.3.0)

> 1M items Binary Avg Time (s) Avg CPU (%) Avg RAM (MB) fzf 0.70.0 0.1773 655.1 156.9 sk v4.2.0 0.2266 779.7 275.2 sk v4.3.0 0.1969 893.7 286.5
>
> — [newreleases.io/project/github/skim-rs/skim/release/v4.3.0](https://newreleases.io/project/github/skim-rs/skim/release/v4.3.0)

> 10M items Binary Avg Time (s) Avg CPU (%) Avg RAM (MB) fzf 0.70.0 1.868 1548.8 1860.4 sk v4.2.0 1.338 894.9 1694.4 sk v4.3.0 0.984 1500.1 1798.2
>
> — [newreleases.io/project/github/skim-rs/skim/release/v4.3.0](https://newreleases.io/project/github/skim-rs/skim/release/v4.3.0)

> 100M items Binary Avg Time (s) Avg CPU (%) Avg RAM (GB) fzf 0.70.0 40.840 1964.5 19.03 sk v4.2.0 16.602 917.2 13.35 sk v4.3.0 10.113 1569.4 15.27
>
> — [newreleases.io/project/github/skim-rs/skim/release/v4.3.0](https://newreleases.io/project/github/skim-rs/skim/release/v4.3.0)

</details>
