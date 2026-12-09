# PolyXML (XSD-to-code compiler with a Rust quick-xml streaming core; Python bindings via PyO3, plus Java, C#, C++, Go and TypeScript targets)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (quick-xml, lexical-core) with generated PyO3 bindings` · `MIT` · 🟢 active

> Generated Rust-backed XML data binding for Python that is 10x faster than xsdata at reading a 10,000-item catalog but about 2x slower than ElementTree or lxml parsing the same document.

| | |
|---|---|
| **Beats** | xsdata, the pure-Python XSD data-binding library; also the stdlib xml.etree.ElementTree, lxml and lxml.objectify |
| **Claimed result** | benchmarks/python/results.md, Catalog Batch 10,000 items (724.1 KB), median: deserialize PolyXML 24.03 ms (10.0x vs xsdata), xsdata 241.89 ms, ElementTree 13.59 ms, lxml 11.76 ms, lxml.objectify 11.82 ms; serialize PolyXML 12.21 ms (23.5x), xsdata 298.78 ms, lxml.objectify 4.09 ms. Sensor micro (~100B) deserialize PolyXML 3.2 μs vs xsdata 44.5 μs (13.9x), lxml 3.3 μs. |
| **Workload** | Deserialize XML into typed Python dataclasses (or untyped trees for DOM libraries) and serialize back, for a ~100 B sensor packet, a nested 10-item order and 1,000- and 10,000-item catalogs. |
| **Metric** | median latency per document |
| **Toolchain** | Rust + PyO3 (abi3-py312); Python 3.12+ |
| **Measured** | 2026 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Linux and macOS CLI; generated Python, Java, C#, C++, Go, TypeScript/Wasm code |
| **Install** | cargo install polyxml-cli (or brew; npm package polyxml) |
| **Links** | [repository](https://github.com/nth-bailey/polyxml) · [benchmark](https://github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eeed00b7d2a/benchmarks/python/results.md) |

## Verdict

The headline holds against the slowest comparator: typed dataclass binding of a 10,000-item catalog deserializes in 24.03 ms against xsdata's 241.89 ms (10.0x) and serializes in 12.21 ms against 298.78 ms (23.5x). But the same results table shows Python's own ElementTree parsing that document in 13.59 ms and lxml in 11.76 ms, about 1.8x and 2x faster than PolyXML, and lxml.objectify serializing in 4.09 ms, about 3x faster (derived from page data). Those produce untyped trees rather than validated dataclasses, so PolyXML is a big win over typed binding libraries, not over the default XML parsers.

**Why tier C:** First-party committed results with a public harness and raw JSON; no hardware, OS or Python version recorded with the results.

## Use it when

- You already bind XML to typed Python dataclasses or Pydantic models with xsdata or pydantic-xml
- You need schema-generated models across several languages from one XSD

## Skip it when

- You only need to parse or query XML: ElementTree and lxml are faster
- Serialization speed matters most: lxml.objectify writes about 3x faster

## How it is fast

Parses with a streaming quick-xml/lexical-core engine in Rust that writes straight into typed dataclasses generated from the XSD, instead of xsdata's pure-Python tree walk and reflection-based binding.

## What it costs

- Requires a code-generation step from XSD and a compiled extension per schema

## Problems with the evidence

- No hardware or Python version stated with the results
- The DOM parsers do less work (no typed binding), so they are not like-for-like

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | Catalog Batch (10,000 items, 724.1 KB) | **PolyXML** | Typed Dataclass | Deserialize | 23.69 ms | 24.03 ms | 29.8 MB/s | 2072.6 KiB | 10.0x | | Catalog Batch (10,000 items, 724.1 KB) | **ElementTree** | Untyped DOM | Deserialize | 13.34 ms | 13.59 ms | 53.0 MB/s | 7116.1 KiB | 17.8x |
>
> — [github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eee…](https://github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eeed00b7d2a/benchmarks/python/results.md)

> | Catalog Batch (10,000 items, 724.1 KB) | **lxml** | Untyped DOM | Deserialize | 11.58 ms | 11.76 ms | 61.1 MB/s | 0.1 KiB | 20.5x | | Catalog Batch (10,000 items, 724.1 KB) | **lxml.objectify** | C Dynamic Object | Deserialize | 11.60 ms | 11.82 ms | 61.0 MB/s | 0.2 KiB | 20.4x |
>
> — [github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eee…](https://github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eeed00b7d2a/benchmarks/python/results.md)

> | Catalog Batch (10,000 items, 724.1 KB) | **xsdata** | Typed Dataclass | Deserialize | 237.12 ms | 241.89 ms | 3.0 MB/s | 3254.9 KiB | 1.0x | | Catalog Batch (10,000 items, 724.1 KB) | **PolyXML** | Typed Dataclass | Serialize | 12.09 ms | 12.21 ms | 58.1 MB/s | 719.5 KiB | 23.5x | | Catalog Batch (10,000 items, 724.1 KB) | **lxml.objectify** | C Dynamic Object | Serialize | 4.05 ms | 4.09 ms | 1…
>
> — [github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eee…](https://github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eeed00b7d2a/benchmarks/python/results.md)

> | Catalog Batch (10,000 items, 724.1 KB) | **xsdata** | Typed Dataclass | Serialize | 283.91 ms | 298.78 ms | 2.5 MB/s | 1634.2 KiB | 1.0x |
>
> — [github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eee…](https://github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eeed00b7d2a/benchmarks/python/results.md)

> | Sensor Micro (~100B) | **PolyXML** | Typed Dataclass | Deserialize | 3.1 μs | 3.2 μs | 28.7 MB/s | 0.9 KiB | 13.9x |
>
> — [github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eee…](https://github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eeed00b7d2a/benchmarks/python/results.md)

> | Sensor Micro (~100B) | **lxml** | Untyped DOM | Deserialize | 3.2 μs | 3.3 μs | 27.6 MB/s | 0.1 KiB | 13.4x |
>
> — [github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eee…](https://github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eeed00b7d2a/benchmarks/python/results.md)

> | Sensor Micro (~100B) | **xsdata** | Typed Dataclass | Deserialize | 43.5 μs | 44.5 μs | 2.1 MB/s | 5.8 KiB | 1.0x |
>
> — [github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eee…](https://github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eeed00b7d2a/benchmarks/python/results.md)

> 10.0x faster read / 23.5x faster write than `xsdata` via Rust + PyO3 (`abi3-py312`)
>
> — [github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eee…](https://github.com/nth-bailey/polyxml/blob/d52969155279932e650a9b04f63d2eeed00b7d2a/README.md)

</details>
