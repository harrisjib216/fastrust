# Graf (code knowledge graph for agents, Graphify rewrite)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (SQLite storage)` · `Apache-2.0` · 🟢 active

> Rust rewrite of Graphify that keeps the code graph in indexed SQLite: about 1000x faster searches and 89x faster no-op updates on VS Code, but no faster to build.

| | |
|---|---|
| **Beats** | Graphify 0.9.64 (Python on NetworkX, graph stored as JSON), in code-only mode with clustering disabled |
| **Claimed result** | Full VS Code repository (19,036 files), M1 Mac mini: search 0.013 s vs 13.264 s (Graf 1006x faster; URI 29.7 ms vs 13.264 s 446x, Workbench 13.2 ms vs 14.000 s 1062x, ExtensionHost 10.9 ms vs 12.919 s 1190x); no-op update 0.88 s vs 77.97 s (88.6x); one-file comment update 61.80 s vs 75.91 s (1.23x); cold index 260.10 s vs 259.81 s (tied); cold peak memory 5.46 GB vs 7.92 GB. |
| **Workload** | Index the VS Code repository at bf715befd589605be045505d0456e4246054566f in code-only mode, then query three symbol names (warm, 20 samples for Graf, 5 for Graphify) and run incremental updates with no change and with one comment changed; wall time from process launch to exit. |
| **Metric** | wall time per command (s); peak RSS |
| **Hardware** | Apple M1 Mac mini (Macmini9,1), 16 GB RAM |
| **OS** | macOS 26.2 |
| **Measured** | 2026 |
| **Last commit** | 2026-09-22 |
| **Platforms** | Linux x64/ARM64 (glibc 2.28+), macOS 13+ (Intel and Apple Silicon), Windows x64 |
| **Install** | curl -fsSL https://raw.githubusercontent.com/ctxrs/graf/main/install.sh \| sh, or cargo install --path . --locked |
| **Links** | [repository](https://github.com/ctxrs/graf) · [benchmark](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md) |

## Verdict

On the full VS Code repository Graf answered searches in 13 ms against Graphify's 13.26 s (median of three terms, 446x-1,190x) and refreshed an unchanged graph in 0.88 s against 77.97 s, because it queries an indexed SQLite store instead of reloading a 496 MB JSON graph per command. The same table shows the gains don't extend to indexing: a one-file update was only 1.23x faster and cold indexing tied.

**Why tier C:** First-party, but with both tools' commits, the corpus commit, the machine, sample counts and the exact commands published; there is no benchmark script and no rustc version.

## Use it when

- Agents on a large repository issue many graph queries (callers, dependents, impact) and Graphify's per-query load time dominates
- You want a single binary with no Python environment for code-graph queries

## Skip it when

- Your bottleneck is building or rebuilding the graph: cold indexing tied and a one-file update was only 1.23x faster
- You rely on Graphify's Python API or its clustering, which Graf doesn't replicate
- Disk is tight: Graf's index was 6.28 GB against Graphify's 496 MB JSON

## How it is fast

Graphify's CLI loads the whole graph JSON into NetworkX for every query. Graf keeps nodes and edges in an indexed SQLite database, so a search is an index lookup, and an update rehashes files and touches only those that changed, publishing the result as one generation.

## What it costs

- Persistent index uses far more disk than Graphify's JSON
- An independent implementation, not a drop-in for Graphify's Python API

## Problems with the evidence

- One repository, one machine; Graf took 20 search samples and Graphify five
- The two tools build different graphs (Graf had 2.37x the nodes and 1.73x the edges), so query results aren't identical
- Search time for Graphify includes loading the graph JSON, which is the design difference being measured, not raw lookup speed

## Evidence

<details>
<summary>15 quotes from the sources, checked 2026-12-08</summary>

> | Search, median of three terms | 0.013 s | 13.264 s | Graf 1006x faster |
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> | No-op update | 0.88 s | 77.97 s | Graf 88.6x faster |
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> | One-file comment update | 61.80 s | 75.91 s | Graf 1.23x faster |
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> | Cold index | 260.10 s | 259.81 s | Effectively tied |
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> | Cold peak memory | 5.46 GB | 7.92 GB | Graf used 31% less |
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> | `URI` | 29.7 ms | 13.264 s | 446x |
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> | `Workbench` | 13.2 ms | 14.000 s | 1062x |
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> | `ExtensionHost` | 10.9 ms | 12.919 s | 1190x |
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> - Machine: Apple M1 Mac mini (`Macmini9,1`), 16 GB RAM, macOS 26.2.
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> - Corpus: the full VS Code repository at `bf715befd589605be045505d0456e4246054566f`, containing 19,036 regular files.
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> - Graphify: `b9cd9570728a5ff3485d2a1e36fe9a1272a368ae` (0.9.64).
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> Graf used 20 measured samples per term; Graphify used five.
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> | Nodes | 563,959 | 237,986 | 2.37x |
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> Graf's SQLite database was 6.28 GB, while Graphify's unindexed graph JSON was 496 MB.
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/docs/benchmarks.md)

> the CLI reloads the entire graph into memory for every query
>
> — [github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440…](https://github.com/ctxrs/graf/blob/b7d179d950710981383814183601024537d9a440/README.md)

</details>
