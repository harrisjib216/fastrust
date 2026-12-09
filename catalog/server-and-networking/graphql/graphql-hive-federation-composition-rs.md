# hive-federation-composition / @graphql-hive/federation-composition (Rust port of The Guild's Apollo Federation composition, against the TypeScript original)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [GraphQL servers, parsers and federation routers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> The Guild's Rust port of its Apollo Federation composition library: same supergraph byte for byte, about 9.75x faster than the TypeScript original on its test-suite compositions.

| | |
|---|---|
| **Beats** | @theguild/federation-composition v0.28.0 (The Guild's TypeScript Apollo Federation v1/v2 composition library) on Node.js |
| **Claimed result** | Apple M4 Pro, Node.js 24.19, 3,564 test-suite compositions: median 0.065 ms native against 0.633 ms TypeScript, geometric-mean speedup 9.75× (range 4.68×–25.6×), WebAssembly 5.12× (0.73×–6.88×); huge-schema fixture (191 subgraphs) 73.02 ms against 307.51 ms; stars-stuff 0.30 ms against 2.68 ms |
| **Workload** | Composing supergraphs from the 3,564 compositions in upstream's test suite and three fixtures (5, 11 and 191 subgraphs) |
| **Metric** | per-composition median time; geometric-mean speedup across cases |
| **Hardware** | Apple M4 Pro |
| **OS** | macOS |
| **Toolchain** | Node.js 24.19; WebAssembly measured without wasm-opt; mimalloc column is an application-chosen allocator |
| **Measured** | 2026-10-20 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Rust crate; npm package runs a Node-API addon on Linux x64/arm64 (glibc) and macOS arm64 and a WebAssembly build elsewhere and in browsers; Node.js 26 or later |
| **Install** | npm install @graphql-hive/federation-composition |
| **Links** | [repository](https://github.com/graphql-hive/federation-composition-rs) · [documentation](https://www.npmjs.com/package/@graphql-hive/federation-composition) · [benchmark](https://github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e40f812d9b41bf1845df19d7f767b2/README.md) |

## Verdict

Over the 3,564 compositions upstream's test suite performs, native Rust has a geometric-mean speedup of 9.75x (4.68x to 25.6x, none slower), and on the 191-subgraph fixture it takes 73.02 ms against 307.51 ms. The WebAssembly build, which the npm package uses outside Linux glibc and macOS arm64, is 5.12x on average and slower on 2 tiny cases, as the README itself says.

**Why tier C:** Run by the maintainers on one stated machine (Apple M4 Pro, Node.js 24.19) with the harness in bench/ and byte-for-byte output equality checked against upstream; first-party, and the WebAssembly figures are for a build without wasm-opt through a former API.

## Use it when

- You compose federated supergraphs in a schema registry or CI and composition time matters
- You want the same output and errors as @theguild/federation-composition from a faster engine

## Skip it when

- You are on Node.js older than 26
- You need composition behaviour newer than the upstream release the port tracks

## How it is fast

Composition, validation and the graphql-js parts it needs (lexer, parser, printer) are ported module for module to Rust and run as a Node-API addon, so schemas are parsed and merged in compiled code instead of the TypeScript library's graphql-js objects; the WebAssembly build keeps most of the gain but pays a boundary cost that dominates on tiny compositions.

## What it costs

- A native addon on some platforms and WebAssembly elsewhere
- Must call dispose() or use `using` on results

## Problems with the evidence

- Maintainers' own run on one Apple M4 Pro
- The WebAssembly numbers are for a build without wasm-opt through a former API, not exactly the published package
- Results hold native or WebAssembly memory that V8 does not count, so they must be disposed

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> It is a port of [`@theguild/federation-composition`](https://github.com/graphql-hive/federation-composition), the open source composition library by [The Guild](https://the-guild.dev) ("upstream"). The port produces the same supergraph SDL byte for byte
>
> — [github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e4…](https://github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e40f812d9b41bf1845df19d7f767b2/README.md)

> each implementation run on the same inputs: the 3,564 compositions upstream's test suite performs and three fixtures.
>
> — [github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e4…](https://github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e40f812d9b41bf1845df19d7f767b2/README.md)

> | stars-stuff  |         5 |    2.68 ms |     0.57 ms |     0.30 ms |           0.22 ms |
>
> — [github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e4…](https://github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e40f812d9b41bf1845df19d7f767b2/README.md)

> | huge-schema  |       191 |  307.51 ms |   118.97 ms |    73.02 ms |          57.57 ms |
>
> — [github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e4…](https://github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e40f812d9b41bf1845df19d7f767b2/README.md)

> | Median time                     |   0.633 ms |    0.116 ms |    0.065 ms |          0.048 ms |
>
> — [github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e4…](https://github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e40f812d9b41bf1845df19d7f767b2/README.md)

> | Speedup, geometric mean         |          — |       5.12× |       9.75× |            13.25× | | Speedup, range                  |          — | 0.73×–6.88× | 4.68×–25.6× |       5.97×–29.1× | | Cases slower than TypeScript    |          — |           2 |           0 |                 0 |
>
> — [github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e4…](https://github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e40f812d9b41bf1845df19d7f767b2/README.md)

> The machine is an Apple M4 Pro with Node.js 24.19. The WebAssembly numbers are for a build without `wasm-opt`; the npm package is built with it.
>
> — [github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e4…](https://github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e40f812d9b41bf1845df19d7f767b2/README.md)

> WebAssembly is slower on 2 single-subgraph failures that take 13 µs in TypeScript
>
> — [github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e4…](https://github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e40f812d9b41bf1845df19d7f767b2/README.md)

> It runs the native Node-API addon (`@graphql-hive/federation-composition-napi`) where the addon has a binary (Linux x64/arm64 with glibc, macOS arm64) and the WebAssembly build (`@graphql-hive/federation-composition-wasm`) everywhere else
>
> — [github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e4…](https://github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e40f812d9b41bf1845df19d7f767b2/README.md)

> The packages need Node.js 26 or later
>
> — [github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e4…](https://github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e40f812d9b41bf1845df19d7f767b2/README.md)

> license = "MIT"
>
> — [github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e4…](https://github.com/graphql-hive/federation-composition-rs/blob/f632f492e4e40f812d9b41bf1845df19d7f767b2/Cargo.toml)

</details>
