# vlen (length-prefixed varint, against LEB128)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Varint with the length in the first byte: bulk decode 2.5-14x faster than LEB128 on Apple silicon, byte-for-byte as compact below 2^28.

| | |
|---|---|
| **Beats** | LEB128 varints via the integer-encoding crate, plus prost's protobuf varint, vint64 and stream-vbyte |
| **Claimed result** | Bulk decode of 1,024 u32 (Apple M-series): one-byte values vlen 0.14 µs vs LEB128 1.92 µs vs prost 1.75 µs; random sizes 1.18 µs vs 2.98 µs vs 1.83 µs. Bulk encode, small values 0.14 µs vs 0.77 µs (stream-vbyte 0.51 µs); random sizes 1.63 µs vs 1.78 µs (stream-vbyte 1.08 µs). Single decode 0.58 ns vs 2.01 ns (prost 0.80 ns; vlen validating 0.77 ns) |
| **Workload** | Encoding and decoding 1,024 u32 values with small, periodic mixed and random byte lengths, plus single-value encode/decode |
| **Metric** | time per batch / per value (Criterion medians) |
| **Hardware** | Apple M-series (aarch64) |
| **Last commit** | 2026-08-21 |
| **Platforms** | Any Rust target, no_std; optional NEON/SSE2/wasm-simd128 kernels |
| **Install** | cargo add vlen |
| **Links** | [repository](https://github.com/harrychin/vlen) · [documentation](https://docs.rs/vlen) · [benchmark](https://github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d3c22/README.md) |

## Verdict

Bulk-decoding 1,024 u32 values on an Apple M-series machine, vlen took 0.14 µs for one-byte values against 1.92 µs for LEB128 (integer-encoding) and 1.75 µs for prost, and 1.18 µs against 2.98 µs and 1.83 µs for random sizes (about 1.5-14x, derived from page data). Bulk encode is 1.1-5.5x faster than LEB128, but stream-vbyte encodes random sizes faster and vint64 encodes a single value faster; through the validating API a single decode is level with prost (0.77 ns vs 0.80 ns).

**Why tier C:** First-party; the comparison harness (benches/comparison.rs) and competitor versions are public and losses are reported, but the machine is only 'Apple M-series' and no rustc version is given.

## Use it when

- You control the wire format and decode many integers (indexes, WALs, columnar data)
- Values are mostly small or come in runs of similar size

## Skip it when

- You must interoperate with protobuf/LEB128 data
- Encode-heavy workloads with unpredictably interleaved sizes, where stream-vbyte encodes faster

## How it is fast

The first byte encodes the total length, so a decode is one predictable branch and a fixed-width load instead of a loop over continuation bits; bulk functions detect runs of equal-length values and process them with SWAR (or SIMD with the simd feature).

## What it costs

- New wire format; caps u64 at 9 bytes where LEB128 needs 10

## Problems with the evidence

- Single machine (Apple M-series), single run
- Not wire-compatible with LEB128

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> | bulk encode, small values | **0.14 µs** | 0.77 µs | 0.90 µs | 1.93 µs | 0.51 µs | | bulk encode, mixed sizes  | **0.82 µs** | 1.48 µs | 1.86 µs | 2.40 µs | 0.98 µs | | bulk encode, random sizes | 1.63 µs | 1.78 µs | 2.70 µs | 2.99 µs | **1.08 µs** | | single decode (4-byte value) | **0.58 ns** | 2.01 ns | 0.80 ns | 2.36 ns | – |
>
> — [github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d…](https://github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d3c22/README.md)

> | Benchmark (1,024 u32) | vlen | LEB128 | prost | vint64 | stream-vbyte |
>
> — [github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d…](https://github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d3c22/README.md)

> through the validating slice API — the same work the other crates always do — vlen measures 0.77 ns decode / 1.58 ns encode, level with prost's validating decode (0.80 ns).
>
> — [github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d…](https://github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d3c22/README.md)

> <text x="0" y="40" class="t2" font-size="12.5">benches/comparison.rs &#183; each codec through its fastest in-memory API &#183; Apple M-series &#183; criterion medians</text>
>
> — [github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d…](https://github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d3c22/assets/benchmarks-light.svg)

> <text x="0" y="76" class="t1" font-size="13.5" font-weight="600">Small values (all one-byte)</text> <text x="128" y="104.0" class="t2" font-size="12.5" text-anchor="end">vlen</text> <path d="M140,92.0 h26 a4,4 0 0 1 4,4 v8 a4,4 0 0 1 -4,4 h-26 z" fill="#2a78d6"/> <text x="178" y="104.0" class="t1" font-size="12.5" font-weight="600">0.14 µs</text> <text x="128" y="128.0" class="t2" font-size="12.5"…
>
> — [github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d…](https://github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d3c22/assets/benchmarks-light.svg)

> <text x="0" y="420" class="t1" font-size="13.5" font-weight="600">Random sizes (unpredictable)</text> <text x="128" y="448.0" class="t2" font-size="12.5" text-anchor="end">vlen</text> <path d="M140,436.0 h246 a4,4 0 0 1 4,4 v8 a4,4 0 0 1 -4,4 h-246 z" fill="#2a78d6"/> <text x="398" y="448.0" class="t1" font-size="12.5" font-weight="600">1.18 µs</text> <text x="128" y="472.0" class="t2" font-size="…
>
> — [github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d…](https://github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d3c22/assets/benchmarks-light.svg)

> //! - `leb128`: LEB128 via the `integer-encoding` crate
>
> — [github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d…](https://github.com/harrychin/vlen/blob/aba817c0edd3085ac4f19efefd59a4ef5b8d3c22/benches/comparison.rs)

</details>
