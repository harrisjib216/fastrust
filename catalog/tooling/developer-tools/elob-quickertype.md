# quickertype (quicktype port, against the TypeScript quicktype)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Byte-for-byte port of quicktype to Rust whose CLI was 11x-89x faster than quicktype's (mostly Node.js startup on small inputs) and whose engine alone was 4.0x faster warm.

| | |
|---|---|
| **Beats** | quicktype, the TypeScript/Node.js generator of types and serializers from JSON, JSON Schema and GraphQL (the quicktype CLI and its quicktype-core API) |
| **Claimed result** | CLI wall time, median of 10, quicktype vs quickertype: startup (--version) 226 ms vs 2.6 ms (89×); pokedex.json (82 KB) → TypeScript 265 ms vs 4.1 ms (65×); JSON Schema (vega-lite, 306 KB) 429 ms vs 38 ms (11×); generated JSON (40 MB) 2,786 ms vs 166 ms (17×); test corpus of 11,178 CLI runs 495 s vs 10.2 s (48×); peak memory on 40 MB 681 MiB vs 61 MiB. Warm, as libraries: 4.0× faster. WebAssembly in Chrome: 20 MB JSON 407 ms vs 122 ms (3.3×) |
| **Workload** | Generating TypeScript (and 7 other languages) from JSON samples, a JSON Schema and a GraphQL schema, quicktype's own 11,178-run test corpus, and the same API in the browser through WebAssembly |
| **Metric** | wall time (median of 10 runs after a warm-up) and peak memory |
| **Hardware** | Apple M2 Max (12 cores, 64 GiB) |
| **OS** | macOS 26.6.2 |
| **Toolchain** | rustc 1.99.1 (release profile with fat LTO, one codegen unit, mimalloc); Node.js 24.16.0; Chrome 157 |
| **Measured** | 2026-11-15 |
| **Last commit** | 2026-11-17 |
| **Platforms** | macOS, Linux and Windows binaries (Homebrew, npm, MSI); WebAssembly build of quicktype-core for Node.js 20+ and browsers; Rust crate |
| **Install** | cargo install quickertype (or npm install -g quickertype; brew install elob/tap/quickertype) |
| **Links** | [repository](https://github.com/EloB/quickertype) · [documentation](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/docs/BENCHMARKS.md) · [benchmark](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/README.md) |

## Verdict

On an M2 Max, the Rust CLI produced the same files as quicktype 11x-89x faster in wall time, median of 10 runs: 89x for startup alone, 65x on an 82 KB file, 11x on a 306 KB JSON Schema and 17x on 40 MB of JSON, and quicktype's whole test corpus ran 48x faster. Most of the small-input gap is Node.js startup; with both engines warm as libraries the native engine is 4.0x faster, and the WebAssembly engine 2.9x-3.3x faster than quicktype's TypeScript in Chrome.

**Why tier A:** First-party, but the benchmark harness (cargo xtask bench) is in the repository, every benchmark checks both tools write the same files, and the machine, OS, Node, Chrome and rustc versions and date are stated.

## Use it when

- You run quicktype in scripts, build steps or CI many times, where Node startup dominates
- You generate types from large JSON samples that make quicktype slow or run out of memory

## Skip it when

- You need output identical to the quicktype 26.0.0 npm release: quickertype follows a newer upstream commit and fixes some generated-code bugs
- You call the WebAssembly engine once in a fresh process: the first run compiles a 5 MiB engine and was slower than quicktype on a small file

## How it is fast

A native binary skips starting Node.js and loading quicktype, which is 226 ms before any work; that dominates small inputs. On large inputs the engine itself is faster, type inference keeps memory proportional to what is distinct in the JSON rather than its size, and large top-level arrays or JSON Lines are read on all cores.

## What it costs

- A separate project tracking quicktype upstream file for file; new quicktype features arrive with a lag
- TypeScript-as-input needs the TypeScript compiler, which cargo install and source builds do not bundle (npm install -g typescript@7.0.2)

## Problems with the evidence

- The 89x headline is startup (--version); engine-against-engine the gain is 4.0x
- One machine (Apple M2 Max); no x86 or Linux numbers
- A young port (0.3.0, first published in November 2026) of a large codebase

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | Startup (`--version`) | 226 ms | 2.6 ms | 89× |
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/README.md)

> | `pokedex.json` (82 KB) → TypeScript | 265 ms | 4.1 ms | 65× |
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/README.md)

> | JSON Schema (vega-lite, 306 KB) → TypeScript | 429 ms | 38 ms | 11× | | Generated JSON (40 MB) → TypeScript | 2,786 ms | 166 ms | 17× | | quicktype's test corpus: 11,178 CLI runs, 12 in parallel | 495 s | 10.2 s | 48× | | Peak memory, generated JSON (40 MB) | 681 MiB | 61 MiB | 11× less |
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/README.md)

> starting Node.js and loading quicktype (226 ms for `--version` alone);   on large inputs it is the engine. As   libraries in a warm process, the native engine is 4.0× faster than   quicktype's TypeScript.
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/README.md)

> | Generated JSON (20 MB) | 407 ms | 122 ms | 3.3× |
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/README.md)

> A first run also compiles the 5 MiB engine: in a fresh Node process,   `pokedex.json` takes 50 ms against quicktype's 28 ms
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/README.md)

> Measured on November 15, 2026, on an Apple M2 Max (12 cores, 64 GiB), macOS 26.6.2, Node.js 24.16.0, Chrome 157, rustc 1.99.1.
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/README.md)

> every benchmark here checks that the commands it compares write the same files.
>
> — [github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7d…](https://github.com/EloB/quickertype/blob/9bc6282c34e8787a09319a829362ed8d7dd08a50/docs/BENCHMARKS.md)

</details>
