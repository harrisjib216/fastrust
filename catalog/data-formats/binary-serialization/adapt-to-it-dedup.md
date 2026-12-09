# deDUP (dedup-format: structure-aware JSON compression format in Rust, with Node, Python, C and Wasm bindings)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A self-contained JSON compression format that is smaller than JSON+gzip and JSON+zstd on all 14 simdjson corpus files and decodes faster than both, at about 1.9x zstd-3's encode time.

| | |
|---|---|
| **Beats** | Compact JSON via serde_json, compressed with gzip (level 6) or zstd (level 3); MessagePack (rmp-serde); zstd-19 and Brotli-11 as stronger settings |
| **Claimed result** | README, whole corpus (size, encode ms, decode ms): JSON 100.0%, 22.5, 70.5; deDUP L4 22.1%, 170.6, 51.2; MessagePack 85.9%, 10.0, 55.7; JSON+gzip 32.2%, 455.4, 139.1; JSON+zstd 28.7%, 89.7, 91.1; JSON+zstd-19 23.4%, 6456, 94.6; JSON+brotli-11 21.8%, 21298, 133.2. Decode about 1.4× faster than JSON parsing; encode about 2.7× faster than JSON+gzip and about 1.9× slower than JSON+zstd. |
| **Workload** | Encode and decode each of the 14 simdjson-data JSON documents (18.9 MB total; twitter, canada, citm_catalog, etc.), decode including parsing into an in-memory tree; median of 5 runs. |
| **Metric** | size relative to compact JSON; encode and decode time summed over the corpus, ms |
| **Hardware** | Apple M1 Pro |
| **OS** | macOS |
| **Toolchain** | Rust release build (version not stated) |
| **Measured** | 2026-12 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Rust crate; Node.js, Python, C and WebAssembly bindings |
| **Install** | cargo add dedup-format; npm install dedup-format |
| **Links** | [repository](https://github.com/adapt-to-it/dedup) · [benchmark](https://github.com/adapt-to-it/dedup/blob/cf6c1ea34fbc10389dd92dbc44379b38bd4dd3e3/README.md) |

## Verdict

On the 14-document simdjson-data corpus on an Apple M1 Pro, deDUP L4 output is 22.1% of compact JSON against 32.2% for JSON+gzip and 28.7% for JSON+zstd, and it is smaller and decodes faster than both on every document. In aggregate decoding (51.2 ms) is about 1.4x faster than parsing plain JSON and 9% faster than MessagePack, and encoding is 2.7x faster than JSON+gzip. The README states the costs too: encoding is about 1.9x slower than JSON+zstd at level 3, Brotli-11 is slightly smaller in aggregate (at more than 100x the encode time), and on single small records the byte compressors win.

**Why tier A:** Public corpus, reproduction commands and per-document result tables with hardware (Apple M1 Pro) stated; first-party and rustc version not given.

## Use it when

- You ship or store arrays of similar JSON objects (API payloads, event streams, exports) and want smaller bytes and faster decode than JSON+gzip or JSON+zstd
- You need messages that decode without an external dictionary or schema

## Skip it when

- Encode speed is the priority: zstd level 3 on JSON encodes about 1.9x faster
- Messages are single small records: trained zstd dictionaries compress them better
- You need interoperability with standard tools that only read gzip or zstd

## How it is fast

Removes redundancy at the data-model level: keys, object shapes, repeated values and frequent substrings go into a per-message legend referenced by small indexes, then level 4 routes values into typed columns (delta-coded integers, etc.) compressed with LZ77-style matching and canonical Huffman, so decoding skips both a byte decompressor pass and JSON text parsing.

## What it costs

- A new wire format that every reader must support
- Encoding costs more CPU than plain JSON or MessagePack

## Problems with the evidence

- First-party benchmark on one machine; new format (0.1.0)
- Brotli-11 is slightly smaller in aggregate, at more than 100x the encoding time

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> [simdjson-data](https://github.com/simdjson/simdjson-data) corpus (18.9 MB in total), Apple M1 Pro, Rust release build. Baselines: compact JSON with `serde_json`, JSON+gzip (level 6), JSON+zstd (level 3), MessagePack (`rmp-serde`); and, as stronger settings, zstd level 19 and Brotli quality 11 on JSON, and zstd on MessagePack. Times are the median of 5 runs and include parsing into an in-memory tr…
>
> — [github.com/adapt-to-it/dedup/blob/cf6c1ea34fbc10389dd92dbc44379b38b…](https://github.com/adapt-to-it/dedup/blob/cf6c1ea34fbc10389dd92dbc44379b38bd4dd3e3/README.md)

> | JSON | 100.0% | 22.5 | 70.5 | | deDUP L4 | 22.1% | 170.6 | 51.2 | | MessagePack | 85.9% | 10.0 | 55.7 | | JSON+gzip | 32.2% | 455.4 | 139.1 | | JSON+zstd | 28.7% | 89.7 | 91.1 | | JSON+zstd-19 | 23.4% | 6456 | 94.6 | | JSON+brotli-11 | 21.8% | 21298 | 133.2 |
>
> — [github.com/adapt-to-it/dedup/blob/cf6c1ea34fbc10389dd92dbc44379b38b…](https://github.com/adapt-to-it/dedup/blob/cf6c1ea34fbc10389dd92dbc44379b38bd4dd3e3/README.md)

> Decoding deDUP L4 is about 1.4× faster than parsing uncompressed JSON and about 9% faster than MessagePack in aggregate (faster on 9 of the 14 documents), while transferring less than a quarter of the bytes. Encoding is about 2.7× faster than JSON+gzip and about 1.9× slower than JSON+zstd at level 3.
>
> — [github.com/adapt-to-it/dedup/blob/cf6c1ea34fbc10389dd92dbc44379b38b…](https://github.com/adapt-to-it/dedup/blob/cf6c1ea34fbc10389dd92dbc44379b38bd4dd3e3/README.md)

> it is smaller than JSON+gzip and JSON+zstd on all 14 files, and decodes faster than both pipelines on all 14.
>
> — [github.com/adapt-to-it/dedup/blob/cf6c1ea34fbc10389dd92dbc44379b38b…](https://github.com/adapt-to-it/dedup/blob/cf6c1ea34fbc10389dd92dbc44379b38bd4dd3e3/README.md)

> on messages of a single small record they are smaller than deDUP
>
> — [github.com/adapt-to-it/dedup/blob/cf6c1ea34fbc10389dd92dbc44379b38b…](https://github.com/adapt-to-it/dedup/blob/cf6c1ea34fbc10389dd92dbc44379b38bd4dd3e3/README.md)

</details>
