# memgentic-native (Rust text processing, parsers and graph for the Memgentic memory layer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust (PyO3, petgraph)` · `Apache-2.0` · 🟡 stale

> An optional Rust add-on for Memgentic whose 5-50x speedup claims have no measurements and disagree with its own package README.

| | |
|---|---|
| **Beats** | Memgentic's pure-Python fallbacks (regex credential scrubbing, JSONL/protobuf parsing) and NetworkX for the knowledge graph |
| **Claimed result** | Main README: '5-50x' (credential scrubbing 20-50x, knowledge graph 10-50x); native README: textproc 5–15×, parsers 3–8×, graph 2–4× |
| **Workload** | Credential scrubbing, noise detection, transcript parsing and knowledge-graph traversal for an AI memory store |
| **Metric** | not stated |
| **Last commit** | 2026-07-04 |
| **Platforms** | Wheels for Linux x86_64/aarch64, macOS, Windows (CPython 3.12-3.13) |
| **Install** | pip install 'memgentic[native]' |
| **Links** | [repository](https://github.com/chariton-kyp/memgentic) · [documentation](https://pypi.org/project/memgentic-native/) · [benchmark](https://github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64378ad948324f/memgentic-native/README.md) |

## Verdict

The speedups are unmeasured ranges, and the project's two READMEs disagree. The main README says '5-50x' (credential scrubbing 20-50x, knowledge graph 10-50x vs NetworkX); the native package's README gives 5–15× for the same text processing, 3–8× for parsing and 2–4× for graphs. The repository's benchmarks directory evaluates memory retrieval quality, not native vs Python speed, and no script, hardware or results back either table.

**Why tier D:** First-party ranges with no benchmark code, hardware or results; the two first-party sources contradict each other.

## Use it when

- You already run Memgentic and want the optional native module installed

## Skip it when

- You are relying on the advertised speedups: none are measured

## How it is fast

Moves regex-heavy scrubbing, transcript parsing and graph traversal (petgraph instead of NetworkX) into a PyO3 module, auto-detected with pure-Python fallbacks.

## What it costs

- Wheels only for CPython 3.12 and 3.13

## Problems with the evidence

- No benchmark exists for the native module; the two published ranges conflict

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> - **Rust native acceleration** — optional PyO3 module makes hot paths 5-50x faster (auto-detected, pure Python fallback)
>
> — [github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64…](https://github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64378ad948324f/README.md)

> | Credential scrubbing | 20-50x faster |
>
> — [github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64…](https://github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64378ad948324f/README.md)

> | Knowledge graph (petgraph vs NetworkX) | 10-50x faster |
>
> — [github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64…](https://github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64378ad948324f/README.md)

> | **`textproc`** | credential scrubbing, noise detection, content classification | 5–15× |
>
> — [github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64…](https://github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64378ad948324f/memgentic-native/README.md)

> | **`parsers`** | JSONL / Protocol Buffers / Markdown stream parsing | 3–8× |
>
> — [github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64…](https://github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64378ad948324f/memgentic-native/README.md)

> | **`graph`** | knowledge-graph traversal via `petgraph` | 2–4× on large graphs |
>
> — [github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64…](https://github.com/chariton-kyp/memgentic/blob/c018c373b85f821e7f9313285d64378ad948324f/memgentic-native/README.md)

</details>
