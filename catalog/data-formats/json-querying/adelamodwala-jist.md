# jist (JSON path lookup, against jq)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON querying (jq filters and JSONPath)](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust, with the C++ simdjson library compiled in through autocxx` · `GPL-3.0` · 🟡 stale

> CLI that pulls one value out of a huge JSON file by path with simdjson; about 17x faster than jq on a 3.3 GB lookup, but it is not a jq-language engine.

| | |
|---|---|
| **Beats** | jq (version not stated) |
| **Claimed result** | 3.3GB input, get last element: jist 2.05s vs jq 34.17s (about 17x, derived from page data), memory 4.5GB vs 18GB, throughput 1600MB/s vs 96MB/s. Streaming fallback for 28.9GB input: 1:30s at 321MB/s with 9.7MB of memory, where jq ran out of RAM |
| **Workload** | Look up one path ([N].bar.baz style, the last element) in a generated JSON array of small objects, 3.3 GB and 28.9 GB |
| **Metric** | wall time, peak memory, throughput (MB/s) |
| **Hardware** | Intel i7-12700H, 64GB DDR5@4800MT RAM |
| **Last commit** | 2025-02-15 |
| **Platforms** | Platforms with a C++ compiler for simdjson; tested on x86_64 |
| **Install** | cargo install --git https://github.com/adelamodwala/jist (the jist crate on crates.io is an unrelated project) |
| **Links** | [repository](https://github.com/adelamodwala/jist) · [benchmark](https://github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8d6ca2eb/README.md) |

## Verdict

The one comparison is a single lookup of the last array element in a generated 3.3 GB file: jist 2.05 s and 4.5 GB of memory against jq at 34.17 s and 18 GB, about 17x faster (derived from page data). jq builds the whole document as a tree before running any filter, while jist only locates one path with simdjson, so the result shows the cost of jq's full parse rather than a like-for-like query engine. No jq version, run count or other query shapes are published.

**Why tier C:** First-party single table with the machine stated and the data generator in the repository; no jq version, toolchain or repeat runs.

## Use it when

- You need one value or a schema summary from a multi-gigabyte JSON or NDJSON file
- The file does not fit in RAM for jq; the streaming mode uses about 10 MB

## Skip it when

- You need jq's filter language (map, select, reshaping); jist only does path lookup and schema summaries
- A crates.io install is required; the crates.io jist is a different project

## How it is fast

Inputs under 4.2 GB are parsed with simdjson (C++, via autocxx) and only the requested path is materialised; larger inputs fall back to a streaming character lexer (json-tools) that keeps memory around 10 MB. jq instead builds the entire document in memory before filtering.

## What it costs

- Builds C++ code, so it needs a C++ toolchain
- GPL-3.0 licence

## Problems with the evidence

- One query shape on one generated dataset
- jq version not stated; jq's own --stream mode was not compared
- Single-author project, last commit February 2025

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> | Time                           |   2.05s    | 34.17s  |
>
> — [github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8…](https://github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8d6ca2eb/README.md)

> | Memory                         |   4.5GB    | 18GB
>
> — [github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8…](https://github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8d6ca2eb/README.md)

> | Throughput                     | 1600MB/s
>
> — [github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8…](https://github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8d6ca2eb/README.md)

> | 96MB/s  |
>
> — [github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8…](https://github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8d6ca2eb/README.md)

> | 3.3GB input (get last element) |    jist    |   jq    |
>
> — [github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8…](https://github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8d6ca2eb/README.md)

> | 28.9GB input (get last element) |   jist    | jq (not enough ram) |
>
> — [github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8…](https://github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8d6ca2eb/README.md)

> | Time                            |  1:30s
>
> — [github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8…](https://github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8d6ca2eb/README.md)

> | Memory                          |  9.7MB
>
> — [github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8…](https://github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8d6ca2eb/README.md)

> | Throughput                      | 321MB/s
>
> — [github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8…](https://github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8d6ca2eb/README.md)

> _(Test machine: Intel i7-12700H, 64GB DDR5@4800MT RAM)_
>
> — [github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8…](https://github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8d6ca2eb/README.md)

> `jist` uses the state-of-the art [simdjson](https://github.com/simdjson/simdjson) library for parsing JSON input / files smaller than 4.2GB in size.
>
> — [github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8…](https://github.com/adelamodwala/jist/blob/125c27a454235d9771f0335f91e6214c8d6ca2eb/README.md)

</details>
