# Loro (CRDT library)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [CRDTs for collaborative text](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> CRDT library for text, lists, maps and trees that replayed a real editing trace 9.3x faster than yrs and 1.25x faster than Automerge 2 through WASM, but lost some tests.

| | |
|---|---|
| **Beats** | yrs through ywasm 0.9.3, and Automerge 2 (automerge-wasm 0.9.0 and @automerge/automerge 2.1.10) |
| **Claimed result** | Independent run (loro 0.10.1, ywasm 0.9.3, automerge-wasm 0.9.0, automerge 2.1.10): B4 real-world trace 3,089 ms vs 28,675 ms for ywasm (9.3x), 3,859 ms for automerge-wasm (1.25x) and 14,326 ms for automerge (4.6x); B2.4 concurrent insert and delete 208 ms vs 2,786 ms for ywasm; B1.3 prepend 81 ms vs 23 ms for ywasm; B3.4 concurrent array inserts 227 ms vs 29 ms for automerge-wasm; B4 docSize 258,228 bytes vs 159,929 (ywasm) and 129,116 (automerge). Loro author's rerun with 1.0.0-beta.2: B4 2,271 ms vs 17,556 ms for ywasm and 2,775 ms for automerge-wasm (ratios derived from page data) |
| **Workload** | dmonad/crdt-benchmarks in Node: N = 6000 single-client text and array edits (B1), two clients editing concurrently (B2), 20√N clients (B3), and a replay of the 259,778-operation automerge-paper trace (B4), with every operation applied as its own transaction and its update emitted. |
| **Metric** | time; document size |
| **Hardware** | Intel Core i5-8400 @ 2.80GHz x 6 (independent run); MacBook Pro M1 2020 (Loro author's rerun) |
| **Toolchain** | WASM builds under Node 20.5.0 |
| **Measured** | 2024-02 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Any Rust target; also usable from JavaScript (via WASM) and Swift |
| **Install** | cargo add loro |
| **Links** | [repository](https://github.com/loro-dev/loro) · [documentation](https://docs.rs/loro) · [benchmark](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md) |

## Verdict

In the Yjs author's 2024 run through WASM, Loro 0.10.1 replayed the real-world trace 9.3x faster than ywasm and 1.25x faster than automerge-wasm, and beat both on random and concurrent text inserts. It was slower on other tests (ywasm 3.5x faster at prepending, automerge-wasm 7.8x faster at concurrent array inserts) and produced the largest documents. Loro's own rerun of 1.0 beta shows the same pattern.

**Why tier B:** Independent benchmark (dmonad/crdt-benchmarks) with public code and the CPU and Node version stated, but it measures WASM builds from Node rather than native Rust, and its author maintains Yjs.

## Use it when

- Collaborative documents mixing text, lists, maps and movable trees that keep their full editing history
- Replaying or importing long editing histories, and loading saved documents quickly from snapshots

## Skip it when

- Workloads dominated by prepends or appends of small values, where ywasm was 2.8x to 3.5x faster
- Storage and bandwidth matter most: Loro's B4 document was 258,228 bytes against 129,116 for Automerge, and its per-edit updates were about 4x Yjs's
- You need the Yjs ecosystem's editor bindings and network providers

## How it is fast

Text uses the Fugue algorithm with the Eg-walker approach adapted from diamond-types, so CRDT metadata is computed when merging concurrent edits rather than kept for every character, and history is stored in an Automerge-style columnar encoding. A snapshot carries the in-memory document state as well as the operations, so loading skips the replay: B4 parseTime was 13 ms against 1,805 ms for Automerge.

## What it costs

- Larger WASM bundle: 1,052,250 bytes against 677,667 for ywasm
- Larger documents and updates than Yjs and Automerge, and slower encoding (77 ms vs 3 ms for ywasm on B4)
- Snapshots that make loading fast must be written periodically, which costs encode time

## Problems with the evidence

- Measured through WASM from Node, where per-operation boundary crossings weigh heavily; no independent native-Rust comparison with yrs or Automerge is published
- Old versions: Loro 0.10.1 against today's 1.20.0, and ywasm 0.9.3 from the yrs 0.17 era against yrs 0.28.2
- Run by the author of Yjs; the 1.0.0-beta.2 rerun is by Loro's author on an M1 MacBook Pro
- Loro 1.0 moved to a more compatible encoding that made B4 slower than the November 2023 build (2,271 ms vs 768 ms in the rerun)
- Loro's own November 2026 hot-path benchmarks compare against Yjs in JavaScript only

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-08</summary>

> The benchmarks were performed on a desktop computer "Intel® Core™ i5-8400 CPU @ 2.80GHz × 6" and Node 20.5.0.
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> |Version | 13.6.11 | 0.9.3 | 0.10.1 | 2.1.10 |
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> |Bundle size | 69,124 bytes | 677,667 bytes | 1,052,250 bytes | 1,737,571 bytes |
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> |[B1.3] Prepend N characters (time) | 119 ms | 23 ms | 81 ms | 307 ms |
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> |[B2.4] Concurrently insert & delete (time) | 178 ms | 2,786 ms | 208 ms | 1,066 ms |
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> |[B4] Apply real-world editing dataset (time) | 5,714 ms | 28,675 ms | 3,089 ms | 14,326 ms |
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> |[B4] Apply real-world editing dataset (encodeTime) | 11 ms | 3 ms | 77 ms | 185 ms |
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> |[B4] Apply real-world editing dataset (docSize) | 159,929 bytes | 159,929 bytes | 258,228 bytes | 129,116 bytes |
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> |[B4] Apply real-world editing dataset (parseTime) | 39 ms | 16 ms | 13 ms | 1,805 ms |
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> Loro has a concept named `snapshot`, which can significantly reduce loading time as it contains the operations **and** the in-memory representation of the document.
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> * 259,778 operations totally
>
> — [github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b…](https://github.com/dmonad/crdt-benchmarks/blob/796f70250c8c003dfb3a50369d0b2733a760e54d/README.md)

> "[B4] Apply real-world editing dataset (time)": { "yjs": "5714 ms", "ywasm": "28675 ms", "automerge-wasm": "3859 ms", "automerge": "14326 ms", "loro": "3089 ms", "diamond-types": "1513 ms" }
>
> — [github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6b…](https://github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6be47503acb4d4/benchmarks/results.json)

> "[B3.4] 20√N clients concurrently insert text in Array (time)": { "yjs": "72 ms", "ywasm": "283 ms", "automerge-wasm": "29 ms", "automerge": "2780 ms", "loro": "227 ms" }
>
> — [github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6b…](https://github.com/dmonad/crdt-benchmarks/blob/bf051478a88f381aa2df7fe86e6be47503acb4d4/benchmarks/results.json)

> The benchmarks were performed on MacBook Pro M1 2020 with 16GB RAM
>
> — [github.com/zxch3n/crdt-benchmarks/blob/e699425e5fd71300183c4cc4b21b…](https://github.com/zxch3n/crdt-benchmarks/blob/e699425e5fd71300183c4cc4b21b210534211733/README.md)

> | Version | 13.6.15 | 0.17.4 | 1.0.0-beta.2 | 0.15.2 | 2.1.10 | 0.9.0 |
>
> — [github.com/zxch3n/crdt-benchmarks/blob/e699425e5fd71300183c4cc4b21b…](https://github.com/zxch3n/crdt-benchmarks/blob/e699425e5fd71300183c4cc4b21b210534211733/README.md)

> | [B4] Apply real-world editing dataset (time) | 2,616 ms | 17,556 ms | 2,271 ms | 768 ms | 7,109 ms | 2,775 ms |
>
> — [github.com/zxch3n/crdt-benchmarks/blob/e699425e5fd71300183c4cc4b21b…](https://github.com/zxch3n/crdt-benchmarks/blob/e699425e5fd71300183c4cc4b21b210534211733/README.md)

> | [B1.3] Prepend N characters (time) | 118 ms | 30 ms | 111 ms | 47 ms | 272 ms | 73 ms |
>
> — [github.com/zxch3n/crdt-benchmarks/blob/e699425e5fd71300183c4cc4b21b…](https://github.com/zxch3n/crdt-benchmarks/blob/e699425e5fd71300183c4cc4b21b210534211733/README.md)

> shifting from a performance-focused version to one that prioritizes compatibility.
>
> — [github.com/zxch3n/crdt-benchmarks/blob/e699425e5fd71300183c4cc4b21b…](https://github.com/zxch3n/crdt-benchmarks/blob/e699425e5fd71300183c4cc4b21b210534211733/README.md)

> The [Event Graph Walker (Eg-walker)](https://loro.dev/docs/advanced/event_graph_walker) algorithm from @josephg has been adapted to reduce the computation and space usage of CRDTs.
>
> — [github.com/loro-dev/loro/blob/17b4b406c56eceda3b73189b2e74d0b98ce39…](https://github.com/loro-dev/loro/blob/17b4b406c56eceda3b73189b2e74d0b98ce392dd/README.md)

> uses lib0 0.2.117 and Yjs 13.6.32, as in the first round.
>
> — [github.com/loro-dev/loro/blob/17b4b406c56eceda3b73189b2e74d0b98ce39…](https://github.com/loro-dev/loro/blob/17b4b406c56eceda3b73189b2e74d0b98ce392dd/benchmarks/crdt-hotpaths-20261118/README.md)

</details>
