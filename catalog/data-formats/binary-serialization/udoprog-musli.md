# Müsli (binary serialization)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Binary serialization](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Serde-like binary serialization framework whose packed mode beats bincode 1 by 1.4x-21x; its default storage and wire formats are slower than bincode.

| | |
|---|---|
| **Beats** | bincode 1 through serde (the benchmark's bincode1 group) |
| **Claimed result** | Full-features suite, musli_packed vs bincode1: decode large 36.88μs vs 52.48μs, encode large 10.38μs vs 23.38μs, decode mesh 86.49ns vs 532.48ns, encode mesh 33.67ns vs 700.16ns. musli_storage: decode large 146.17μs, encode large 68.19μs. Packed 1.4x-21x faster, storage 2.8x-2.9x slower on large (ratios derived from page data) |
| **Workload** | Müsli's own full-features criterion suite: encode and decode of primitives, packed, full_enum, large, allocated and mesh test structs, comparing Müsli's modes with bincode 1, bincode 2, postcard, rmp and bitcode through serde. |
| **Metric** | time |
| **Hardware** | Intel Celeron J3455 (the page header says i9-9900K; see caveats) |
| **Measured** | 2025-03-14 |
| **Last commit** | 2026-12-02 |
| **Platforms** | portable; no_std with or without alloc |
| **Install** | cargo add musli --features storage |
| **Links** | [repository](https://github.com/udoprog/musli) · [documentation](https://docs.rs/musli) · [benchmark](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md) |

## Verdict

Like for like it holds: the packed mode (no field tags, fixed-width native-endian integers, preallocated buffer) beats bincode 1 by 1.4x-21x. But musli_storage, which tolerates reordered and missing fields, is slower than bincode 1 in 11 of 12 cases (about 2.8x on the large struct), and the only published run is first-party, from March 2025, on a mislabelled machine.

**Why tier C:** First-party criterion suite with public code (the tools crate), but no rustc version or flags are stated and the published CPU line names a different machine from the one that produced the numbers.

## Use it when

- Both ends are your own code and you can use the packed mode with fixed-width, native-endian options
- You want several encodings (packed, storage, wire, JSON) of the same types from one derive

## Skip it when

- You want Müsli's schema-evolution formats at bincode speed: musli_storage and musli_wire were slower than bincode 1 in nearly every published case
- You need data readable across architectures; the fastest mode uses native byte order
- You want third-party numbers: rust_serialization_benchmark does not include Müsli

## How it is fast

Its own Encode/Decode derives and modes let one type have several encodings. The fast path is a packed mode with fixed-width native-endian integers, no field identifiers, a preallocated output slice, a fixed slab allocator and a zero-sized error context, so encoding mostly copies bytes and error handling compiles away.

## What it costs

- The fast packed mode cannot evolve: no field tags, so adding or reordering fields breaks old data
- Native byte order makes packed data non-portable between architectures
- Uses unsafe in its slice reader and fixed-size buffers

## Problems with the evidence

- The published page's CPU line says i9-9900K, but its numbers are those of the 2025-03-14 run on a Celeron J3455; a 2025-03-15 commit swapped the header and spliced in serde_bincode rows from an earlier i9 run
- Numbers are from March 2025 (Müsli 0.0.12x); the crate is now at 0.2.1 and has not been re-benchmarked publicly
- No rustc version or build flags stated; first-party benchmark, labelled by its author as preliminary
- The fast mode errors instead of growing when the preallocated buffer or slab allocator runs out

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-05</summary>

> If we make every tradeoff in favor of speed Müsli is designed to be the fastest framework out there.
>
> — [github.com/udoprog/musli/blob/4f87ec3017be8e3daa7d8f01b56bd0027bda9…](https://github.com/udoprog/musli/blob/4f87ec3017be8e3daa7d8f01b56bd0027bda94e0/README.md)

> In fact, the `musli_packed` mode in our internal [benchmarks] beat pretty much every framework with these methods.
>
> — [github.com/udoprog/musli/blob/4f87ec3017be8e3daa7d8f01b56bd0027bda9…](https://github.com/udoprog/musli/blob/4f87ec3017be8e3daa7d8f01b56bd0027bda94e0/README.md)

> > The following are the results of preliminary benchmarking and should be > taken with a big grain of 🧂.
>
> — [github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf…](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md)

> | `dec/large/bincode1`[^bincode1] | **52.48μs** ± 46.38ns |
>
> — [github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf…](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md)

> | `dec/large/musli_packed` | **36.88μs** ± 18.67ns |
>
> — [github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf…](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md)

> | `dec/large/musli_storage` | **146.17μs** ± 176.79ns |
>
> — [github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf…](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md)

> | `enc/large/bincode1`[^bincode1] | **23.38μs** ± 21.66ns |
>
> — [github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf…](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md)

> | `enc/large/musli_packed` | **10.38μs** ± 6.50ns |
>
> — [github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf…](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md)

> | `enc/large/musli_storage` | **68.19μs** ± 60.77ns |
>
> — [github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf…](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md)

> | `dec/mesh/bincode1`[^bincode1] | **532.48ns** ± 0.51ns |
>
> — [github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf…](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md)

> | `dec/mesh/musli_packed` | **86.49ns** ± 0.07ns |
>
> — [github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf…](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md)

> | `enc/mesh/bincode1`[^bincode1] | **700.16ns** ± 0.48ns |
>
> — [github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf…](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md)

> | `enc/mesh/musli_packed` | **33.67ns** ± 0.03ns |
>
> — [github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf…](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md)

> **CPU:** Intel(R) Core(TM) i9-9900K CPU @ 3.60GHz 4743MHz
>
> — [github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf…](https://github.com/udoprog/musli/blob/75302209141de810273a42b15d21483af91bf2ab/benchmarks/index.md)

> **CPU:** Intel(R) Celeron(R) CPU J3455 @ 1.50GHz 2196MHz
>
> — [github.com/udoprog/musli/blob/e9e73d10524fc3ff42e84a908df273af6688e…](https://github.com/udoprog/musli/blob/e9e73d10524fc3ff42e84a908df273af6688e2c8/benchmarks/index.md)

> | `dec/large/bincode1`[^bincode1] | **52.48μs** ± 46.38ns |
>
> — [github.com/udoprog/musli/blob/e9e73d10524fc3ff42e84a908df273af6688e…](https://github.com/udoprog/musli/blob/e9e73d10524fc3ff42e84a908df273af6688e2c8/benchmarks/index.md)

</details>
