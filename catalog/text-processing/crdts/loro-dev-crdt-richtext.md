# crdt-richtext (Peritext + Fugue rich-text CRDT)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [CRDTs for collaborative text](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Experimental Rust rich-text CRDT (Peritext on Fugue) that applied a real editing trace 4.7x faster than automerge-wasm and 133x faster than ywasm in 2023; superseded by Loro.

| | |
|---|---|
| **Beats** | ywasm (yrs compiled to WebAssembly) and automerge-wasm, plus Yjs in JavaScript |
| **Claimed result** | N=6000, real-world editing dataset, crdt-richtext-wasm vs automerge-wasm vs yjs vs ywasm: apply 176 ms vs 821 ms vs 1,114 ms vs 23,419 ms; encode 8 ms vs 115 ms vs 12 ms vs 6 ms; parse 11 ms vs 620 ms vs 43 ms vs 40 ms; doc size 127,639 vs 129,093 vs 159,929 vs 159,929 bytes. Applying it 100 times: 15,324 ms vs 112,563 ms for yjs. loro-wasm: apply 141 ms |
| **Workload** | Applying a real-world collaborative editing trace (B4 from the crdt-benchmarks suite) to a text document, then encoding and parsing it; the B4x100 variant applies it 100 times |
| **Metric** | time (ms), document size (bytes) |
| **Hardware** | 2020 M1 MacBook Pro 13-inch |
| **OS** | macOS |
| **Measured** | 2023-05-11 |
| **Last commit** | 2024-12-30 |
| **Platforms** | Any Rust target; WebAssembly package for JavaScript |
| **Install** | cargo add crdt-richtext |
| **Links** | [repository](https://github.com/loro-dev/crdt-richtext) · [documentation](https://docs.rs/crdt-richtext) · [benchmark](https://github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e8bb12889013d/README.md) |

## Verdict

As published, the WebAssembly build applies the real-world editing trace in 176 ms against 821 ms for automerge-wasm, 1,114 ms for Yjs and 23,419 ms for ywasm, and parses its encoding far faster than automerge-wasm (11 ms vs 620 ms). But the run is from May 2023 against an older automerge-wasm, the crate was a never-stabilised prototype (0.1.1, marked not for production) whose ideas moved into Loro, and loro-wasm is already faster in the same table (141 ms).

**Why tier C:** First-party; the harness (zxch3n/fugue-bench) is public and the machine and date are stated, but no toolchain or build settings are given.

## Use it when

- Studying a compact Peritext plus Fugue implementation

## Skip it when

- Production use: the README says not to, and the code was folded into Loro, which is faster in the same table and maintained
- You need Yjs or Automerge interoperability

## How it is fast

Fugue's list algorithm stored in a generic B-tree (generic-btree) keyed by position, with columnar encoding (serde-columnar) for the document format.

## What it costs

- Prototype API that was never stabilised

## Problems with the evidence

- Benchmark from 2023-05-11 against an automerge-wasm older than Automerge 2.0's latest, as the README notes; yrs and Automerge have both been optimised since
- All libraries were measured as WebAssembly from JavaScript, not as native Rust
- The memory column was skipped for every WebAssembly build
- Maintainer-run benchmark of the authors' own CRDT

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> The benchmark was conducted on a 2020 M1 MacBook Pro 13-inch on 2023-05-11.
>
> — [github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e…](https://github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e8bb12889013d/README.md)

> | N=6000                                                           | crdt-richtext-wasm     | loro-wasm               | automerge-wasm      | tree-fugue                  | yjs                          | ywasm               |
>
> — [github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e…](https://github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e8bb12889013d/README.md)

> | [B4] Apply real-world editing dataset (time)                     | 176 +/- 10 ms          | 141 +/- 15 ms           | 821 +/- 7 ms        | 721 +/- 15 ms               | 1,114 +/- 33 ms              | 23,419 +/- 102 ms   |
>
> — [github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e…](https://github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e8bb12889013d/README.md)

> | [B4] Apply real-world editing dataset (encodeTime)               | 8 +/- 1 ms             | 8 +/- 1 ms              | 115 +/- 2 ms        | 12 +/- 0 ms                 | 12 +/- 1 ms                  | 6 +/- 1 ms          |
>
> — [github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e…](https://github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e8bb12889013d/README.md)

> | [B4] Apply real-world editing dataset (parseTime)                | 11 +/- 0 ms            | 2 +/- 0 ms              | 620 +/- 5 ms        | 8 +/- 0 ms                  | 43 +/- 3 ms                  | 40 +/- 3 ms         |
>
> — [github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e…](https://github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e8bb12889013d/README.md)

> | [B4] Apply real-world editing dataset (docSize)                  | 127,639 +/- 0 bytes    | 255,603 +/- 8 bytes     | 129,093 +/- 0 bytes | 167,873 +/- 0 bytes         | 159,929 +/- 0 bytes          | 159,929 +/- 0 bytes |
>
> — [github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e…](https://github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e8bb12889013d/README.md)

> | [B4x100] Apply real-world editing dataset 100 times (time)       | 15,324 +/- 3188 ms     | 12,436 +/- 444 ms       | skipped             | 91,902 +/- 863 ms           | 112,563 +/- 3861 ms          | skipped             |
>
> — [github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e…](https://github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e8bb12889013d/README.md)

> | [B4x100] Apply real-world editing dataset 100 times (parseTime)  | 1,252 +/- 14 ms        | 170 +/- 15 ms           | skipped             | 368 +/- 13 ms               | 1,335 +/- 238 ms             | skipped             |
>
> — [github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e…](https://github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e8bb12889013d/README.md)

> The benchmark for Automerge is based on `automerge-wasm`, which is not the latest version of Automerge 2.0.
>
> — [github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e…](https://github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e8bb12889013d/README.md)

> `crdt-richtext` and `fugue` are special-purpose CRDTs that tend to be faster and have a smaller encoding size.
>
> — [github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e…](https://github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e8bb12889013d/README.md)

> _The interface is not yet stable and is subject to changes. Do not use it in production._
>
> — [github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e…](https://github.com/loro-dev/crdt-richtext/blob/26f9425ef74d45937e00d6c8ec2e8bb12889013d/README.md)

</details>
