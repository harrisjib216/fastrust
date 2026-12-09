# ferrosearch (MiniSearch-compatible in-memory full-text search in Rust via N-API; @shiftlabs/ferrosearch)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust with N-API bindings` · `MIT` · 🟢 active

> A native MiniSearch port that indexes, serializes and loads 1.2-5x faster and uses 3x less memory, but searches at only 0.3-0.5x minisearch's speed.

| | |
|---|---|
| **Beats** | minisearch 7.2.0, the pure-JavaScript in-memory full-text search library it reimplements |
| **Claimed result** | README, relative to minisearch 7.2.0: serialize index 5x; load serialized index 2.8x; auto suggestion 1.6x; indexing from JSON 1.3x; indexing from objects 1.15x; selective queries 1.0x; repeated queries 0.5x; exact / prefix / fuzzy search 0.3–0.5x. Loading a 12 MB index 3.8x faster. Memory about 6.8 MB vs 22 MB RSS. |
| **Workload** | Billboard corpus (5,086 documents, two indexed fields): indexing, serialization, loading, suggestions and searches of several kinds. |
| **Metric** | speed relative to minisearch (higher is faster) |
| **Hardware** | Apple Silicon (model not stated) |
| **OS** | macOS |
| **Toolchain** | Bun 1.3 |
| **Measured** | 2026 |
| **Last commit** | 2026-08-17 |
| **Platforms** | Node.js and Bun |
| **Install** | npm install @shiftlabs/ferrosearch |
| **Links** | [repository](https://github.com/shift-labs-ai/ferrosearch) · [benchmark](https://github.com/shift-labs-ai/ferrosearch/blob/a57ab5641d46735eacbe86b442337332660a9b11/README.md) |

## Verdict

The README's own table shows the native port faster than minisearch for indexing (1.15x-1.3x), serializing (5x), loading (2.8x, 3.8x on a 12 MB index) and auto-suggestion (1.6x), level on selective queries, and slower on the main job: exact, prefix and fuzzy search run at 0.3x-0.5x of minisearch's speed and cached repeated queries at 0.5x, because every result array crosses the native boundary as JSON. It does use about 3x less memory (6.8 MB vs 22 MB RSS).

**Why tier C:** First-party committed benchmarks with a reproduce command, on unspecified Apple Silicon with Bun 1.3; only relative figures are published.

## Use it when

- Index build, load or memory footprint matter more than query speed (cold starts, many indexes in memory)

## Skip it when

- Your hot path is search with many results: minisearch is 2-3x faster

## How it is fast

Flat-vector posting lists, interned field names and streaming index loading make build, save and load cheaper; search loses because results are serialized to JSON across the N-API boundary and parsed in JavaScript.

## What it costs

- Native addon in place of a pure-JS dependency
- No async add/load variants

## Problems with the evidence

- Relative numbers only, on one unspecified Apple Silicon machine

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> The committed benchmarks run against minisearch 7.2.0 on the Billboard corpus (5,086 documents, two indexed fields). Measurements use Bun 1.3 on Apple Silicon, with warmup.
>
> — [github.com/shift-labs-ai/ferrosearch/blob/a57ab5641d46735eacbe86b44…](https://github.com/shift-labs-ai/ferrosearch/blob/a57ab5641d46735eacbe86b442337332660a9b11/README.md)

> | Serialize index (`toJsonString`) | 5x | | Load serialized index | 2.8x | | Auto suggestion | 1.6x | | Indexing from a JSON string (`addAllJson`) | 1.3x | | Indexing from JavaScript objects | 1.15x | | Selective queries (few results) | 1.0x | | Repeated queries (result cache) | 0.5x | | Exact / prefix / fuzzy search (cold, mixed incl. broad queries) | 0.3–0.5x |
>
> — [github.com/shift-labs-ai/ferrosearch/blob/a57ab5641d46735eacbe86b44…](https://github.com/shift-labs-ai/ferrosearch/blob/a57ab5641d46735eacbe86b442337332660a9b11/README.md)

> Memory: approximately 6.8 MB RSS per index versus approximately 22 MB for the JavaScript implementation on the same corpus
>
> — [github.com/shift-labs-ai/ferrosearch/blob/a57ab5641d46735eacbe86b44…](https://github.com/shift-labs-ai/ferrosearch/blob/a57ab5641d46735eacbe86b442337332660a9b11/README.md)

> on a 12 MB knowledge-base index (5,000 long documents, ~15,000 terms), loading is 3.8x faster than the JavaScript implementation.
>
> — [github.com/shift-labs-ai/ferrosearch/blob/a57ab5641d46735eacbe86b44…](https://github.com/shift-labs-ai/ferrosearch/blob/a57ab5641d46735eacbe86b442337332660a9b11/README.md)

> Bulk queries with large result sets therefore favor the JavaScript implementation.
>
> — [github.com/shift-labs-ai/ferrosearch/blob/a57ab5641d46735eacbe86b44…](https://github.com/shift-labs-ai/ferrosearch/blob/a57ab5641d46735eacbe86b442337332660a9b11/README.md)

</details>
