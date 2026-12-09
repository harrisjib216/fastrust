# OffHeap (off-heap Node.js cache in Rust through napi-rs)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [In-memory caches](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (napi-rs) with a JavaScript API` · `MIT OR Apache-2.0` · 🟢 active

> Off-heap Rust cache for Node: shorter worst-case GC pauses for very large caches, but 8x slower per operation than lru-cache; its 1.38x win needs forced GCs.

| | |
|---|---|
| **Beats** | lru-cache (the standard in-heap JavaScript LRU cache for Node.js) |
| **Claimed result** | 500,000 keys, 1,000,000 operations against lru-cache: total 14,320 ms vs 10,355 ms (1.38x faster overall), total GC pause 12,886.2 ms vs 851.3 ms (15.1x less), worst pause 274.4 ms vs 14.1 ms (19.4x shorter); average cache latency 1.1 μs for lru-cache vs 9.2 μs for OffHeap |
| **Workload** | gc_pressure_child.js: 500,000 cached ~500-byte objects, then 1,000,000 random gets with 10% sets, request garbage every 200 operations and a forced global.gc() every 10,000 operations; OffHeap configured with an L1 of 10,000 entries and LZ4 compression |
| **Metric** | total time, GC pause time, per-operation latency |
| **Toolchain** | Rust through napi-rs with mimalloc and lz4_flex |
| **Last commit** | 2026-10-27 |
| **Platforms** | Node.js on the platforms with prebuilt napi binaries |
| **Install** | npm install offheap |
| **Links** | [repository](https://github.com/ryangustav/OffHeap) · [benchmark](https://github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b5955744d2dd/README.md) |

## Verdict

The headline '1.38x faster overall' and '15.1x less time in GC' come from a test that calls global.gc() every 10,000 operations, 100 forced full collections that must scan lru-cache's 500,000 live entries on the V8 heap; that is where lru-cache's 12.9 s of GC pause comes from. Per operation lru-cache was faster, 1.1 us against 9.2 us average, and the README itself says a plain Map or JS LRU is faster for caches under about 50 MB. The real benefit is shorter worst-case pauses for very large caches, not speed.

**Why tier C:** First-party; the benchmark scripts are in the repository but no hardware, Node.js version or date is given, and the headline test forces full garbage collections.

## Use it when

- Caches holding hundreds of thousands of objects where GC pauses hurt tail latency
- Sharing one cache between worker_threads without postMessage cloning

## Skip it when

- Caches under about 50 MB or latency-sensitive per-operation lookups: lru-cache or a Map is faster
- You want a faster cache rather than shorter GC pauses

## How it is fast

Entries are serialized into native Rust memory (mimalloc, optional LZ4) outside the V8 heap, so V8's collector has fewer live objects to trace; every get and set pays a napi boundary crossing and (de)serialization.

## What it costs

- Values are serialized on every set and deserialized on every get
- Native dependency

## Problems with the evidence

- The headline test forces a full GC every 10,000 operations, inflating the in-heap cache's GC cost
- No hardware or Node.js version given
- OffHeap ran with compression and an L1 tier; lru-cache ran with defaults

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> If your Node.js application caches only small amounts of data (under 50 MB) of tiny objects, a pure JavaScript Map or simple JS LRU cache will be faster.
>
> — [github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b595…](https://github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b5955744d2dd/README.md)

> ### 1. V8 GC Latency Pressure Test (500,000 Keys, 1,000,000 Operations)
>
> — [github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b595…](https://github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b5955744d2dd/README.md)

> | **Total Duration** | 14,320 ms | 10,355 ms | **OffHeap is 1.38x faster overall** |
>
> — [github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b595…](https://github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b5955744d2dd/README.md)

> | **Average Cache Latency** | **1.1 μs** | **9.2 μs** | FFI boundary + LZ4 decompression |
>
> — [github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b595…](https://github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b5955744d2dd/README.md)

> | **Total V8 GC Pause Duration**| **12,886.2 ms** (12.8s) | **851.3 ms** (0.85s) | **OffHeap spends 15.1x less time in GC** |
>
> — [github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b595…](https://github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b5955744d2dd/README.md)

> | **Worst Single GC STW Stop** | **274.4 ms** | **14.1 ms** | **OffHeap worst-case pause is 19.4x shorter** |
>
> — [github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b595…](https://github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b5955744d2dd/README.md)

> const gcForceFrequency = 10000;
>
> — [github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b595…](https://github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b5955744d2dd/benchmarks/gc_pressure_child.js)

> if (i % gcForceFrequency === 0 && global.gc) { global.gc(); }
>
> — [github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b595…](https://github.com/ryangustav/OffHeap/blob/ba5113cbb1eed1ed9ed6b30eb868b5955744d2dd/benchmarks/gc_pressure_child.js)

</details>
