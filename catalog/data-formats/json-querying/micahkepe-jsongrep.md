# jsongrep (jg, DFA-based JSON path search)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON querying (jq filters and JSONPath)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> grep-like JSON path search compiled to a DFA; about 1.8x faster than the jaq library on simple paths over a 190 MB file and 21x on recursive search, but it is a search tool, not a jq replacement.

| | |
|---|---|
| **Beats** | jaq (jaq-core 3 used as a library), plus jmespath, jsonpath-rust and jql; the C jq the title names is not in the benchmark |
| **Claimed result** | End-to-end (parse + compile + search) on xlarge (~190 MB citylots.json), Criterion mean, jsongrep vs jaq: simple_field 426.98 ms vs 771.03 ms, array_wildcard 427.36 ms vs 785.06 ms, geo_recursive_coords 626.76 ms vs 13.081 s; jmespath took 1.5528 s and jql 1.3742 s on simple_field. That is about 1.8x faster than jaq on simple paths and 21x on the recursive search (derived from page data) |
| **Workload** | Path queries (a top-level field, an array wildcard, a recursive descent to every coordinates key) over a 190 MB GeoJSON document, measured end to end from the JSON text with nothing pre-parsed or pre-compiled |
| **Metric** | time (Criterion mean) |
| **Hardware** | 2021 MacBook Pro (M1, 16 GB RAM) |
| **OS** | macOS |
| **Toolchain** | cargo bench --bench query (Criterion); rustc version not stated |
| **Measured** | 2026-02 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any Rust target; Homebrew and cargo install for the jg CLI; MSRV 1.88 |
| **Install** | cargo install jsongrep |
| **Links** | [repository](https://github.com/micahkepe/jsongrep) · [documentation](https://docs.rs/jsongrep) · [benchmark](https://micahkepe.com/blog/jsongrep/) |

## Verdict

End to end on a 190 MB file, jsongrep ran simple paths in 427 ms against jaq's 771 to 785 ms (about 1.8x, mostly from zero-copy parsing) and a recursive search in 627 ms against 13.1 s (about 21x). The title says "faster than jq", but the benchmark uses jaq's library, not the jq binary, and jsongrep's query language is deliberately less expressive (no filters or arithmetic).

**Why tier A:** First-party; the Criterion suite and its HTML reports are public, and the benches README states the machine (2021 MacBook Pro, M1, 16 GB).

## Use it when

- You search large JSON documents for values at paths, including recursive descent, from the shell or Rust
- Recursive queries like jq's '.. | .x? // empty' are your bottleneck

## Skip it when

- You need transformations, filters, arithmetic or string interpolation, which jsongrep's query language does not have
- Your documents are small, where parse and compile costs dominate and differences shrink

## How it is fast

Compiles the path query (a regular language over keys and indices) into a DFA with Glushkov's construction, then walks the document once and prunes subtrees the DFA cannot match; the document is parsed zero-copy with serde_json_borrow instead of into an owned value tree.

## What it costs

- Less expressive query language than jq
- Borrowed parsing needs the whole input in memory

## Problems with the evidence

- The blog title compares with jq, but the suite measures jaq (a Rust jq clone used as a library), not the C jq binary
- The simple_field query on citylots.json matches almost nothing, so that row mostly measures parsing
- Criterion pages on the project site are republished with each benchmark run

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> | XLarge | `benches/data/citylots.json`                             | ~190 MB | disk (see below) |
>
> — [github.com/micahkepe/jsongrep/blob/cf158a5180ed0dd8a9d3ac7793bf09fd…](https://github.com/micahkepe/jsongrep/blob/cf158a5180ed0dd8a9d3ac7793bf09fd0bf20dbc/benches/README.md)

> I ran the benchmarks on my 2021 MacBook Pro (M1, 16 GB RAM, 1 TB SSD).
>
> — [github.com/micahkepe/jsongrep/blob/cf158a5180ed0dd8a9d3ac7793bf09fd…](https://github.com/micahkepe/jsongrep/blob/cf158a5180ed0dd8a9d3ac7793bf09fd0bf20dbc/benches/README.md)

> | **jaq**           | `jaq-core` + `jaq-std` + `jaq-json` | `jaq_json::Val`            | Arena + Loader + Compiler                  | `.foo.bar`, `..`, `.[]`         |
>
> — [github.com/micahkepe/jsongrep/blob/cf158a5180ed0dd8a9d3ac7793bf09fd…](https://github.com/micahkepe/jsongrep/blob/cf158a5180ed0dd8a9d3ac7793bf09fd0bf20dbc/benches/README.md)

> Mean 424.30 ms 426.98 ms 429.59 ms
>
> — [micahkepe.com/jsongrep/end_to_end_xlarge/jsongrep/simple_field/repo…](https://micahkepe.com/jsongrep/end_to_end_xlarge/jsongrep/simple_field/report/index.html)

> Mean 767.66 ms 771.03 ms 774.07 ms
>
> — [micahkepe.com/jsongrep/end_to_end_xlarge/jaq/simple_field/report/in…](https://micahkepe.com/jsongrep/end_to_end_xlarge/jaq/simple_field/report/index.html)

> Mean 424.04 ms 427.36 ms 431.68 ms
>
> — [micahkepe.com/jsongrep/end_to_end_xlarge/jsongrep/array_wildcard/re…](https://micahkepe.com/jsongrep/end_to_end_xlarge/jsongrep/array_wildcard/report/index.html)

> Mean 774.50 ms 785.06 ms 796.82 ms
>
> — [micahkepe.com/jsongrep/end_to_end_xlarge/jaq/array_wildcard/report/…](https://micahkepe.com/jsongrep/end_to_end_xlarge/jaq/array_wildcard/report/index.html)

> Mean 626.33 ms 626.76 ms 627.18 ms
>
> — [micahkepe.com/jsongrep/end_to_end_xlarge/jsongrep/geo_recursive_coo…](https://micahkepe.com/jsongrep/end_to_end_xlarge/jsongrep/geo_recursive_coords/report/index.html)

> Mean 13.044 s 13.081 s 13.135 s
>
> — [micahkepe.com/jsongrep/end_to_end_xlarge/jaq/geo_recursive_coords/r…](https://micahkepe.com/jsongrep/end_to_end_xlarge/jaq/geo_recursive_coords/report/index.html)

> Mean 1.5374 s 1.5528 s 1.5728 s
>
> — [micahkepe.com/jsongrep/end_to_end_xlarge/jmespath/simple_field/repo…](https://micahkepe.com/jsongrep/end_to_end_xlarge/jmespath/simple_field/report/index.html)

> Mean 1.3263 s 1.3742 s 1.4402 s
>
> — [micahkepe.com/jsongrep/end_to_end_xlarge/jql/simple_field/report/in…](https://micahkepe.com/jsongrep/end_to_end_xlarge/jql/simple_field/report/index.html)

> jsongrep is faster than {jq, jmespath, jsonpath-rust, jql}
>
> — [micahkepe.com/blog/jsongrep/](https://micahkepe.com/blog/jsongrep/)

> The query language is deliberately less expressive than jq's.
>
> — [micahkepe.com/blog/jsongrep/](https://micahkepe.com/blog/jsongrep/)

</details>
