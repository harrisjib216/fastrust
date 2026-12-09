# SIFS (local code search for coding agents, against ripgrep, Semble and embedding search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Rust BM25-plus-embedding code search for agents: 2.7 ms warm queries after a 167 ms index, with far better ranking than ripgrep and slightly behind Semble.

| | |
|---|---|
| **Beats** | ripgrep as agents' usual code search, plus Semble (Python) and CodeRankEmbed embedding search |
| **Claimed result** | 63 repositories, 1,251 tasks: SIFS cold index 167.0 ms, warm query 2.7 ms, NDCG@10 0.8471; Semble 439.4 ms, 1.3 ms, 0.8544; CodeRankEmbed Hybrid 57.3 s, 16.9 ms, 0.8617; ripgrep 8.8 ms per query, NDCG@10 0.1257; cached repeat 0.0049 ms |
| **Workload** | Natural-language and symbol code-search queries over 63 pinned open-source repositories in 19 languages |
| **Metric** | cold index time, warm uncached query latency and NDCG@10 |
| **Measured** | 2026-05-07 |
| **Last commit** | 2026-10-08 |
| **Platforms** | macOS and Linux (Homebrew tap or cargo install); CPU-only |
| **Install** | cargo install --locked sifs |
| **Links** | [repository](https://github.com/tristanmanchester/sifs) · [documentation](https://docs.rs/sifs) · [benchmark](https://github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d12469165f5562a04f3a/docs/benchmark-report.md) |

## Verdict

On 1,251 annotated search tasks over 63 pinned repositories, SIFS answered warm queries in 2.7 ms after a 167.0 ms cold index, against 8.8 ms per ripgrep query, while ranking far better (NDCG@10 0.8471 vs 0.1257). The report is candid that it does not win everywhere: Semble ranks slightly better (0.8544) and answers warm queries faster (1.3 ms) though it indexes in 439.4 ms, and it warns against comparing the 0.0049 ms cached-repeat figure.

**Why tier C:** First-party; the benchmark binary and method are documented and the corpus is pinned, but the 'development machine' is not described.

## Use it when

- Giving a coding agent ranked, chunk-level results for natural-language questions about a repository
- Offline or CPU-only environments (BM25 mode needs no model files)

## Skip it when

- Exact regex matching across a tree, where ripgrep is the right tool
- You already run Semble, which ranked and queried slightly better in the same benchmark

## How it is fast

It builds an in-memory sparse BM25 index over code chunks in one pass and optionally fuses a small cached static embedding model, so queries are index lookups rather than full-tree scans or transformer inference.

## What it costs

- Requires building an index first (167 ms cold on the benchmark repositories)

## Problems with the evidence

- Machine not described
- Quality and speed are the author's own benchmark corpus

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> These measurements were collected on May 7, 2026, on the development machine.
>
> — [github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d1246916…](https://github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d12469165f5562a04f3a/docs/benchmark-report.md)

> | Method | NDCG@10 | Cold index | Warm uncached query | Cached repeat query |
>
> — [github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d1246916…](https://github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d12469165f5562a04f3a/docs/benchmark-report.md)

> | CodeRankEmbed Hybrid | 0.8617 | 57.3 s | 16.9 ms | n/a | | Semble | 0.8544 | 439.4 ms | 1.3 ms | n/a | | **SIFS** | **0.8471** | **167.0 ms** | **2.7 ms** | **0.0049 ms** |
>
> — [github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d1246916…](https://github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d12469165f5562a04f3a/docs/benchmark-report.md)

> | ripgrep | 0.1257 | 0.0000 ms | 8.8 ms | n/a |
>
> — [github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d1246916…](https://github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d12469165f5562a04f3a/docs/benchmark-report.md)

> The warm-query figure to compare against other tools is `2.7 ms`, not the `0.0049 ms` cached-repeat figure.
>
> — [github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d1246916…](https://github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d12469165f5562a04f3a/docs/benchmark-report.md)

> Benchmarks run across 63 pinned open-source repositories, 19 languages, and 1,251 annotated search tasks.
>
> — [github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d1246916…](https://github.com/tristanmanchester/sifs/blob/a978ca3379c93bafb5d0d12469165f5562a04f3a/README.md)

</details>
