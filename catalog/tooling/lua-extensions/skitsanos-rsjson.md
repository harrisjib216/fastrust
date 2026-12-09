# rsjson (serde_json for Lua)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Lua modules](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> serde_json-backed JSON module for Lua via mlua; 5x faster than pure-Lua dkjson but, by its own numbers, about 2.6x to 2.9x slower than lua-cjson.

| | |
|---|---|
| **Beats** | lua-cjson 2.1, the de facto JSON module for Lua and OpenResty (pure-Lua dkjson as the portable fallback) |
| **Claimed result** | vs lua-cjson 2.1.0.10, ops/s: encode 754,102 vs 1,969,279, decode 493,418 vs 1,440,673 (cjson faster). vs dkjson: 4.7x to 6.1x faster (e.g. small decode 1,002,526 vs 177,503) |
| **Workload** | Encoding and decoding small (50 B), medium (300 B) and large (50 KB) JSON documents and Lua tables, on Lua 5.4 and LuaJIT |
| **Metric** | operations per second |
| **Hardware** | Apple Silicon Mac (model not stated) |
| **OS** | macOS |
| **Toolchain** | Rust 1.96.0, mlua 0.12, serde_json 1; Lua 5.4 (Homebrew) and LuaJIT |
| **Measured** | 2026-06-14 |
| **Last commit** | 2026-07-13 |
| **Platforms** | Lua 5.1–5.4 and LuaJIT via mlua feature flags; glibc Linux, macOS, Windows (no musl/Alpine) |
| **Install** | luarocks install rsjson (builds with Cargo) |
| **Links** | [repository](https://github.com/skitsanos/rsjson) · [documentation](https://luarocks.org/modules/skitsanos/rsjson) · [benchmark](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/BENCHMARKS.md) |

## Verdict

rsjson's own benchmarks show it slower than the default: against lua-cjson 2.1.0.10 it does 754,102 encodes and 493,418 decodes per second against cjson's 1,969,279 and 1,440,673 (about 2.6x and 2.9x slower, derived from page data), and its June 2026 Lua 5.4 table has cjson ahead on every dataset. It is 4.7x to 6.1x faster than pure-Lua dkjson, and the authors position it on safety and consistent table handling rather than speed, so the speed case only holds where cjson cannot be used.

**Why tier C:** First-party; the benchmark runner is in the repository and Rust 1.96.0 is stated, but the machine is only 'Apple Silicon Mac' and lua-cjson was missing from the LuaJIT runs.

## Use it when

- You need a compiled JSON module where lua-cjson is unavailable or its table/array inference is a problem
- You are replacing dkjson on stock Lua and want roughly 5x more throughput

## Skip it when

- lua-cjson is available and throughput matters: it is faster on every measured case
- You run on Alpine/musl, which the module does not support

## How it is fast

Parsing and serialization go through serde_json in compiled Rust instead of Lua string pattern code, which is why it beats dkjson. Against lua-cjson it loses because each value still has to be converted between serde_json's representation and Lua values through mlua's API, while cjson's C code walks the Lua stack and its own buffer directly.

## What it costs

- Stricter, more predictable table-to-array rules than cjson (sparse and mixed tables become objects)
- A Cargo build per Lua version instead of a small C module

## Problems with the evidence

- Single unnamed Apple Silicon machine; no cjson numbers under LuaJIT, where OpenResty users run
- The README's cjson comparison does not state which dataset it uses

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> `rsjson` is a Rust-backed JSON encoder and decoder for Lua, LuaJIT, and OpenResty environments. It exposes a small Lua module API while using `serde_json` for JSON parsing and serialization.
>
> — [github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f89…](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/README.md)

> Comparison with lua-cjson 2.1.0.10:
>
> — [github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f89…](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/README.md)

> | lua-cjson | 1,969,279 | 1,440,673 | Fastest raw speed | | rsjson | 754,102 | 493,418 | Rust memory safety and consistent table handling | | dkjson | 146,611 | 100,631 | Pure Lua portability |
>
> — [github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f89…](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/README.md)

> | Small (50B) | decode | 1,002,526 | 177,503 | 5.8x |
>
> — [github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f89…](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/README.md)

> | Medium (300B) | decode | 343,136 | 72,585 | 4.7x |
>
> — [github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f89…](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/README.md)

> | Large Array (50KB) | decode | 1,035 | 169 | 6.1x |
>
> — [github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f89…](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/README.md)

> Slower than lua-cjson in raw throughput, but implemented in Rust and integrated with Cargo, tests, Clippy, and cross-platform CI.
>
> — [github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f89…](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/BENCHMARKS.md)

> These results were captured on June 14, 2026 after the Rust 1.96.0/tooling changes and benchmark runner updates.
>
> — [github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f89…](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/BENCHMARKS.md)

> | rsjson | 719,592 | 627,800 | 156,290 | 116,058 | 554 | 397 | 815 | 634 | 1,062,462 | 761,012 |
>
> — [github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f89…](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/BENCHMARKS.md)

> | lua-cjson | 2,252,110 | 1,633,293 | 550,770 | 313,596 | 1,604 | 965 | 1,217 | 1,315 | 2,965,775 | 2,672,725 |
>
> — [github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f89…](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/BENCHMARKS.md)

> - lua-cjson: available for Lua 5.4, not available for the tested LuaJIT installation
>
> — [github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f89…](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/BENCHMARKS.md)

> Prefer a glibc OpenResty image for rsjson. Rust does not support producing this `cdylib` Lua module for the Linux musl target used by Alpine.
>
> — [github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f89…](https://github.com/skitsanos/rsjson/blob/77c80a7c37b85bf40e3f7568e78e594f893b8f47/README.md)

</details>
