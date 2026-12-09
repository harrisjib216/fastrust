# flowapi (@localix-ai/flowapi: OpenAPI/JSON Schema to TypeScript and Rust code generator written in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> A Rust OpenAPI-to-TypeScript generator 18-65x faster than openapi-typescript as a native CLI; its "178x faster than zod" is generated JS against zod, not Rust.

| | |
|---|---|
| **Beats** | openapi-typescript 7.13 and @hey-api/openapi-ts 0.99 (the standard JS OpenAPI type generators) for generation; zod 4.6.7 (via the ACP SDK) for the runtime-decoding claim |
| **Claimed result** | Generation, Intel N150, fresh process: Slack (999 KB) 14 ms vs openapi-typescript 892 ms (65.2x); Stripe (8.3 MB) 114 ms vs 2.44 s (21.5x); Cloudflare (29.8 MB) 435 ms vs 7.96 s (18.3x), peak memory 140 MB vs 937 MB. Decoding (generated TypeScript decoder vs zod, not Rust): 86 ns vs 15344 ns (178.0x) |
| **Workload** | Generating TypeScript types from large real OpenAPI descriptions (Slack, Twilio, Stripe, GitHub, Cloudflare); decoding ACP session/update JSON-RPC messages |
| **Metric** | whole-process wall time (median of 5) and peak RSS; ns per decoded message (best of 7 rounds) |
| **Hardware** | Intel N150, 4 cores, 16.5 GB (generation); Apple M5, 10 cores (decoding) |
| **OS** | Ubuntu 24.04.5 LTS (Linux 7.0) for generation; not stated for decoding |
| **Toolchain** | rustc 1.100.0; Node.js v22.23.5 (generation) and v25.6.1 (decoding); TypeScript 5.9.3 |
| **Measured** | 2026-11-24 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Native Rust CLI; npm package runs as WebAssembly in Node and browsers |
| **Install** | npx @localix-ai/flowapi openapi.json -o types.ts |
| **Links** | [repository](https://github.com/localixai/flowapi) · [documentation](https://www.npmjs.com/package/@localix-ai/flowapi) · [benchmark](https://github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249b4661ee/bench/results/speed.md) |

## Verdict

The headline "178 times faster" than zod (86 ns against 15,344 ns per ACP message) is not a Rust result. The benchmark imports the TypeScript decoders.ts that flowapi generates and runs it in Node against the SDK's zod schema, so it compares a specialised generated JS validator with zod's generic one. The Rust-versus-JS claim that does hold is generation time. The native CLI generates Stripe's 8.3 MB description in 114 ms against 2.44 s for openapi-typescript, and Cloudflare's 29.8 MB in 435 ms against 7.96 s, 18x to 65x faster with about a tenth of the memory. That table times the native release binary, not the WebAssembly build that npx @localix-ai/flowapi runs, and it was made from uncommitted code.

**Why tier A:** Harness (bench/run.sh, bench/decode/run.mjs), corpus pins and generated result files are committed; hardware (Intel N150; Apple M5 for decode), OS, rustc 1.100.0, Node and competitor versions stated, median of 5 rounds. First-party, and the speed results note uncommitted changes.

## Use it when

- You regenerate types from very large OpenAPI descriptions in CI or watch mode
- You want generated types checked against the JSON Schema Test Suite

## Skip it when

- You read the 178x as a reason to move validation to Rust: the gain comes from code generation and applies in JS too

## How it is fast

Generation runs as one native Rust process that parses the description and prints types, with no Node start-up or AST library. The decoder speed comes from emitting straight-line validation code specialised to one schema, where zod interprets a schema object at run time.

## What it costs

- A young (0.x) generator whose output differs from openapi-typescript's

## Problems with the evidence

- 178x compares a generated TypeScript decoder with zod, both in Node
- Generation was timed with the native binary; the npm package runs WebAssembly, which was not timed
- speed.md was produced from uncommitted changes

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-09</summary>

> on ACP's `session/update` a decoder takes 86 ns against 15,344 ns for the zod validator of ACP's own SDK, 178 times faster
>
> — [github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249…](https://github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249b4661ee/README.md)

> const module = resolve('target/tmp/flowapi-decode/acp/decoders.ts')
>
> — [github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249…](https://github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249b4661ee/bench/decode/run.mjs)

> flowapi's decoder alone is 178.0x faster than the SDK's zod alone.
>
> — [github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249…](https://github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249b4661ee/bench/results/decode.md)

> | flowapi's decoder alone | 86 ns | | | ACP SDK's zod alone | 15344 ns | |
>
> — [github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249…](https://github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249b4661ee/bench/results/decode.md)

> 2026-11-24, flowapi 0.1.0 (no commit yet, with changes not committed), rustc 1.100.0 (0ef1bc386 2026-11-09), on Intel(R) N150, 4 cores, 16.5 GB, Ubuntu 24.04.5 LTS
>
> — [github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249…](https://github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249b4661ee/bench/results/speed.md)

> | slack | 999 KB | 14 ms | 892 ms | 992 ms | 65.2x |
>
> — [github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249…](https://github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249b4661ee/bench/results/speed.md)

> | stripe | 8.3 MB | 114 ms | 2.44 s | 10.57 s | 21.5x |
>
> — [github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249…](https://github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249b4661ee/bench/results/speed.md)

> | cloudflare | 29.8 MB | 435 ms | 7.96 s | 12.15 s | 18.3x |
>
> — [github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249…](https://github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249b4661ee/bench/results/speed.md)

> | cloudflare | `flowapi` | 435 ms | 140 MB | 8.1 MB | yes | | cloudflare | `openapi-typescript` | 7.96 s | 937 MB | 16.2 MB | no (5 errors) |
>
> — [github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249…](https://github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249b4661ee/bench/results/speed.md)

> bench().join("../target/release/flowapi")
>
> — [github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249…](https://github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249b4661ee/bench/src/bin/speed.rs)

> "license": "MIT"
>
> — [github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249…](https://github.com/localixai/flowapi/blob/48eba5995011ad3cf9ad30466ee466249b4661ee/npm/package.json)

</details>
