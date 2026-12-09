# rart

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0` · 🟢 active

> Adaptive radix tree map whose point lookups and prefix queries beat std HashMap and BTreeMap, at the cost of much slower full iteration.

| | |
|---|---|
| **Beats** | std::collections::HashMap and BTreeMap (plus the blart ART crate) |
| **Claimed result** | seq_get at 32768 keys: 2.3ns vs HashMap 7.2ns and BTreeMap 22.4ns; seq_insert 28.3ns vs HashMap 40.2ns and BTreeMap 48.5ns; longest_prefix_match 1.77ms vs BTreeMap 6.95ms; low-overlap intersection 63.4us vs a BTreeMap merge join 147.6us. Weak spot: full iteration 260us vs BTreeMap 29.1us and HashMap 20.3us |
| **Workload** | Sequential get and insert, longest-prefix match, set intersection and full iteration on an adaptive radix tree with 32768 keys |
| **Metric** | time per operation |
| **Hardware** | NVIDIA GB10 (ARM Cortex-X925), benchmark pinned to one core |
| **Toolchain** | Rust 1.100, Criterion, quick benchmark profile |
| **Measured** | 2026-11-12 |
| **Last commit** | 2026-11-12 |
| **Platforms** | portable; SIMD paths for x86 SSE and ARM NEON |
| **Install** | cargo add rart |
| **Links** | [repository](https://github.com/rdaum/rart-rs) · [documentation](https://docs.rs/rart) · [benchmark](https://github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bfb67/README.md) |

## Verdict

Point lookups and sequential inserts beat both std maps in the README's run (2.3 ns vs 7.2 ns HashMap and 22.4 ns BTreeMap per get), and longest-prefix match is about 3.9x faster than a BTreeMap scan. But the README itself shows full iteration about 9x slower than BTreeMap and 13x slower than HashMap, and the numbers come from the quick benchmark profile on one ARM core.

**Why tier C:** First-party Criterion numbers with the machine, rustc version and date stated and the benches in the repository, but from the short 'quick' profile rather than the full run, and no build flags given.

## Use it when

- Lookups, longest-prefix match or prefix scans dominate and keys share prefixes (routes, paths, metric names, network prefixes)
- You need ordered keys but most operations are point reads

## Skip it when

- You iterate the whole map often: BTreeMap and HashMap were 9-13x faster at full iteration in the README's run
- You only need exact-match lookup on unrelated keys: the README itself points to a plain hash table

## How it is fast

Keys are treated as byte strings in a trie whose inner nodes resize between 4, 16, 48 and 256 children, so lookups cost key length rather than collection size, shared prefixes are stored once, and node searches use SIMD.

## What it costs

- Iteration has to rebuild keys from the path; the lending traversal APIs cut this but stay slower than BTreeMap
- Keys must be convertible to byte strings that preserve the order you want

## Problems with the evidence

- First-party; numbers are from the default quick profile ('RART_BENCH_FULL' unset), on one ARM core
- seq_get and seq_insert use sequential keys, which favour a radix tree's prefix sharing; random-key results are not quoted

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> Benchmark environment: NVIDIA GB10 (NVIDIA Spark equivalent, ASUS GX10 variant), ARM Cortex-X925, Criterion.rs, Rust 1.100. Numbers below were refreshed on November 12, 2026 for `0.12.0` from the default quick benchmark profile (`RART_BENCH_FULL` unset), with each benchmark binary pinned to a single Cortex-X925 core.
>
> — [github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bf…](https://github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bfb67/README.md)

> `seq_get` at `32768`: rart `2.3ns`, `HashMap` `7.2ns`, `BLART` `9.0ns`, `BTreeMap` `22.4ns`
>
> — [github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bf…](https://github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bfb67/README.md)

> `seq_insert`: rart `28.3ns`, `HashMap` `40.2ns`, `BTreeMap` `48.5ns`, `BLART` `112.8ns`
>
> — [github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bf…](https://github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bfb67/README.md)

> `longest_prefix_match` at `32768`: rart `1.77ms`, `BTreeMap` `6.95ms`
>
> — [github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bf…](https://github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bfb67/README.md)

> low-overlap intersection at `n100000/o10`: `intersect_with` `63.4us`, `BTreeMap` merge join `147.6us`
>
> — [github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bf…](https://github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bfb67/README.md)

> full iteration at `32768`: rart `260us`, `BLART` `63.0us`, `BTreeMap` `29.1us`, `HashMap` `20.3us`
>
> — [github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bf…](https://github.com/rdaum/rart-rs/blob/05066b85cb4e419ef3e7fde864dc6bb1172bfb67/README.md)

</details>
