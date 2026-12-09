# data-rw (binary serializer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> bincode-like serde format and byte buffer that round-trips a six-character string about 1.35x faster than bincode 1.3 in its one published microbenchmark.

| | |
|---|---|
| **Beats** | bincode 1.3 (also serde_json and rmp-serde) |
| **Claimed result** | "123123" round trip x1000: data-rw 53,023 ns vs bincode 71,520 ns (1.35x, derived from page data), rmp 78,455 ns (1.48x, derived from page data), json 91,993 ns (1.73x, derived from page data) |
| **Workload** | Serialize the string "123123" through serde into a fresh buffer and deserialize it back as &str, 1,000 times per iteration |
| **Metric** | time per 1,000 round trips |
| **Last commit** | 2023-09-06 |
| **Platforms** | Any Rust target |
| **Install** | cargo add data-rw |
| **Links** | [repository](https://github.com/luyikk/buffer) · [documentation](https://docs.rs/data-rw) · [benchmark](https://github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301929/README.md) |

## Verdict

The README's only head-to-head serializes and deserializes the six-byte string "123123" 1,000 times: data-rw 53,023 ns against bincode 71,520 ns, rmp-serde 78,455 ns and serde_json 91,993 ns. One tiny string says little about structs or bulk data, the posted output is libtest format while the bench file in the repository is now criterion (whose struct benchmarks are not reported), and no hardware is given. The crate has not changed since September 2023.

**Why tier C:** First-party benchmark code in the repository; README output predates the current harness; no hardware or toolchain.

## Use it when

- You want a combined manual read/write buffer and serde format for a custom network protocol

## Skip it when

- You need evidence on real message types: only a 6-byte string is benchmarked
- Interop with other languages or a documented wire format matters

## How it is fast

Writes fixed-width and varint fields straight into a Vec-backed buffer and deserializes &str by borrowing from it, with no intermediate structures.

## What it costs

- Custom wire format with no spec or cross-language support

## Problems with the evidence

- Single 6-byte string payload
- README output is from an older libtest harness than the criterion file now in the repo
- No hardware stated

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> ## Similar to bincode, but beyond the performance of bincode
>
> — [github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301…](https://github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301929/README.md)

> test bench_str           ... bench:      53,023 ns/iter (+/- 770)     data-rw
>
> — [github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301…](https://github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301929/README.md)

> test bench_str_bincode   ... bench:      71,520 ns/iter (+/- 1,558)
>
> — [github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301…](https://github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301929/README.md)

> test bench_str_json      ... bench:      91,993 ns/iter (+/- 1,074)
>
> — [github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301…](https://github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301929/README.md)

> test bench_str_rmp       ... bench:      78,455 ns/iter (+/- 1,333)
>
> — [github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301…](https://github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301929/README.md)

> let buff = bincode::serialize("123123").unwrap();         let v: &str = bincode::deserialize(&buff).unwrap();
>
> — [github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301…](https://github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301929/benches/bench.rs)

> let size: usize = 1000;
>
> — [github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301…](https://github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301929/benches/bench.rs)

> bincode = "1.3.3"
>
> — [github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301…](https://github.com/luyikk/buffer/blob/7a2e1044e1252173fbd29356d457e96edb301929/Cargo.toml)

</details>
