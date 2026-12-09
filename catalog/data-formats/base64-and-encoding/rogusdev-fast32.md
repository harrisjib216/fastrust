# fast32 (base32/base64 for integers, UUIDs and bytes)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Base64, hex and encoding](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Integer-aware Crockford base32/base64 claiming 15-100% over crockford and data-encoding, without published numbers.

| | |
|---|---|
| **Beats** | crockford 1.2 for integer base32, data-encoding 2.5 for raw bytes, base32 0.4 |
| **Claimed result** | 65-100%+ faster than crockford decoding u64s, 15-50%+ encoding; 35-40% faster than data-encoding on raw bytes; the older base-thirty-two crate about 3x slower |
| **Workload** | Encoding and decoding u64 values and byte arrays (cmp/benches/comparisons.rs) |
| **Metric** | time (percentages only) |
| **Last commit** | 2025-10-10 |
| **Platforms** | Any |
| **Install** | cargo add fast32 |
| **Links** | [repository](https://github.com/rogusdev/fast32) · [documentation](https://docs.rs/fast32) · [benchmark](https://github.com/rogusdev/fast32/blob/4503ede3603c7b57d8f3fcb91551e609ac805e47/README.md) |

## Verdict

The README reports only percentage ranges 'on my machine': 65-100%+ faster than crockford decoding u64s, 15-50%+ faster encoding, and 35-40% faster than data-encoding on raw bytes. The comparison benches are in the repository, but no results, machine or toolchain are published, so the size of the gain cannot be checked.

**Why tier D:** First-party directional percentages without numbers, hardware or date.

## Use it when

- Short, readable base32 identifiers for u64/u128/UUID values

## Skip it when

- You need a measured speed advantage; none is published

## How it is fast

Encodes integers directly as numbers rather than as byte arrays, with fixed small sizes known up front.

## What it costs

- Integer encoding differs from RFC 4648 byte encoding of the same value

## Problems with the evidence

- Percent ranges only, from the author's machine
- No hardware, toolchain or date

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> about 65-100%+ faster than the closest [alternative](https://github.com/archer884/crockford) for decoding u64s, and ~15-50%+ faster for encoding u64s
>
> — [github.com/rogusdev/fast32/blob/4503ede3603c7b57d8f3fcb91551e609ac8…](https://github.com/rogusdev/fast32/blob/4503ede3603c7b57d8f3fcb91551e609ac805e47/README.md)

> It is also ~35-40% faster on decoding and encoding raw bytes vs the closest [other alternative](https://github.com/ia0/data-encoding)
>
> — [github.com/rogusdev/fast32/blob/4503ede3603c7b57d8f3fcb91551e609ac8…](https://github.com/rogusdev/fast32/blob/4503ede3603c7b57d8f3fcb91551e609ac805e47/README.md)

> that is generally about 3x slower than this crate
>
> — [github.com/rogusdev/fast32/blob/4503ede3603c7b57d8f3fcb91551e609ac8…](https://github.com/rogusdev/fast32/blob/4503ede3603c7b57d8f3fcb91551e609ac805e47/README.md)

</details>
