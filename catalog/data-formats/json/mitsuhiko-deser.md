# deser

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [JSON](README.md)</sub>

**Tier A** (reproducible public benchmark) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Experimental serde alternative: much faster YAML and TOML reading and faster release builds, but not faster than serde_json for JSON.

| | |
|---|---|
| **Beats** | serde with serde_json for JSON; ciborium (CBOR), rmp-serde (MessagePack), serde-saphyr (YAML) and toml for the other formats |
| **Claimed result** | Geometric mean over the 15 datasets, deser time / serde time (below 1 = deser faster): JSON de 1.08x (0.66x-1.52x), ser 0.97x (0.32x-1.92x); CBOR 0.77x / 1.33x; MessagePack 1.43x / 1.33x; YAML 0.28x / 0.56x; TOML 0.51x / 1.00x. Twitter JSON: de 406.2 us vs serde_json 384.7 us, ser 162.0 us vs 207.6 us. Release build of a library with 100 derived structs and 100 enums: 3.18s vs 7.06s with serde (2.2 times as fast) |
| **Workload** | Deserialize into typed structs and serialize 15 datasets (twitter, canada, citm-catalog, github, kubernetes, cargo manifests and others) in each format, 10 rounds, built with one codegen unit; compile times for a generated library of 100 structs and 100 enums |
| **Metric** | time ratio deser/serde (geometric mean over datasets); wall-clock build time |
| **Hardware** | Apple M5 Max |
| **Toolchain** | Rust 1.99, release profile with one codegen unit |
| **Last commit** | 2026-11-28 |
| **Platforms** | Any Rust target (MSRV 1.88) |
| **Install** | cargo add deser deser-json (one crate per format) |
| **Links** | [repository](https://github.com/mitsuhiko/deser) · [documentation](https://docs.rs/deser) · [benchmark](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/benchmark/README.md) |

## Verdict

deser is not faster than serde_json at runtime. Over 15 datasets its JSON deserialization is 1.08x serde_json's time (0.66x-1.52x), and the author's post says reading is about 10% slower on average. JSON serialization is on par (0.97x). The clear runtime wins are against slower serde format crates: YAML deserialization at 0.28x and TOML at 0.51x. MessagePack is 1.43x slower to read, and CBOR and MessagePack 1.33x slower to write. The solid gain is build time: release builds of derived code are 2.2 times as fast as with serde.

**Why tier A:** Runnable harness in the repository, with hardware (Apple M5 Max), toolchain (Rust 1.99), the exact command and codegen settings stated, and every dataset's result published; run by the author.

## Use it when

- Release build time of many derived types is a bottleneck
- YAML or TOML parsing speed matters and serde-saphyr or toml is the alternative

## Skip it when

- JSON throughput is the goal: serde_json is as fast or faster on average
- MessagePack or CBOR serialization speed matters
- You need serde's ecosystem of format crates and derive compatibility

## How it is fast

It is not built for runtime speed: per the author, the design relies on dynamic dispatch and heap-allocated sinks and emitters, which costs runtime. Because derived code is not monomorphized for every format, it generates less LLVM IR than serde (266k vs 394k lines for 100 types), so release builds of derived code are faster. The YAML and TOML wins come from its format implementations rather than the architecture, the author says.

## What it costs

- Larger binaries than serde ('binary bloat is quite a bit worse', per the author)
- Uses unsafe code to make the design work
- Experimental API, 0.x releases; not compatible with serde-based format crates

## Problems with the evidence

- Run by the author on one machine; code alignment moves some benchmarks by 5%-15% between unrelated changes, per the README
- The pi coding-agent session benchmarks where deser JSON wins (0.71x and 0.72x) are excluded from the geometric means
- Clean builds are slower than with miniserde, and the fixed binary-size cost is higher

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-09</summary>

> on an Apple M5 Max with Rust 1.99. Ratios are deser/serde, below 1 deser is faster.
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/benchmark/README.md)

> The geometric mean over the 15 datasets, with the best and the worst one:
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/benchmark/README.md)

> | JSON | 1.08x | 0.66x-1.52x | 0.97x | 0.32x-1.92x |
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/benchmark/README.md)

> | CBOR | 0.77x | 0.53x-1.29x | 1.33x | 1.03x-1.83x |
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/benchmark/README.md)

> | MessagePack | 1.43x | 0.89x-2.74x | 1.33x | 0.99x-1.77x |
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/benchmark/README.md)

> | YAML | 0.28x | 0.21x-0.39x | 0.56x | 0.24x-1.13x |
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/benchmark/README.md)

> | TOML | 0.51x | 0.40x-0.81x | 1.00x | 0.74x-1.55x |
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/benchmark/README.md)

> | deser-json | 406.2 us | 162.0 us |
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/benchmark/README.md)

> | serde_json | 384.7 us | 207.6 us |
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/benchmark/README.md)

> A library with 100 structs (eight fields, one of them nested) and 100 enums which are all read and written as JSON
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/compile-times/README.md)

> | serde | 0.34s | 0.42s | 7.06s |
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/compile-times/README.md)

> | deser | 0.38s | 0.51s | 3.18s |
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/compile-times/README.md)

> * Release builds of derived code are 2.2 times as fast as with serde
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/compile-times/README.md)

> deser generates 266k lines of LLVM IR (`cargo llvm-lines`) for the 100 types (serde 394k, miniserde 126k).
>
> — [github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b69…](https://github.com/mitsuhiko/deser/blob/c0cc88752c1ef516b44c85c101539174b6994e0f/compile-times/README.md)

> Deser reads somewhere between 33% faster and 60% slower than serde_json depending on the data. On average it's about 10% slower for reading.
>
> — [lucumr.pocoo.org/2026/9/29/deser/](https://lucumr.pocoo.org/2026/9/29/deser/)

> The design relies on dynamic dispatch and on sinks and emitters that live on the heap, and that has considerable runtime overhead.
>
> — [lucumr.pocoo.org/2026/9/29/deser/](https://lucumr.pocoo.org/2026/9/29/deser/)

> For YAML and TOML it’s noticeably faster than the Serde based crates, but that is more about the format implementations than the architecture.
>
> — [lucumr.pocoo.org/2026/9/29/deser/](https://lucumr.pocoo.org/2026/9/29/deser/)

> While Deser’s compile times are a bit better than Serde’s, the binary bloat is quite a bit worse and the runtime performance is mixed.
>
> — [lucumr.pocoo.org/2026/9/29/deser/](https://lucumr.pocoo.org/2026/9/29/deser/)

</details>
