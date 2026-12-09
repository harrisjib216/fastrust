# qjson (lazy JSON decoder for LuaJIT/OpenResty)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Lua modules](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Lazy, SIMD-indexed JSON decoder for OpenResty from the APISIX team; 13x to 36x lua-cjson's throughput when a gateway reads a few fields of large request bodies.

| | |
|---|---|
| **Beats** | lua-cjson (openresty/lua-cjson), the standard JSON module in OpenResty; Kong's lua-resty-simdjson as the fast C++ alternative |
| **Claimed result** | x86_64 ops/s, cjson vs simdjson vs qjson.parse: 2.1 KB 92,716 / 102,602 / 128,005; 100 KB 2,769 / 40,437 / 84,034; github-100k 1,834 / 1,909 / 4,591; 10 MB 51 / 363 / 1,830. qjson.parse / cjson: 1.4× (small) to 36.4× (2m); / simdjson 1.2× to 5.0×. Apple M4 vs cjson: 1.8× to 13.8× |
| **Workload** | Parse a synthetic multimodal chat-completion request (one small text part and one base64 image per message, 2 KB to 10 MB) and read model, temperature and every messages[*].content; plus a ~100 KB GitHub Issues-style REST payload |
| **Metric** | median ops/s over 5 rounds after warmup, fresh resty process per payload size |
| **Hardware** | AMD EPYC Rome (Zen 2), 4 vCPUs, 8 GiB; also Apple M4, 16 GB |
| **OS** | Ubuntu 24.04 x86_64; macOS 15 on the M4 |
| **Toolchain** | OpenResty 1.21.4.4, LuaJIT 2.1.1723681758; qjson release build with the AVX2+PCLMUL (or NEON+PMULL) scanner |
| **Last commit** | 2026-06-02 |
| **Platforms** | LuaJIT only (uses FFI), primarily OpenResty; x86_64 and ARM64 |
| **Install** | luarocks install lua-qjson (needs Cargo at build time) |
| **Links** | [repository](https://github.com/api7/lua-qjson) · [documentation](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/migrating-from-cjson.md) · [benchmark](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md) |

## Verdict

On the workload it targets, parsing a request and reading a handful of fields, the published harness backs the claim: on x86_64 qjson.parse is 12.9x to 36.4x the throughput of lua-cjson from 60 KB to 10 MB payloads (e.g. 84,034 vs 2,769 ops/s at 100 KB) and 1.4x to 5.0x lua-resty-simdjson, and on an Apple M4 1.8x to 13.8x cjson. The margin shrinks where the work is not lazy-friendly: 1.4x at 2 KB and 2.5x on a 100 KB GitHub Issues-style payload, and the docs themselves say to pick cjson when you read most or all fields.

**Why tier A:** First-party, but with a public harness (benches/lua_bench.lua via make bench), stated CPU, OS, OpenResty/LuaJIT versions and pinned competitor commits; single run per host.

## Use it when

- API gateways or proxies (APISIX, Kong, plain OpenResty) that inspect a few fields of large JSON bodies, such as LLM requests with inline images
- Passthrough of mostly unmodified JSON, where qjson re-emits untouched subtrees by memcpy

## Skip it when

- You read most or all fields: the docs recommend cjson
- You run stock PUC Lua 5.x: qjson requires LuaJIT FFI
- Payloads are a few KB, where the gain over cjson is about 1.4x

## How it is fast

qjson runs a simdjson-style structural scanner (AVX2 with carry-less multiply for quote masking, or NEON with PMULL) over the bytes once, records structural offsets in a reusable index, and only decodes the values a caller asks for through LuaJIT FFI. lua-cjson eagerly builds a Lua table for the whole document, copying every string (here, megabytes of base64 image data) into the Lua heap, which also explains its much larger retained memory.

## What it costs

- LuaJIT/FFI only, with a native library to ship
- Behaviour differs from cjson in places (documented in the migration guide), e.g. integers above 2^53

## Problems with the evidence

- The headline ladder is string-heavy (base64 images), which favours a lazy scanner; on a 100 KB GitHub Issues-style payload the gain is 2.5x to 3.1x
- Single run per host; the docs say absolute ops/s does not port
- The input string stays alive as long as the parsed document

## Evidence

<details>
<summary>17 quotes from the sources, checked 2026-12-09</summary>

> Rust-implemented fast JSON decoder exposed to LuaJIT via FFI. Optimized for the common case where a large JSON is parsed once and only a small number of fields are extracted before the document is discarded.
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/README.md)

> | Host CPU | AMD EPYC Rome (Zen 2), 4 vCPUs, AVX2 + PCLMUL |
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> | Runtime | OpenResty `resty` 0.29 / OpenResty 1.21.4.4 / LuaJIT 2.1.1723681758 |
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> | OS | Ubuntu 24.04, x86_64 |
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> | small      |   2.1 KB |  92,716 | 102,602 | 128,005 | 125,815 | 260,322 |
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> | github-100k |   100 KB |   1,834 |   1,909 |   4,591 |   5,643 |   6,207 | | 100k       |   100 KB |   2,769 |  40,437 |  84,034 | 121,803 | 105,374 |
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> | 10m        | 10.00 MB |      51 |     363 |   1,830 |   1,783 |   1,749 |
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> | small  |  1.4× |  1.2× |  1.4× |  1.2× |
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> | medium | 12.9× |  1.4× | 24.4× |  2.7× |
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> | 2m     | 36.4× |  4.3× | 36.4× |  4.3× |
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> | 10m    | 35.9× |  5.0× | 35.0× |  4.9× |
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> | github-100k | 2.5× |  2.4× | 3.1× |  3.0× |
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> **ARM64 NEON delivers 1.8–13.8× over cjson** on the same multimodal workload (Apple M4, LuaJIT 2.1 Homebrew).
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> - **Read most/all fields** → `cjson`.
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> Single-host single-run numbers. Absolute ops/s does not port; the ratios do, broadly.
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> Workload is biased toward string-heavy payloads (chat-completion image parts).
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/docs/benchmarks.md)

> Standard PUC Lua 5.1/5.2/5.3/5.4 is not supported because qjson depends on LuaJIT FFI.
>
> — [github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a…](https://github.com/api7/lua-qjson/blob/8e1b394e0dd0322bedae3a9fc87d15d8049a02ce/README.md)

</details>
