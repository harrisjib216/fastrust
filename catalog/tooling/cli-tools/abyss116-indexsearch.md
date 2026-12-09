# IndexSearch (is, indexed code search with a per-project daemon)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Indexed rg-style search for huge source trees; milliseconds per query from a warm index, 4.6-12x faster than qgrep by its own timing.

| | |
|---|---|
| **Beats** | ripgrep (rg) and BSD grep scanning the tree on each search; qgrep as the like-for-like indexed search tool |
| **Claimed result** | Unreal Engine source, hot cache: Nanite 3.71ms vs qgrep 23.47ms, rg 2784.08ms, grep 32528.27ms (6.3x, 751x, 8772x); missing literal 0.08ms vs 14.86ms, 2767.36ms, 33634.95ms (186x, 34592x, 420437x); qualified-call regex 77.61ms vs 358.93ms, 3030.85ms (4.6x, 39x); Nanite in *.cpp 1.96ms vs 24.03ms, 967.51ms (12.2x, 493x); fresh index 10.56s vs qgrep update 18.28s (1.7x) |
| **Workload** | Searches over an Unreal Engine source checkout with a hot filesystem cache: a common token, a long symbol, a missing literal, a qualified-call regex and a literal restricted to *.cpp; plus building the index from scratch against a qgrep update |
| **Metric** | median time per search (is: internal --stats search time with stdout discarded; others: process wall time) |
| **OS** | macOS |
| **Last commit** | 2026-06-11 |
| **Platforms** | macOS, Linux and Windows |
| **Install** | brew install indexsearch (from the Abyss116/indexsearch tap), the install.sh or install.ps1 script, or cargo build --release |
| **Links** | [repository](https://github.com/Abyss116/IndexSearch) · [documentation](https://github.com/Abyss116/IndexSearch#readme) · [benchmark](https://github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f4a575c69b3/README.md) |

## Verdict

The 751x-34592x ratios against rg and 1,103x-420,437x against grep compare a warm persistent index served by a daemon with tools that read every file on every search, so they measure indexing, not a faster search. The comparison that matches it is qgrep, another indexed searcher, where is is 4.6x-12.2x faster on found matches and 1.7x faster to build the index. Even that ratio is inflated by method: the README says the is column is is's own --stats search time with output discarded, while qgrep, rg and grep are timed as whole processes.

**Why tier C:** First-party; the benchmark script and its arguments are published, but the hardware is given only as macOS with a hot cache, there is no date or tool versions, and is is timed differently from the other three tools.

## Use it when

- You search the same very large tree (game engines, monorepos) many times a day
- Agents or editors issue many searches and rg's per-search full scan is the bottleneck

## Skip it when

- One-off searches or small repositories, where building and maintaining an index costs more than it saves
- You cannot run a background daemon per project

## How it is fast

It builds a persistent index of the project and keeps it in a per-project daemon, so a search looks up candidate files in memory instead of walking and reading the tree, then verifies matches only in those files.

## What it costs

- Disk and memory for the index and a running daemon; results depend on the index being current

## Problems with the evidence

- Index-versus-scan comparison: the rg and grep ratios are not like-for-like
- is is timed with its own --stats figure while the other tools are timed as processes
- No hardware, versions or date; one codebase
- The grep column used BSD grep over a pre-enumerated file list

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> Local Unreal Engine benchmark on macOS, hot filesystem cache. The `is` column uses median `is --stats` search time with stdout discarded, matching the timing shown by the CLI. qgrep, `rg`, and grep columns are median process wall times.
>
> — [github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f…](https://github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f4a575c69b3/README.md)

> | Fresh index / qgrep update | 10.56s | 18.28s | n/a | n/a | 1.7x | n/a | n/a |
>
> — [github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f…](https://github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f4a575c69b3/README.md)

> | `Nanite` | 3.71ms | 23.47ms | 2784.08ms | 32528.27ms | 6.3x | 751x | 8772x |
>
> — [github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f…](https://github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f4a575c69b3/README.md)

> | missing literal | 0.08ms | 14.86ms | 2767.36ms | 33634.95ms | 186x | 34592x | 420437x |
>
> — [github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f…](https://github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f4a575c69b3/README.md)

> | qualified-call regex | 77.61ms | 358.93ms | 3030.85ms | 85606.64ms | 4.6x | 39x | 1103x |
>
> — [github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f…](https://github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f4a575c69b3/README.md)

> | `Nanite` in `*.cpp` | 1.96ms | 24.03ms | 967.51ms | 5492.97ms | 12.2x | 493x | 2797x |
>
> — [github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f…](https://github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f4a575c69b3/README.md)

> repeated searches use a persistent project index and a per-project daemon instead of walking the filesystem every time.
>
> — [github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f…](https://github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f4a575c69b3/README.md)

> The grep column uses macOS `/usr/bin/grep` over the same pre-enumerated benchmark file set
>
> — [github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f…](https://github.com/Abyss116/IndexSearch/blob/597db9f6c4d6811a5d9acc87bed77f4a575c69b3/README.md)

</details>
