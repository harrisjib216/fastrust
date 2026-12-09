# simdxml

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> SIMD XML parser that builds a flat structural index with XPath 1.0; up to 4x faster than quick-xml on attribute-heavy files, near parity on text-heavy ones.

| | |
|---|---|
| **Beats** | quick-xml and roxmltree for parsing in Rust; pugixml (C++) and xmllint (libxml2) for XPath queries |
| **Claimed result** | Parse: attr-heavy 1 MB 216µs vs quick-xml 859µs and roxmltree 3,909µs (4.0x); PubMed 195 MB 136ms vs quick-xml 153ms (1.1x); Tiger SVG 69 KB 20µs vs 31µs (1.6x). End-to-end XPath on M4 Max: DBLP 5.1 GB 3.2s vs pugixml 8.3s (2.6x); attribute-heavy XML on Ryzen 9 3950X 14.7ms vs pugixml 38.8ms and xmllint 257.7ms |
| **Workload** | Parsing real-world XML files (PubMed, patents, SVG, synthetic attribute-heavy records) and running XPath queries over them |
| **Metric** | time |
| **Hardware** | Apple M4 Max (NEON); AMD Ryzen 9 3950X (AVX2) |
| **Last commit** | 2026-03-28 |
| **Platforms** | portable; SIMD on x86 (AVX2) and ARM (NEON) |
| **Install** | cargo add simdxml (or cargo install simdxml-cli for the sxq tool) |
| **Links** | [repository](https://github.com/simdxml/simdxml) · [documentation](https://docs.rs/simdxml) · [benchmark](https://github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844e83b0/README.md) |

## Verdict

On attribute-heavy XML it parses 4.0x faster than quick-xml and about 18x faster than roxmltree, but on a 195 MB PubMed file single-threaded it is only 1.1x faster than quick-xml, and the README says pugixml still wins count() and contains() queries. The parse comparison sets an index-building parser against quick-xml's event stream.

**Why tier C:** First-party; machines are named and the bench scripts and Criterion harness are in the repository, but no rustc version, flags or dates are given.

## Use it when

- You run XPath queries over large or attribute-dense XML files
- You want a queryable index rather than a streaming event reader

## Skip it when

- Your XML is text-heavy and you only stream through it once: quick-xml was within 1.1x on PubMed
- Your queries are count() or contains() aggregations, which pugixml won in the README

## How it is fast

simdjson-style structural indexing: SIMD passes classify tags, quotes and attributes in bulk into flat arrays instead of a node-per-element DOM, and large files are mmap'd and parsed in parallel.

## What it costs

- Builds and keeps a structural index in memory instead of streaming
- Fewer features than a full DOM library for editing XML

## Problems with the evidence

- First-party; no rustc version, build flags or date for the numbers
- quick-xml is a streaming event reader and roxmltree a read-only DOM, so the parse comparison is not like for like

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> Benchmarked on Apple M4 Max (NEON) and AMD Ryzen 9 3950X (AVX2).
>
> — [github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844…](https://github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844e83b0/README.md)

> | DBLP 5.1 GB (`//article`) | 3.2s | 8.3s | — | **2.6x** |
>
> — [github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844…](https://github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844e83b0/README.md)

> | sxq | 14.7ms | — | | pugixml | 38.8ms | 2.6x slower | | xmllint | 257.7ms | 17.5x slower |
>
> — [github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844…](https://github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844e83b0/README.md)

> | PubMed 195 MB (1 thread) | 136ms | 153ms | — | **1.1x** |
>
> — [github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844…](https://github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844e83b0/README.md)

> | Attr-heavy 1 MB | 216µs | 859µs | 3,909µs | **4.0x** |
>
> — [github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844…](https://github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844e83b0/README.md)

> | Tiger SVG 69 KB | 20µs | 31µs | 153µs | **1.6x** |
>
> — [github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844…](https://github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844e83b0/README.md)

> pugixml wins on scalar aggregation queries (`count()`) and text predicates (`contains()`) where its single-pass DOM build has lower overhead.
>
> — [github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844…](https://github.com/simdxml/simdxml/blob/539577043c27e537c2cf9e5a38e5e10d844e83b0/README.md)

</details>
