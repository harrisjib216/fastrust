# ark-ff-optimized (Goldilocks prime field for arkworks)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Crypto and hashing](../README.md) › [Blockchain clients, EVMs and Ethereum tooling](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Drop-in arkworks field for the Goldilocks prime 2^64 - 2^32 + 1, about 1.5x faster multiplication and 2x faster inversion than arkworks' generic Montgomery field.

| | |
|---|---|
| **Beats** | arkworks' generic Montgomery field (ark_ff::Fp64<MontBackend>) for the same prime p = 2^64 - 2^32 + 1 |
| **Claimed result** | Specialized vs Generic: sum of products of size 2 7.34 ns vs 18.04 ns (2.46x faster); inverse 283.87 ns vs 556.74 ns (1.96x); multiplication 4.03 ns vs 6.15 ns (1.53x); square 4.88 ns vs 5.60 ns (1.15x); addition 3.79 ns vs 4.11 ns (1.08x); double 4.32 ns vs 4.13 ns (1.04x slower) |
| **Workload** | arkworks' field benchmark templates (arithmetic, inversion, square roots, serialization) for the 64-bit Goldilocks prime used by Polygon Miden and Plonky2 |
| **Metric** | time per operation (criterion) |
| **Hardware** | Apple M1 Max |
| **Measured** | 2022-09 |
| **Last commit** | 2023-05-16 |
| **Platforms** | Any Rust target |
| **Install** | cargo add ark-ff-optimized |
| **Links** | [repository](https://github.com/andrewmilson/optimized-fields) · [documentation](https://docs.rs/ark-ff-optimized) · [benchmark](https://github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded540eac5bddf01212e44/README.md) |

## Verdict

On the same prime, the specialized field beats arkworks' generic Montgomery implementation on all but one operation in its table: 2.46x on a sum of products, 1.96x on inversion, 1.53x on multiplication, and 1.08x to 1.09x on addition, subtraction and negation; doubling is 1.04x slower.

**Why tier C:** First-party; the criterion bench is public and names the machine, but not the toolchain.

## Use it when

- arkworks 0.4 code that does heavy arithmetic in the Goldilocks field

## Skip it when

- You need another prime: only this field (plus an experimental 31-bit one) is implemented
- You are on arkworks 0.5: the crate targets ark-ff 0.4

## How it is fast

It exploits the special form of p = 2^64 - 2^32 + 1: reduction is a few shifts and subtractions instead of a generic Montgomery step (code adapted from EcGFp5 and Winterfell).

## Problems with the evidence

- Measured in September 2022 on one Apple M1 Max
- The repository has had no commits since May 2023

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> | **`Sum of products of size 2`**          | `18.04 ns`  | `7.34 ns` (🚀 **2.46x faster**)   |
>
> — [github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded…](https://github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded540eac5bddf01212e44/README.md)

> | **`Inverse`**                            | `556.74 ns` | `283.87 ns` (🚀 **1.96x faster**) |
>
> — [github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded…](https://github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded540eac5bddf01212e44/README.md)

> | **`Multiplication`**                     | `6.15 ns`   | `4.03 ns` (🚀 **1.53x faster**)   |
>
> — [github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded…](https://github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded540eac5bddf01212e44/README.md)

> | **`Square`**                             | `5.60 ns`   | `4.88 ns` (✅ **1.15x faster**)   |
>
> — [github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded…](https://github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded540eac5bddf01212e44/README.md)

> | **`Addition`**                           | `4.11 ns`   | `3.79 ns` (✅ **1.08x faster**)   |
>
> — [github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded…](https://github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded540eac5bddf01212e44/README.md)

> | **`Double`**                             | `4.13 ns`   | `4.32 ns` (❌ **1.04x slower**)   |
>
> — [github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded…](https://github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded540eac5bddf01212e44/README.md)

> _Benchmarked on an M1 Max.
>
> — [github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded…](https://github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded540eac5bddf01212e44/README.md)

> pub type Generic = ark_ff::Fp64<ark_ff::MontBackend<FpParams, 1>>;
>
> — [github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded…](https://github.com/andrewmilson/optimized-fields/blob/bd96c40bf55587f125ded540eac5bddf01212e44/benches/fp64.rs)

</details>
