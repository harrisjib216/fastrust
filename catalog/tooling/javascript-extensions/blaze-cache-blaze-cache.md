# blaze-cache (browser cache with TTL, tags, SIEVE eviction and IndexedDB persistence, Rust compiled to WebAssembly)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ❌ Doesn't hold up · Open source · `Rust compiled to WebAssembly (wasm-bindgen), TypeScript wrapper` · `MIT` · 🟢 active

> A Rust/Wasm browser cache whose own benchmarks show it 1.7-2.4x slower than QuickLRU plus a tag index and roughly even with a hand-rolled JS stack.

| | |
|---|---|
| **Beats** | QuickLRU or lru-cache with a hand-written tag index, and a hand-rolled Map + LRU + TTL + tags stack |
| **Claimed result** | docs/benchmarks/RESULTS.md, full-featured small payload, ns/op (Node object / Browser object): QuickLRU + tag index 109.3 / 88.2; Map + LRU + TTL + tags 211.2 / 190.3; lru-cache + tag index 231.3 / 100.0; blaze-cache 183.6 / 208.6. Authors: 1.15× faster than the Map stack in Node, 8–10% slower in the browser; 1.7× slower than QuickLRU in Node and 2.2–2.4× slower in the browser. eviction-pressure blaze 219.4 vs 62.2 (QuickLRU); persistence-flush 1415.0 vs 99.4. |
| **Workload** | 10,000-entry cache, ten scenarios (cold fill, hit, miss, 90/10 mixed, full-featured with TTL and tags, TTL churn, eviction pressure, tag invalidation, persistence flush and hydration) over payloads from 64 B to 1 MB, in Node and headless Chrome, with equal-observation probes before timing. |
| **Metric** | ns per operation (median of 7 batches) |
| **Hardware** | Apple M2, 8 logical cores |
| **OS** | macOS |
| **Toolchain** | Node v24.5.0; headless Chrome 157; wasm-pack 0.15.0 release build |
| **Measured** | 2026-11-20 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Browsers (Node/SSR deliberately unsupported for the Wasm path) |
| **Install** | npm install @blaze-cache/core |
| **Links** | [repository](https://github.com/blaze-cache/blaze-cache) · [benchmark](https://github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7dbecdc904e19c/docs/benchmarks/RESULTS.md) |

## Verdict

The project's own published results say the Rust/Wasm core is not faster than JavaScript: on the headline bounded, expiring, tag-invalidatable workload it is 1.7x slower than QuickLRU plus a tag index in Node and 2.2-2.4x slower in the browser, and only 1.15x faster (Node) or 8-10% slower (browser) than a hand-rolled Map stack. TTL churn, eviction pressure, tag invalidation and persistence flush are 2-14x slower than the JS alternatives, because every set crosses the JS-to-Wasm boundary and marshals keys and tag vectors. The authors state that no unqualified 'faster than JavaScript' claim is supported.

**Why tier A:** Public harness with raw JSON results, hardware (Apple M2), Node v24.5.0, Chrome 157 and wasm-pack 0.15.0 stated, and an equivalence probe before timing; first-party.

## Use it when

- You want TTL, tag invalidation, exact capacity and IndexedDB persistence in one tested package and accept roughly hand-rolled-stack speed

## Skip it when

- Raw cache speed matters: QuickLRU (plus a small tag map) is 1.7-2.4x faster
- Write-heavy or persistence-heavy workloads, where the gap grows to 3.5-14x

## How it is fast

It is not faster: storage, TTL, tag indexing and SIEVE eviction live in a Rust slab inside Wasm with values held by reference, but each operation pays the JS-to-Wasm crossing and marshals keys and tag lists, which costs more than QuickLRU's native JS LRU and TTL.

## What it costs

- Ships a .wasm binary and requires async createCache() setup
- Holds exactly capacity entries, unlike QuickLRU and lru-cache (up to 2x maxSize)

## Problems with the evidence

- First-party single machine (Apple M2)
- Authors explicitly disclaim a 'faster than JavaScript' claim

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | Machine  | Apple M2, 8 logical cores, macOS            | same machine, headless Google Chrome 157                        | | Runtime  | Node v24.5.0                                | Chrome/157.0.0.0 (headless)                                     |
>
> — [github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7…](https://github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7dbecdc904e19c/docs/benchmarks/RESULTS.md)

> | Map + LRU + TTL + tags |         211.2 |        206.4 |            190.3 |           180.2 | | QuickLRU + tag index   |     **109.3** |    **107.0** |         **88.2** |        **86.5** | | lru-cache + tag index  |         231.3 |        234.7 |            100.0 |            91.1 | | blaze-cache            |         183.6 |        190.3 |            208.6 |           194.2 |
>
> — [github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7…](https://github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7dbecdc904e19c/docs/benchmarks/RESULTS.md)

> blaze is **1.15× faster** in Node, and   **about even — 8–10% slower** — in the browser.
>
> — [github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7…](https://github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7dbecdc904e19c/docs/benchmarks/RESULTS.md)

> blaze is **1.7× slower** in Node and **2.2–2.4× slower** in the browser.
>
> — [github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7…](https://github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7dbecdc904e19c/docs/benchmarks/RESULTS.md)

> So: **no unqualified "faster than JavaScript" claim is supported by this data.**
>
> — [github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7…](https://github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7dbecdc904e19c/docs/benchmarks/RESULTS.md)

> | `eviction-pressure`      |        blaze 219.4 vs 62.2 (QuickLRU) |   197.0 vs 39.1 | a reclaim on every write                         |
>
> — [github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7…](https://github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7dbecdc904e19c/docs/benchmarks/RESULTS.md)

> | `persistence-flush`      | blaze 1415.0 vs 99.4 (QuickLRU queue) | 1536.2 vs 109.5 | write-through reconciliation + one batched write |
>
> — [github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7…](https://github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7dbecdc904e19c/docs/benchmarks/RESULTS.md)

> | Wasm     | `wasm-pack` 0.15.0, `--target web`, release | identical binary, fetched over HTTP by Vite                     |
>
> — [github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7…](https://github.com/blaze-cache/blaze-cache/blob/3f6df87351ae301ed31fdb70fb7dbecdc904e19c/docs/benchmarks/RESULTS.md)

</details>
