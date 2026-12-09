# xmloxide (pure-Rust libxml2 reimplementation)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Memory-safe Rust rewrite of libxml2; parses at roughly libxml2's speed (3-13% slower on most documents) and serializes 1.5x-2.4x faster.

| | |
|---|---|
| **Beats** | libxml2 (C), called through the libxml crate bindings in the same Criterion run |
| **Claimed result** | Parse: Atom feed 26.7 µs vs libxml2 25.5 µs (~4% slower); SVG 58.5 µs vs 65.6 µs (12% faster); Maven POM 76.9 µs vs 74.2 µs; XHTML 69.5 µs vs 61.5 µs (~13% slower); 374 KB document 2.15 ms vs 2.08 ms (~3% slower). Serialize: 11.3 µs vs 17.5 µs (1.5x faster), 20.1 µs vs 47.5 µs (2.4x), 614 µs vs 1397 µs (2.3x). XPath: //entry/title 1.51 µs vs 1.63 µs (8% faster), //book[@id] 5.91 µs vs 15.99 µs (2.7x), count() 1.09 µs vs 1.67 µs (1.5x) |
| **Workload** | Parse five real-world documents (Atom, SVG, Maven POM, XHTML, a 374 KB file) into a tree, serialize three of them, and evaluate four XPath expressions |
| **Metric** | time per operation (Criterion) |
| **Measured** | 2026-03 |
| **Last commit** | 2026-11-20 |
| **Platforms** | Any Rust target with std; ships a C ABI for libxml2 users |
| **Install** | cargo add xmloxide |
| **Links** | [repository](https://github.com/jonwiggins/xmloxide) · [documentation](https://docs.rs/xmloxide) · [benchmark](https://github.com/jonwiggins/xmloxide/blob/d4f02f50de5348bba791e64ecb4d5480e23ab698/README.md) |

## Verdict

Parsing is not faster: xmloxide was slower on four of five documents (by about 3% to 13%) and 12% faster only on SVG. Serialization was 1.5x to 2.4x faster and XPath 1.08x to 2.7x faster. The summary's "within 3-4% on most documents" leaves out the XHTML page, where it was 13% slower.

**Why tier C:** First-party Criterion comparison with public benchmark code, but no hardware, OS, rustc or libxml2 version is stated.

## Use it when

- You want libxml2's feature set (DTD, XPath, HTML parsing, a C ABI) without C memory-safety exposure
- Your workload serializes or runs XPath heavily

## Skip it when

- Raw parse throughput is what matters; it trails libxml2 on most documents measured
- A streaming parser such as quick-xml is enough for the job

## How it is fast

Nodes live in an arena, so serialization walks contiguous memory instead of chasing malloc'd pointers. The parser uses byte-level pre-checks, bulk text scanning and ASCII fast paths for names; XPath fuses // steps and has name-test fast paths.

## What it costs

- Arena-allocated trees keep memory until the document is dropped

## Problems with the evidence

- No hardware, OS, compiler or libxml2 version is given
- Small set of documents; the largest is 374 KB

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Parsing throughput is competitive with libxml2 — within 3-4% on most documents, and **12% faster** on SVG. Serialization is **1.5-2.4x faster** thanks to the arena-based tree design. XPath is **1.1-2.7x faster** across all benchmarks.
>
> — [github.com/jonwiggins/xmloxide/blob/d4f02f50de5348bba791e64ecb4d548…](https://github.com/jonwiggins/xmloxide/blob/d4f02f50de5348bba791e64ecb4d5480e23ab698/README.md)

> | Atom feed | 4.9 KB | 26.7 µs (176 MiB/s) | 25.5 µs (184 MiB/s) | ~4% slower | | SVG drawing | 6.3 KB | 58.5 µs (103 MiB/s) | 65.6 µs (92 MiB/s) | **12% faster** | | Maven POM | 11.5 KB | 76.9 µs (142 MiB/s) | 74.2 µs (148 MiB/s) | ~4% slower | | XHTML page | 10.2 KB | 69.5 µs (139 MiB/s) | 61.5 µs (157 MiB/s) | ~13% slower | | Large (374 KB) | 374 KB | 2.15 ms (169 MiB/s) | 2.08 ms (175 MiB/s) |…
>
> — [github.com/jonwiggins/xmloxide/blob/d4f02f50de5348bba791e64ecb4d548…](https://github.com/jonwiggins/xmloxide/blob/d4f02f50de5348bba791e64ecb4d5480e23ab698/README.md)

> | Atom feed | 4.9 KB | 11.3 µs | 17.5 µs | **1.5x faster** | | Maven POM | 11.5 KB | 20.1 µs | 47.5 µs | **2.4x faster** | | Large (374 KB) | 374 KB | 614 µs | 1397 µs | **2.3x faster** |
>
> — [github.com/jonwiggins/xmloxide/blob/d4f02f50de5348bba791e64ecb4d548…](https://github.com/jonwiggins/xmloxide/blob/d4f02f50de5348bba791e64ecb4d5480e23ab698/README.md)

> | Simple path (`//entry/title`) | 1.51 µs | 1.63 µs | **8% faster** | | Attribute predicate (`//book[@id]`) | 5.91 µs | 15.99 µs | **2.7x faster** | | `count()` function | 1.09 µs | 1.67 µs | **1.5x faster** |
>
> — [github.com/jonwiggins/xmloxide/blob/d4f02f50de5348bba791e64ecb4d548…](https://github.com/jonwiggins/xmloxide/blob/d4f02f50de5348bba791e64ecb4d5480e23ab698/README.md)

> //! Head-to-head benchmark comparing xmloxide against libxml2.
>
> — [github.com/jonwiggins/xmloxide/blob/d4f02f50de5348bba791e64ecb4d548…](https://github.com/jonwiggins/xmloxide/blob/d4f02f50de5348bba791e64ecb4d5480e23ab698/benches/comparison_bench.rs)

</details>
