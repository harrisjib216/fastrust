# obj-pool

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Object pools and concurrent slabs](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Typed object arena with 4-byte NonZeroU32 handles; inserts and slot reuse take roughly half slab's time in its own benchmark, with reads and iteration tied.

| | |
|---|---|
| **Beats** | slab 0.4 |
| **Claimed result** | Insert: 95.5 µs vs 206 µs at 100 000 (obj-pool −54%), −37% at 100; remove + reinsert: 132 ns vs 254 ns at 100 (−48%), 147 µs vs 237 µs at 100 000 (−38%); get and iterate: tie (46.5 µs vs 50.3 µs, −8%, at 100 000 for get) |
| **Workload** | Inserting N usize values into a pool created with capacity N; reading all slots; removing and reinserting; iterating with about a third of slots vacant; N from 100 to 100 000 |
| **Metric** | median time per operation over the collection (criterion) |
| **Hardware** | Apple M-series (aarch64), model not stated |
| **Toolchain** | optimized build (cargo bench); rustc version not stated |
| **Measured** | 2026 |
| **Last commit** | 2026-06-10 |
| **Platforms** | Any |
| **Install** | cargo add obj-pool |
| **Links** | [repository](https://github.com/artemshein/obj-pool) · [documentation](https://docs.rs/obj-pool) · [benchmark](https://github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b64154f1bf/README.md) |

## Verdict

In the project's criterion comparison, inserting into a pre-sized pool took 37-54% less time than slab and remove-plus-reinsert 38-52% less, while get and iteration were ties. The README attributes this to 4-byte free-list links, but with usize payloads as benchmarked both entry types are 16 bytes, so the cause is more likely the simpler insert path; the numbers themselves are first-party on one unnamed Apple machine.

**Why tier C:** First-party criterion benchmark in the repo (benches/comparison.rs) on Apple M-series with the model and rustc version not stated.

## Use it when

- You build graphs or trees with index handles and insert or recycle slots often
- You want 4-byte handles where Option<handle> has no overhead

## Skip it when

- You need more than about 4 billion live slots (u32 ids)
- Your workload is mostly lookups and iteration, where it ties with slab

## How it is fast

Slots are a Vec of occupied or vacant entries with a u32 free list; ObjId is a NonZeroU32 so Option<ObjId> stays 4 bytes, and release builds skip the debug-mode cross-pool masking.

## What it costs

- 32-bit ids cap pool size
- Debug builds mix a per-pool offset into ids

## Problems with the evidence

- The README's cache-footprint explanation does not hold for the benchmarked usize payloads, where both entry types are the same size
- One unnamed Apple machine, no rustc version

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-09</summary>

> Measured on Apple M-series (aarch64), optimized build (`cargo bench`).
>
> — [github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b…](https://github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b64154f1bf/README.md)

> | 100 | 122 ns | 194 ns | **obj-pool −37%** |
>
> — [github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b…](https://github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b64154f1bf/README.md)

> | 100 000 | 95.5 µs | 206 µs | **obj-pool −54%** |
>
> — [github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b…](https://github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b64154f1bf/README.md)

> | 100 000 | 46.5 µs | 50.3 µs | **obj-pool −8%** |
>
> — [github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b…](https://github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b64154f1bf/README.md)

> | 100 | 132 ns | 254 ns | **obj-pool −48%** |
>
> — [github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b…](https://github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b64154f1bf/README.md)

> | 1 000 | 1.05 µs | 2.21 µs | **obj-pool −52%** |
>
> — [github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b…](https://github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b64154f1bf/README.md)

> | 100 000 | 147 µs | 237 µs | **obj-pool −38%** |
>
> — [github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b…](https://github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b64154f1bf/README.md)

> | 100 000 | 47.3 µs | 47.0 µs | tie |
>
> — [github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b…](https://github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b64154f1bf/README.md)

> let mut slab = Slab::with_capacity(n);                 for i in 0..n {                     slab.insert(i);
>
> — [github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b…](https://github.com/artemshein/obj-pool/blob/c35bbff2c4d99055ce9ce2cffe45e2b64154f1bf/benches/comparison.rs)

</details>
