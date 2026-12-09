# serde_v8 (Rust to V8 value serialization in Deno)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [FFI binding generators](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Serde bridge that converts Rust values straight to and from V8 values; Deno 1.9 credited it with up to ~65x lower op-call overhead than its old JSON/ArrayBuffer payloads.

| | |
|---|---|
| **Beats** | Deno 1.8.3's op layer, which passed op arguments and results as JSON, flatbuffers or custom binary payloads in ArrayBuffers |
| **Claimed result** | Baseline op overhead improved by up to ~65x (-98%), and many common Deno functions became up to ~3x faster, from Deno 1.8.3 to 1.9.0. Chart readings in ns per call, 1.8.3 vs 1.9.0: async about 4,400 vs 380, nop about 660 vs 45, bin about 1,030 vs 55, json about 3,800 vs 55 (read from the PNG chart, derived from page data) |
| **Workload** | Deno's op_baseline microbenchmarks (async, nop, bin and json op calls from JavaScript into Rust) and a set of common Deno API calls, timed per call |
| **Metric** | ns per op call |
| **Toolchain** | Deno 1.9.0 vs 1.8.3 release builds |
| **Measured** | 2021-04-13 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Wherever rusty_v8 builds (Linux, macOS, Windows on x86_64 and aarch64) |
| **Install** | cargo add serde_v8 |
| **Links** | [repository](https://github.com/denoland/deno) · [documentation](https://docs.rs/serde_v8) · [benchmark](https://deno.com/blog/v1.9) |

## Verdict

The headline ~65x (-98%) is the baseline overhead of trivial op calls in a microbenchmark, measured as Deno 1.8.3 vs 1.9.0, a release that rebuilt the whole op layer around serde_v8; common Deno functions gained up to ~3x. It is a 2021 result, and Deno's current op2 macro marks serde_v8 arguments as legacy and possibly slow, recommending its FromV8 conversions instead.

**Why tier D:** First-party release notes; per-op figures appear only in a PNG chart, the text gives rounded "up to" ratios, and no hardware, build or benchmark code is cited on the page.

## Use it when

- You embed V8 through rusty_v8 or deno_core and need to pass structured serde types between Rust and JavaScript
- You are replacing a JSON.stringify / serde_json round trip across the Rust-JS boundary

## Skip it when

- You write deno_core ops today: op2 recommends its FromV8 traits and macros over #[serde] arguments, and primitives and buffers can use V8 fast calls
- You only pass numbers, strings or byte buffers, which have direct conversions

## How it is fast

It implements serde's Serializer and Deserializer directly over V8 handles, so a Rust struct becomes a JavaScript object (and back) in one pass, instead of being encoded into a JSON or binary payload, copied through an ArrayBuffer, and decoded on the other side.

## What it costs

- Ties you to V8 and rusty_v8's large build
- Converting big nested objects still walks every field; zero-copy buffers need dedicated types

## Problems with the evidence

- The ratio compares two Deno releases, not serde_v8 against a JSON encoder in isolation; the op dispatch rewrite contributed too
- Microbenchmarks of near-empty ops, where the encoding overhead is everything; real workloads gained up to ~3x
- April 2021 numbers; Deno's op layer has since been rebuilt again (op2 with V8 fast calls)
- No hardware or methodology on the page; per-op values are read from a chart

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> improved baseline binding (AKA ops or opcalls) overhead by up to ~65x or -98%
>
> — [deno.com/blog/v1.9](https://deno.com/blog/v1.9)

> payloads used various encodings, ranging from JSON, flatbuffers to custom binary
>
> — [deno.com/blog/v1.9](https://deno.com/blog/v1.9)

> Baseline op overhead is an important benchmark, it measures the minimum cost of a given class of opcalls (in nanoseconds per call):
>
> — [deno.com/blog/v1.9](https://deno.com/blog/v1.9)

> As you can see that many common functions in Deno are now up to ~3x faster.
>
> — [deno.com/blog/v1.9](https://deno.com/blog/v1.9)

> It's a core component of deno's op-layer and is used to encode/decode all non-buffer values.
>
> — [github.com/denoland/deno/blob/2dd4b99cebf52880ce1a8549fb4bdb2b58503…](https://github.com/denoland/deno/blob/2dd4b99cebf52880ce1a8549fb4bdb2b5850335f/libs/serde_v8/README.md)

> Legacy & not recommended, use `FromV8` trait and macros instead.
>
> — [github.com/denoland/deno/blob/2dd4b99cebf52880ce1a8549fb4bdb2b58503…](https://github.com/denoland/deno/blob/2dd4b99cebf52880ce1a8549fb4bdb2b5850335f/libs/ops/op2/README.md)

</details>
