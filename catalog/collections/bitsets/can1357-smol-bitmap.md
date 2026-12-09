# smol_bitmap (inline-storage bitmap, against bitvec)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Bitsets and bit vectors](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> 16-byte bitmap that keeps up to 127 bits inline: 2-6x faster than bitvec for small sets and on iteration, slightly slower at random access on larger ones.

| | |
|---|---|
| **Beats** | bitvec 1.0's BitVec |
| **Claimed result** | Creation, 100 bits 2.6ns vs 15.7ns (6.0x faster); set bit, 100 bits 12.8ns vs 28.3ns (2.2x) but 1000 bits 132.6ns vs 97.2ns (BitVec 1.4x faster); iteration, 100 bits 19.3ns vs 71.9ns (3.7x); count ones, 10000 bits 17.4ns vs 11.1ns (BitVec 1.6x faster) |
| **Workload** | Creating bitmaps, setting and getting bits, iterating a sparse (every 10th bit) bitmap and counting ones at 100, 1,000 and 10,000 bits |
| **Metric** | time per operation (Criterion) |
| **Last commit** | 2025-10-20 |
| **Platforms** | Any Rust target; no_std |
| **Install** | cargo add smol_bitmap |
| **Links** | [repository](https://github.com/can1357/smol_bitmap) · [documentation](https://docs.rs/smol_bitmap) · [benchmark](https://github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad89a1d3a07/README.md) |

## Verdict

SmolBitmap wins clearly where it stores bits inline (up to 127 bits: 6.0x faster creation, 2.2x faster set, 3.7x faster sparse iteration) and on iteration generally, but at 1,000 and 10,000 bits BitVec was 1.2-1.4x faster to set and get bits and 1.6x faster to count ones at 10,000. It is a small-bitmap optimisation, not a general speedup, and it was measured against bitvec rather than the usual fixedbitset.

**Why tier C:** First-party Criterion comparison with the bench file in the repository; no CPU, OS or rustc version.

## Use it when

- Many small bitsets (flags, small-id sets) where allocation and memory per set matter
- Iterating sparse bitmaps

## Skip it when

- Large bitmaps dominated by random get/set, where bitvec was faster
- You need bit-level slicing and ordering control, which bitvec provides

## How it is fast

Up to 127 bits live directly in the 16-byte struct with no heap allocation, and iteration skips empty words; past that it spills to a Vec<u64>.

## What it costs

- Size-dependent behaviour: inline below 128 bits, heap Vec<u64> above

## Problems with the evidence

- No hardware stated
- Not compared with fixedbitset

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Performance comparison with `bitvec` (lower is better):
>
> — [github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad…](https://github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad89a1d3a07/README.md)

> | **Creation**    | 100 bits   | 2.6ns      | 15.7ns  | **SmolBitmap** (6.0x faster) |
>
> — [github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad…](https://github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad89a1d3a07/README.md)

> | **Set bit**     | 100 bits   | 12.8ns     | 28.3ns  | **SmolBitmap** (2.2x faster) | |                 | 1000 bits  | 132.6ns    | 97.2ns  | BitVec (1.4x faster)         | |                 | 10000 bits | 163.8ns    | 138.8ns | BitVec (1.2x faster)         |
>
> — [github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad…](https://github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad89a1d3a07/README.md)

> |                 | 1000 bits  | 648ns      | 535ns   | BitVec (1.2x faster)         |
>
> — [github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad…](https://github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad89a1d3a07/README.md)

> | **Iteration** ² | 100 bits   | 19.3ns     | 71.9ns  | **SmolBitmap** (3.7x faster) |
>
> — [github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad…](https://github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad89a1d3a07/README.md)

> |                 | 10000 bits | 17.4ns     | 11.1ns  | BitVec (1.6x faster)         |
>
> — [github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad…](https://github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad89a1d3a07/README.md)

> - **Inline Storage** (≤127 bits): Stored directly in 16 bytes, no heap allocation
>
> — [github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad…](https://github.com/can1357/smol_bitmap/blob/9973b4266ee57bf432beebfe5538cad89a1d3a07/README.md)

</details>
