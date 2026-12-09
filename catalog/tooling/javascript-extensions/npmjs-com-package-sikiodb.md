# SikioDB (Rust/WebAssembly key-value database on OPFS for browsers)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered npm packages (napi-rs and WebAssembly)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust compiled to WebAssembly (wasm-pack) with a JavaScript API` · `AGPL-3.0-only` · ⚪ unknown

> A Rust/WASM key-value store on OPFS for the browser, advertised as 2.2-3.8x faster than IndexedDB with no benchmark code or setup published.

| | |
|---|---|
| **Beats** | IndexedDB, the browser's built-in storage |
| **Claimed result** | npm README: writes 10,000 records IndexedDB 356 ms vs SikioDB 93 ms (3.8x), 100,000 3,933 ms vs 1,141 ms (3.4x), 1,000,000 40,269 ms vs 12,399 ms (3.2x); reads 511 ms vs 211 ms (2.4x), 4,914 ms vs 2,007 ms (2.4x), 48,426 ms vs 22,346 ms (2.2x); 256 bytes per record, batch size 200, 3 runs average. |
| **Workload** | Write then read 10,000, 100,000 and 1,000,000 records of 256 bytes in batches of 200, averaged over 3 runs; browser, worker setup and IndexedDB transaction pattern not stated. |
| **Metric** | time (lower is better) |
| **Platforms** | Browsers with the Origin Private File System (OPFS) |
| **Install** | npm i sikiodb |
| **Links** | [documentation](https://www.npmjs.com/package/sikiodb) · [benchmark](https://cdn.jsdelivr.net/npm/sikiodb@0.1.2/README.md) |

## Verdict

The README table shows 3.2-3.8x faster writes and 2.2-2.4x faster reads than IndexedDB for 10,000 to 1,000,000 256-byte records, but nothing can be checked: no benchmark code, browser, machine or IndexedDB access pattern is given, and the repository the package links to is not public. OPFS synchronous access handles in a worker can genuinely beat IndexedDB, so the direction is plausible; the size of the gap is unverified.

**Why tier D:** First-party numbers in the npm README only; no benchmark code, browser or hardware, and no public repository.

## Use it when

- You need a browser-local key-value store and can benchmark it against IndexedDB on your own target browsers

## Skip it when

- You need a permissive license: it is AGPL-3.0 unless you buy a commercial license
- You need browsers without OPFS, or want to inspect or build the source

## How it is fast

Data is written to OPFS files through a B-tree index, write-ahead log and LZ4 compression implemented in Rust/WASM, avoiding IndexedDB's per-request transaction and structured-clone overhead.

## What it costs

- About 175 KB of WebAssembly to load
- AGPL-3.0 license

## Problems with the evidence

- No benchmark code, browser, hardware or IndexedDB usage pattern published
- The repository named in package.json is not publicly reachable
- Early 0.1.x release

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> | 10,000 | 356 ms | 93 ms | **3.8x** | | 100,000 | 3,933 ms | 1,141 ms | **3.4x** | | 1,000,000 | 40,269 ms | 12,399 ms | **3.2x** |
>
> — [cdn.jsdelivr.net/npm/sikiodb@0.1.2/README.md](https://cdn.jsdelivr.net/npm/sikiodb@0.1.2/README.md)

> | 10,000 | 511 ms | 211 ms | **2.4x** | | 100,000 | 4,914 ms | 2,007 ms | **2.4x** | | 1,000,000 | 48,426 ms | 22,346 ms | **2.2x** |
>
> — [cdn.jsdelivr.net/npm/sikiodb@0.1.2/README.md](https://cdn.jsdelivr.net/npm/sikiodb@0.1.2/README.md)

> *256 bytes per record, batch size 200, 3 runs average*
>
> — [cdn.jsdelivr.net/npm/sikiodb@0.1.2/README.md](https://cdn.jsdelivr.net/npm/sikiodb@0.1.2/README.md)

> This project is licensed under AGPLv3.
>
> — [cdn.jsdelivr.net/npm/sikiodb@0.1.2/README.md](https://cdn.jsdelivr.net/npm/sikiodb@0.1.2/README.md)

</details>
