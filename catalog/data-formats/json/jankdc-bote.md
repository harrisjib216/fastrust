# bote (Rust-backed streaming JSON reader for Node.js)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (Node native addon) with a TypeScript API` · `MIT` · 🟢 active

> A Node.js library with a Rust core that reads selected paths out of very large JSON files without loading them, about 1.9x faster than JSON.parse with a fifteenth of the memory on a 181 MB file.

| | |
|---|---|
| **Beats** | JSON.parse in Node.js on the whole file, and the streaming JSON libraries JSONStream, @streamparser/json, oboe.js and stream-json |
| **Claimed result** | 181 MB citylots GeoJSON, tally features[].properties.STREET, Apple M1 Pro, Node v26, 100 runs: bote v0.9 0.447 s / 34.1 MB peak; JSON.parse 0.828 s / 508.9 MB; @discoveryjs/json-ext 1.303 s / 397.4 MB; JSONStream 4.448 s / 62.2 MB; @streamparser/json 4.935 s / 60.1 MB; oboe.js 8.041 s / 97.0 MB; stream-json 12.323 s / 149.0 MB |
| **Workload** | Open a 181 MB GeoJSON file (San Francisco city lots), iterate the features array selecting properties.STREET, and count streets; each library does the same job in its own idiom. |
| **Metric** | time and peak memory footprint |
| **Hardware** | Apple M1 Pro (2021) |
| **OS** | macOS |
| **Toolchain** | Node v26; Rust native addon with lto = true; rustc not stated |
| **Last commit** | 2026-06-20 |
| **Platforms** | Node.js 22.18 and later (ESM) on macOS (arm64, x86_64), Linux x64 (glibc) and Windows x64 |
| **Install** | npm install @botejs/core |
| **Links** | [repository](https://github.com/jankdc/bote) · [benchmark](https://github.com/jankdc/bote/blob/88f0c1d58203e752637eea74b8908cec38f3ce37/README.md) |

## Verdict

Pulling one field out of every feature of a 181 MB GeoJSON file took 0.447 s with 34.1 MB peak footprint against 0.828 s and 508.9 MB for JSON.parse, and it was 10-28x faster than the JavaScript streaming parsers that also keep memory low; the advantage is specific to reading a selected path from a large document.

**Why tier C:** First-party; a bench package and a separate comparison repository are published and the README states the machine, Node version and run count, but no compiler or build details, and only one file and query were reported.

## Use it when

- Extracting a few fields from JSON files of tens or hundreds of megabytes in Node
- Memory-limited environments (serverless functions, containers) that would run out of memory with JSON.parse

## Skip it when

- Small JSON documents, where JSON.parse is simpler and the async streaming adds latency
- You need the whole document as JavaScript objects anyway

## How it is fast

The Rust core scans the JSON bytes and navigates to the requested path without building objects for what it skips, keeping an index of positions (cached for seekable sources); only the selected values become JavaScript objects, delivered in bounded batches through an async iterator.

## What it costs

- An async API and a native addon instead of a synchronous built-in
- Random access needs a seekable source or a buffering rewind mode that holds the stream in memory

## Problems with the evidence

- One file and one query; JSON.parse builds the entire object graph while bote materializes only the selected field
- First-party numbers on one Apple M1 Pro

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-08</summary>

> // 181 MB GeoJSON:
>
> — [github.com/jankdc/bote/blob/88f0c1d58203e752637eea74b8908cec38f3ce3…](https://github.com/jankdc/bote/blob/88f0c1d58203e752637eea74b8908cec38f3ce37/README.md)

> Here's a run of snippet above (Apple M1 Pro 2021, default settings, RUNS=100, Node v26):
>
> — [github.com/jankdc/bote/blob/88f0c1d58203e752637eea74b8908cec38f3ce3…](https://github.com/jankdc/bote/blob/88f0c1d58203e752637eea74b8908cec38f3ce37/README.md)

> | bote v0.9                     | 0.447 ± 0.002 s  | 34.1 ± 1.9               | | JSON.parse                    | 0.828 ± 0.023 s  | 508.9 ± 2.4              | | @discoveryjs/json-ext: v1.1.0 | 1.303 ± 0.012 s  | 397.4 ± 2.7              | | JSONStream: v1.3              | 4.448 ± 0.055 s  | 62.2 ± 0.7               | | @streamparser/json: v0.0.22   | 4.935 ± 0.021 s  | 60.1 ± 6.4               | …
>
> — [github.com/jankdc/bote/blob/88f0c1d58203e752637eea74b8908cec38f3ce3…](https://github.com/jankdc/bote/blob/88f0c1d58203e752637eea74b8908cec38f3ce37/README.md)

> lto = true
>
> — [github.com/jankdc/bote/blob/88f0c1d58203e752637eea74b8908cec38f3ce3…](https://github.com/jankdc/bote/blob/88f0c1d58203e752637eea74b8908cec38f3ce37/Cargo.toml)

</details>
