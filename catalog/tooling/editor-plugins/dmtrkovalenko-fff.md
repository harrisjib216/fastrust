# fff / fff.nvim (resident file and content search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered editor plugins (Neovim, Vim, Emacs)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust file-search core behind fff.nvim and an MCP server; claims 10x over fzf and 20-50x over ripgrep by keeping the index warm, but publishes no search benchmark and its agent test is mixed.

| | |
|---|---|
| **Beats** | Spawning ripgrep for content search and fzf for file-name search (the backends of Telescope, fzf-lua and shell-based agent tools) |
| **Claimed result** | On MacOS about 20-50 times faster than ripgrep for content search and around 10 times faster than fzf for file name search; 3-9 SECONDS per ripgrep spawn vs sub-10 ms per FFF query on a 500k-file Chromium checkout. Held-out agent tasks, shell vs FFF time: 10.7 s vs 9.0 s and 8.1 s vs 9.0 s |
| **Workload** | Repeated fuzzy file-name and content searches over a repository from a long-running process (Neovim, an MCP server or an SDK), compared with one ripgrep or fzf process per search |
| **Metric** | per-query latency (claimed); agent task wall time (measured) |
| **OS** | macOS (for the 20-50x figure) |
| **Last commit** | 2026-12-04 |
| **Platforms** | Linux, macOS, Windows; Neovim plugin, MCP server, C library, Node/Bun and Python bindings |
| **Install** | Neovim: add dmtrKovalenko/fff.nvim with your plugin manager; MCP: brew install dmtrKovalenko/fff/fff-mcp |
| **Links** | [repository](https://github.com/dmtrKovalenko/fff) · [documentation](https://docs.rs/crate/fff-search/latest) · [benchmark](https://github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c85206681cbf72/README.md) |

## Verdict

The speed claims, about 20-50 times faster than ripgrep and around 10 times faster than fzf on macOS, and 3-9 seconds per ripgrep spawn against sub-10 ms per query on a 500k-file Chromium checkout, come with no published benchmark, data or machine. They also compare a warm, resident index against a cold process that re-walks the tree each call, which the README itself frames as the source of the win and says loses on one-off searches. The only published end-to-end comparison, AI agents on six held-out tasks, is mixed: 9.0 s vs 10.7 s for one model and 9.0 s vs 8.1 s (slower than shell search) for the other.

**Why tier D:** First-party prose figures without methodology; the published chart and held-out table measure agent task time, not search time, and the repository's Criterion suite tracks regressions rather than comparing against ripgrep or fzf.

## Use it when

- An editor or agent runs many searches per session over the same large repository
- You want typo-tolerant, frecency-ranked file picking in Neovim

## Skip it when

- One-off searches from a shell: the README says ripgrep is still the right tool
- Memory is tight: the resident index costs about 26 MB on a 14k-file repo and a few hundred MB on Chromium

## How it is fast

fff walks the repository once, keeps paths in a contiguous arena, a small content index and a memory-mapped file cache in a long-lived process, updates them with a file watcher, and answers queries with SIMD fuzzy matching (frizbee-derived), SIMD memmem and the regex crate across threads. ripgrep and fzf, run as commands, pay process startup, .gitignore parsing and a directory walk on every call.

## What it costs

- Holds the index and file cache in RAM for the life of the process
- A background watcher and native library per platform

## Problems with the evidence

- No published methodology or data for the 20-50x and 10x figures
- Warm resident index vs cold CLI process is not a like-for-like comparison of search algorithms
- In the held-out agent test one model finished slower with fff than with shell search

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> On MacOS FFF is about 20-50 times faster than ripgrep for content search and around 10 times faster than fzf for file name search.
>
> — [github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c852066…](https://github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c85206681cbf72/crates/fff-core/README.md)

> On a 500k-file Chromium checkout, that is the difference between 3-9 **SECONDS** per ripgrep spawn and sub-10 ms per FFF query.
>
> — [github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c852066…](https://github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c85206681cbf72/README.md)

> Ripgrep and fzf are great tools, but they are command-line programs: every call forks a new process, re-reads `.gitignore`, re-stats directories, and rebuilds whatever state it needs in memory before it can answer.
>
> — [github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c852066…](https://github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c85206681cbf72/README.md)

> Main wins on repeated-search workloads. Loses on "grep once from bash and exit."
>
> — [github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c852066…](https://github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c85206681cbf72/README.md)

> | Opus 5.5 | 10.7 s | 9.0 s | 58.3k | 49.2k | | GPT-6 Astra | 8.1 s | 9.0 s | 43.9k | 49.3k |
>
> — [github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c852066…](https://github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c85206681cbf72/README.md)

> The chart compares warm FFF MCP with shell search in the small and big repos. Startup and indexing are excluded.
>
> — [github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c852066…](https://github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c85206681cbf72/README.md)

> On a 14k-file repo that costs about 26 MB resident. On a 500k-file repo like Chromium, expect a few hundred MB.
>
> — [github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c852066…](https://github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c85206681cbf72/README.md)

> The workflow runs FFF's existing Criterion benchmarks on `load`.
>
> — [github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c852066…](https://github.com/dmtrKovalenko/fff/blob/00999514be020a3b5236131849c85206681cbf72/perf/README.md)

</details>
