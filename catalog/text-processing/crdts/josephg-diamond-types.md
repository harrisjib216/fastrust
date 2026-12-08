# diamond-types (Eg-walker text CRDT)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [CRDTs for collaborative text](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `ISC` · 🟢 active

> Plain-text CRDT built on Eg-walker; replayed a real editing trace 2.6x faster than Automerge 2 and 19x faster than yrs through WASM, far from its 5000x headline.

| | |
|---|---|
| **Beats** | Automerge (the JavaScript 1.0.0-preview2 in the 5000x claim; automerge-wasm 0.9.0 and @automerge/automerge 2.1.10 in the independent run) and Yjs/yrs (ywasm 0.9.3) |
| **Claimed result** | Author's blog: the automerge-paper trace (260k edits) in 56 milliseconds native and 0.19s through WASM, against 291s for automerge (v1.0.0-preview2) and 0.97s for Yjs (v13.5.5), "over 5000x faster". Independent run through WASM: B4 trace 1,513 ms vs 3,859 ms for automerge-wasm 0.9.0 (2.6x), 14,326 ms for automerge 2.1.10 (9.5x), 28,675 ms for ywasm 0.9.3 (19x) and 5,714 ms for Yjs; B4x100 160,316 ms vs 2,829,633 ms for ywasm (18x); B1.3 prepend 40 ms vs 23 ms for ywasm (ratios derived from page data) |
| **Workload** | Replaying Martin Kleppmann's automerge-paper trace (182,315 single-character inserts and 77,463 deletes; B4) once and 100 times over (B4x100), with every edit applied and its update emitted individually, plus N = 6000 append, prepend, random-insert and two-client concurrent-insert text tests (dmonad/crdt-benchmarks, Node). |
| **Metric** | time |
| **Hardware** | Independent run: Intel Core i5-8400 @ 2.80GHz x 6; author's blog: AMD Ryzen 5800X |
| **Toolchain** | Independent run: WASM packages under Node 20.5.0; author's blog: rust 1.52 and Node.js v16.1 |
| **Measured** | 2024-02 |
| **Last commit** | 2026-09-02 |
| **Platforms** | Any Rust target; WASM packages for Node and browsers on npm |
| **Install** | cargo add diamond-types (1.0.0 from 2022; the README says to expect current code from git) |
| **Links** | [repository](https://github.com/josephg/diamond-types) · [documentation](https://docs.rs/diamond-types) · [benchmark](https://github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6be47503acb4d4/benchmarks/results.json) |

## Verdict

The "5000x faster" headline compares native diamond-types (56 ms) with Automerge's old JavaScript implementation (291 s); Automerge 2 has since moved to a Rust core. In the Yjs author's 2024 run through WASM, diamond-types replays the same trace in 1,513 ms against 3,859 ms for automerge-wasm (2.6x) and 28,675 ms for ywasm (19x), and it is fastest in every text test there except prepending, where ywasm wins.

**Why tier B:** Independent benchmark (dmonad/crdt-benchmarks) with public code and the CPU and Node version stated, but it measures the WASM builds from Node rather than native Rust, and its author maintains the competing Yjs.

## Use it when

- Collaborative or offline-first plain-text editing where documents are long and mostly edited sequentially
- Load time and steady-state memory matter more than the cost of merging long concurrent branches

## Skip it when

- You need maps, lists or rich text in the same document: this version supports plain text only
- You want a stable crates.io release: 1.0.0 is from August 2022 and the README calls it quite out of date in API and performance
- You rely on the Yjs/yrs or Automerge ecosystems of editor bindings, providers and storage adapters

## How it is fast

Eg-walker stores the editing history as a run-length-encoded graph of index-based operations instead of a permanent per-character CRDT structure. Sequential stretches of history are applied directly; CRDT state (B-trees of runs, not per-character objects) is built only to merge concurrent branches and is discarded at the next point where all branches have joined, so steady-state memory and load time stay close to those of the plain text.

## What it costs

- Merging long-running concurrent branches replays history; the paper reports a poor traversal order can make a highly concurrent trace up to 8x slower
- Current code needs a git dependency and rust-version 1.96
- Plain text only

## Problems with the evidence

- The 5000x compares native Rust with the 2021 JavaScript Automerge; Automerge's own 2.0 announcement reports 661 ms for 2.0.2-unstable on the same trace (Ryzen 9 7900X), against 0.19s for diamond-types through WASM on the blog's Ryzen 5800X
- The independent run measures WASM builds called from Node, where per-edit boundary crossings weigh heavily; no independent native-Rust comparison is published
- The independent run is by the author of Yjs, and its ywasm 0.9.3 predates yrs 0.28 by several releases
- The Eg-walker paper (first-party, EuroSys 2025, Ryzen 7950X, rustc 1.78 with target-cpu=native) compares against Automerge 0.5.9 in Rust and Yjs in JavaScript with results in charts only, and leaves out Yrs because it was slower than Yjs
- diamond-types appears only in the raw results.json of the independent run, not in its README table

## Evidence

<details>
<summary>23 quotes from the sources, checked 2026-12-08</summary>

> I have a new implementation that can process the same editing trace in 56 milliseconds. Thats 0.056 seconds, which is over 5000x faster.
>
> — [josephg.com/blog/crdts-go-brrr/](https://josephg.com/blog/crdts-go-brrr/)

> we can process all 260k edits in this editing trace in just 56 milliseconds
>
> — [josephg.com/blog/crdts-go-brrr/](https://josephg.com/blog/crdts-go-brrr/)

> All the benchmarks here are done on my chonky ryzen 5800x workstation, with Nodejs v16.1 and rust 1.52 when that becomes appropriate.
>
> — [josephg.com/blog/crdts-go-brrr/](https://josephg.com/blog/crdts-go-brrr/)

> automerge (v1.0.0-preview2) 291s 880 MB
>
> — [josephg.com/blog/crdts-go-brrr/](https://josephg.com/blog/crdts-go-brrr/)

> Yjs (v13.5.5) 0.97s 3.3 MB
>
> — [josephg.com/blog/crdts-go-brrr/](https://josephg.com/blog/crdts-go-brrr/)

> Diamond (wasm via nodejs) 0.19s
>
> — [josephg.com/blog/crdts-go-brrr/](https://josephg.com/blog/crdts-go-brrr/)

> Diamond (native) 0.056s 1.1 MB
>
> — [josephg.com/blog/crdts-go-brrr/](https://josephg.com/blog/crdts-go-brrr/)

> The benchmarks were performed on a desktop computer "Intel® Core™ i5-8400 CPU @ 2.80GHz × 6" and Node 20.5.0.
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> * 182,315 single-character insertion operations *  77,463 single-character deletion operations
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> "Version": { "yjs": "13.6.11", "ywasm": "0.9.3", "automerge-wasm": "0.9.0", "automerge": "2.1.10", "loro": "0.10.1", "diamond-types": "1.0.2" }
>
> — [github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6b…](https://github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6be47503acb4d4/benchmarks/results.json)

> "[B4] Apply real-world editing dataset (time)": { "yjs": "5714 ms", "ywasm": "28675 ms", "automerge-wasm": "3859 ms", "automerge": "14326 ms", "loro": "3089 ms", "diamond-types": "1513 ms" }
>
> — [github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6b…](https://github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6be47503acb4d4/benchmarks/results.json)

> "[B4x100] Apply real-world editing dataset 100 times (time)": { "yjs": "608908 ms", "ywasm": "2829633 ms", "loro": "309689 ms", "diamond-types": "160316 ms" }
>
> — [github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6b…](https://github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6be47503acb4d4/benchmarks/results.json)

> "[B1.3] Prepend N characters (time)": { "yjs": "119 ms", "ywasm": "23 ms", "automerge-wasm": "87 ms", "automerge": "307 ms", "loro": "81 ms", "diamond-types": "40 ms" }
>
> — [github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6b…](https://github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6be47503acb4d4/benchmarks/results.json)

> "[B2.2] Concurrently insert N characters at random positions (time)": { "yjs": "65 ms", "ywasm": "365 ms", "automerge-wasm": "458 ms", "automerge": "287 ms", "loro": "83 ms", "diamond-types": "27 ms" }
>
> — [github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6b…](https://github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6be47503acb4d4/benchmarks/results.json)

> Automerge 2.0.2-unstable 661
>
> — [automerge.org/blog/automerge-2/](https://automerge.org/blog/automerge-2/)

> These numbers were produced on Ryzen 9 7900X.
>
> — [automerge.org/blog/automerge-2/](https://automerge.org/blog/automerge-2/)

> At the time of our experiments it performed worse than Yjs, so we omitted it from our results.
>
> — [arxiv.org/html/2409.14252](https://arxiv.org/html/2409.14252)

> We compiled Rust code with rustc v1.78.0 in release mode with
>
> — [arxiv.org/html/2409.14252](https://arxiv.org/html/2409.14252)

> Both are significantly faster than the state-of-the-art Yjs and Automerge CRDT libraries; this is due to implementation differences and not fundamental algorithmic reasons.
>
> — [arxiv.org/html/2409.14252](https://arxiv.org/html/2409.14252)

> A poorly chosen traversal order can make this trace as much as 8
>
> — [arxiv.org/html/2409.14252](https://arxiv.org/html/2409.14252)

> This version of diamond types only supports plain text editing.
>
> — [github.com/josephg/diamond-types/blob/89ae3a0ab8d941a2885e6ec89d094…](https://github.com/josephg/diamond-types/blob/89ae3a0ab8d941a2885e6ec89d094bc9ce9d2922/README.md)

> Note the package published to cargo is quite out of date, both in terms of API and performance.
>
> — [github.com/josephg/diamond-types/blob/89ae3a0ab8d941a2885e6ec89d094…](https://github.com/josephg/diamond-types/blob/89ae3a0ab8d941a2885e6ec89d094bc9ce9d2922/README.md)

> rust-version = "1.96.0"
>
> — [github.com/josephg/diamond-types/blob/89ae3a0ab8d941a2885e6ec89d094…](https://github.com/josephg/diamond-types/blob/89ae3a0ab8d941a2885e6ec89d094bc9ce9d2922/Cargo.toml)

</details>
