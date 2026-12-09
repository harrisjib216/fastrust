# fchashmap (fixed-capacity no_std hash map)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Robin Hood fixed-capacity no_std hash map said to be about 10% faster than heapless's FnvIndexMap on a Cortex-M4, with the evidence only in charts.

| | |
|---|---|
| **Beats** | heapless 0.7's FnvIndexMap (the usual fixed-capacity no_std map) |
| **Claimed result** | about 10% faster than FnvIndexMap, almost 200 bytes bigger (README); timings only in charts. |
| **Workload** | Insert, get and remove at increasing fill levels on a Cortex-M4F (STM32F3 at 72 MHz) |
| **Metric** | cycles or time per operation (charts) |
| **Hardware** | STM32F3 (Cortex-M4F) at 72 MHz |
| **OS** | bare metal |
| **Measured** | 2021-05 |
| **Last commit** | 2021-05-16 |
| **Platforms** | no_std, any target |
| **Install** | cargo add fchashmap |
| **Links** | [repository](https://github.com/Simsys/fchashmap) · [documentation](https://docs.rs/fchashmap) · [benchmark](https://github.com/Simsys/fchashmap/blob/3a4e620031e56af80e8815792f03395f12c2bba7/readme.md) |

## Verdict

The only comparison is one sentence, 'about 10% faster than FnvIndexMap', backed by two timing charts (images) from a 72 MHz STM32F3, with the Python plotting scripts but no published numbers or Rust benchmark harness. The crate was written and last touched on a single day in May 2021, against heapless 0.7, and adds about 200 bytes of code size.

**Why tier D:** Directional claim in prose with the measurements only in chart images; first-party.

## Use it when

- You already depend on it in a no_std project and its API fits

## Skip it when

- New no_std code: heapless's IndexMap is maintained and the measured gap is small
- Maps filled past about 80%, where the README shows performance falling off

## How it is fast

Robin Hood open addressing with backward-shift deletion over a const-generic array, 8 bytes of metadata per entry and hash32 hashing, close to what FnvIndexMap does.

## What it costs

- About 200 bytes more code than FnvIndexMap
- Capacity fixed at compile time

## Problems with the evidence

- Numbers only in chart images; no Rust benchmark code published
- Compared against heapless 0.7; heapless has had several releases since
- Capacity limited to 32768 and must be a power of two

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> FcHashMap is unfortunately almost 200 bytes bigger but still about 10% faster than FnvIndexMap.
>
> — [github.com/Simsys/fchashmap/blob/3a4e620031e56af80e8815792f03395f12…](https://github.com/Simsys/fchashmap/blob/3a4e620031e56af80e8815792f03395f12c2bba7/readme.md)

> The following diagram shows the timing behavior on a Cortex M4f system (STM32F3) at 72 MHz.
>
> — [github.com/Simsys/fchashmap/blob/3a4e620031e56af80e8815792f03395f12…](https://github.com/Simsys/fchashmap/blob/3a4e620031e56af80e8815792f03395f12c2bba7/readme.md)

> The maximum capacity is limited to 32768 entries
>
> — [github.com/Simsys/fchashmap/blob/3a4e620031e56af80e8815792f03395f12…](https://github.com/Simsys/fchashmap/blob/3a4e620031e56af80e8815792f03395f12c2bba7/readme.md)

</details>
