# bs64 (SIMD Base64 encoding and decoding)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> AVX2 Base64 codec about 5-6x faster than the base64 crate on one 2023 laptop benchmark.

| | |
|---|---|
| **Beats** | The base64 crate 0.21 and data-encoding 2.3 |
| **Claimed result** | Encode: bs64::encode() 4813.70 MB/s (encode_mut 6579.17) vs base64 748.02 and data_encoding 858.51; decode: 3899.26 MB/s vs base64 761.68 and data_encoding 647.33; fallback 944.18 / 837.17 MB/s |
| **Workload** | Encoding and decoding 100k-byte random inputs, 10,000 iterations |
| **Metric** | throughput (MB/s) |
| **Hardware** | Intel Core i7-1065G7 |
| **Measured** | 2023-10 |
| **Last commit** | 2024-04-15 |
| **Platforms** | x86-64 with AVX2 (runtime detection), scalar fallback elsewhere |
| **Install** | cargo add bs64 |
| **Links** | [repository](https://github.com/ozgb/bs64) · [documentation](https://docs.rs/bs64) · [benchmark](https://github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/README.md) |

## Verdict

On an i7-1065G7, the AVX2 path (a port of Lemire's fastbase64) encodes at 4,813.70 MB/s against 748.02 for base64 (about 6.4x) and decodes at 3,899.26 against 761.68 (about 5.1x), derived from page data; the scalar fallback is only slightly faster than base64. The result is plausible for an AVX2 codec, but it is a 2023 snapshot against base64 0.21 with no toolchain, and the crate has not changed since April 2024.

**Why tier C:** First-party; the comparison harness is in the crate (cli feature) and the CPU is named, but no toolchain or date.

## Use it when

- Bulk standard Base64 on x86-64 CPUs with AVX2

## Skip it when

- You need URL-safe, MIME or other alphabets and options (not yet supported)
- Non-x86 targets, where only the fallback runs

## How it is fast

Ports the AVX2 kernels of Lemire's fastbase64 with runtime feature detection, and a Chromium-style lookup-table fallback written to auto-vectorize.

## What it costs

- Lookup tables assume large caches; fewer encoding options than base64

## Problems with the evidence

- 2023 snapshot against base64 0.21; no toolchain or date in the README
- Version 0.1.2, unchanged since April 2024
- README TODO still lists integration tests and standards compliance

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> Ran using 100k inputs, 10000 iterations on an Intel® Core™ i7-1065G7. Comparisons are made against [base64](https://crates.io/crates/base64) and [data-encoding](https://crates.io/crates/data-encoding) crates.
>
> — [github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/…](https://github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/README.md)

> |🚀 **bs64::encode()**    | 4813.70
>
> — [github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/…](https://github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/README.md)

> |🚀 **bs64::encode_mut()**| 6579.17
>
> — [github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/…](https://github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/README.md)

> |🚀 **bs64 fallback**         | 944.18
>
> — [github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/…](https://github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/README.md)

> |data_encoding         | 858.51
>
> — [github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/…](https://github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/README.md)

> |base64                | 748.02
>
> — [github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/…](https://github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/README.md)

> | 🚀 **bs64::decode()**     | 3899.26       |
>
> — [github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/…](https://github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/README.md)

> | 🚀 **bs64 fallback**          | 837.17        |
>
> — [github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/…](https://github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/README.md)

> | data_encoding          | 647.33        |
>
> — [github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/…](https://github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/README.md)

> | base64                 | 761.68        |
>
> — [github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/…](https://github.com/ozgb/bs64/blob/ef033b373cb08d76808da9242fe57e89b2eff002/README.md)

</details>
