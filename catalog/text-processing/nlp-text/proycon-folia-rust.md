# folia (FoLiA linguistic annotation XML library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Language detection, tokenization, spelling and hyphenation](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0+` · 🔴 abandoned

> Rust FoLiA XML library reporting 4x to 7x faster parsing, querying and serialising than the C++ libfolia, partly because it validates much less.

| | |
|---|---|
| **Beats** | The reference FoLiA libraries: FoLiApy 2.2.1 (Python) and libfolia 2.3 (C++) |
| **Claimed result** | Parse ~100MB document into a DOM: foliapy v2.2.1 60.9 s / 2083 MB, libfolia v2.3 14.7 s / 2656 MB (peak 2681 MB), folia-rust v0.0.1 2.6 s / 531 MB (peak 622 MB); select and iterate all words: 1.46 s, 0.84 s, 0.122 s; serialisation: 77.7 s, 5.06s, 1.14s. About 5.7x, 6.9x and 4.4x faster than libfolia (derived from page data) |
| **Workload** | Parse a ~100 MB FoLiA XML document (bosb002gide03_01.nederlab.folia.xml) into memory, iterate all words, and serialise it without writing to disk |
| **Metric** | CPU time and memory |
| **Hardware** | Intel Core i7-4770K @ 3.50GHz |
| **OS** | Linux 5.3 |
| **Measured** | 2019 |
| **Last commit** | 2022-09-13 |
| **Platforms** | Any Rust target |
| **Install** | cargo add folia |
| **Links** | [repository](https://github.com/proycon/folia-rust) · [documentation](https://docs.rs/folia) · [benchmark](https://github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b6559913e8d/README.md) |

## Verdict

On a roughly 100 MB FoLiA document folia-rust v0.0.1 parsed into a DOM in 2.6 s against libfolia's 14.7 s (about 5.7x) and FoLiApy's 60.9 s, used 531 MB against 2656 MB, iterated all words in 0.122 s against 0.84 s, and serialised in 1.14s against 5.06s (derived from page data). The README notes that folia-rust does only minimal validation while the other two run full shallow validation including text-consistency checks, so the parse comparison mixes in work the Rust library skips. The library was also far less complete than the others and has been untouched since 2022.

**Why tier C:** First-party tables with library versions, CPU and kernel stated; no benchmark scripts, Rust version or repeat counts are published.

## Use it when

- Bulk read-only processing of large FoLiA corpora where the input is already known to be valid

## Skip it when

- You need full FoLiA validation or broad feature coverage; the README points to a FoLiA validator and says it does not yet guarantee valid output
- You need a maintained library

## How it is fast

It parses with quick-xml into a flat arena of elements addressed by integer keys instead of a pointer tree of objects, which cuts allocation and memory, and it skips most of the validation the reference libraries perform on load.

## What it costs

- Less validation and fewer FoLiA features than the reference libraries
- GPL-3.0 license

## Problems with the evidence

- folia-rust does minimal validation while FoLiApy and libfolia do full shallow validation with text-consistency checks
- One document, one run each, no scripts published
- Measured with folia-rust v0.0.1 in 2019

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> we ran some limited benchmarks against the other more mature and more feature complete FoLiA libraries: [FoliaPy](https://github.com/proycon/foliapy), written in Python, and [libfolia](https://github.com/LanguageMachines/libfolia), written in C++.
>
> — [github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b65…](https://github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b6559913e8d/README.md)

> Tested on a Intel(R) Core(TM) i7-4770K CPU @ 3.50GHz, Linux 5.3
>
> — [github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b65…](https://github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b6559913e8d/README.md)

> **Note:** The folia-rust implementation does only a minimal validation whereas the others do a a complete shallow validation on parsing, including also a text consistency validation.
>
> — [github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b65…](https://github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b6559913e8d/README.md)

> | foliapy v2.2.1 | 60.9 s | 2083 MB |  - | | libfolia v2.3 | 14.7 s | 2656 MB | 2681 MB | | folia-rust v0.0.1 | 2.6 s | 531 MB | 622 MB |
>
> — [github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b65…](https://github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b6559913e8d/README.md)

> | foliapy v2.2.1 | 1.46 s | - |  - | | libfolia v2.3 | 0.84 s | - | - | | folia-rust v0.0.1 | 0.122 s | - | - |
>
> — [github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b65…](https://github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b6559913e8d/README.md)

> | foliapy v2.2.1 | 77.7 s | - |  - | | libfolia v2.3 | 5.06s | - | - | | folia-rust v0.0.1 | 1.14s | - | - |
>
> — [github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b65…](https://github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b6559913e8d/README.md)

> ### Benchmarks on a +-100MB FoLiA document
>
> — [github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b65…](https://github.com/proycon/folia-rust/blob/f7c125a93978c5ea700b97b6dab45b6559913e8d/README.md)

</details>
