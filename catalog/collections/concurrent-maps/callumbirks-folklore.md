# folklore (lock-free fixed-capacity concurrent hash map)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Concurrent maps](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟡 stale

> Lock-free 'folklore' hash map from Maier et al.: 3.5x RwLock<HashMap> at 8 threads, but 2-byte values and fixed capacity only.

| | |
|---|---|
| **Beats** | std HashMap behind an RwLock (same hasher), and leapfrog::LeapMap |
| **Claimed result** | 8 threads: folklore 16.571ms (189.83 Melem/s) vs RwLock std HashMap 58.689ms (53.599 Melem/s) vs leapfrog 18.841ms (166.96 Melem/s); single thread: 4.9738ms vs std HashMap 7.9036ms vs leapfrog 8.8983ms |
| **Workload** | Random u64 keys with u16 values inserted and updated into maps pre-sized to i16::MAX entries, single-threaded and from 8 threads |
| **Metric** | time per batch and element throughput (Criterion) |
| **Hardware** | Apple M1 Pro MacBook |
| **Last commit** | 2024-09-05 |
| **Platforms** | Any Rust target with 64-bit atomics |
| **Install** | cargo add folklore |
| **Links** | [repository](https://github.com/callumbirks/folklore) · [documentation](https://docs.rs/folklore) · [benchmark](https://github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbbab8e1480895/README.md) |

## Verdict

With 8 threads inserting and updating, folklore took 16.571ms against 58.689ms for RwLock<HashMap> (3.5x, derived from page data) and 18.841ms for leapfrog (about 14% faster); single-threaded it beat std HashMap by about 1.6x (derived from page data). The numbers hold for the benchmark, but only under the map's hard limits, which the author spells out: values of exactly 2 bytes, capacity fixed at creation and at most i16::MAX, no removals. The author recommends leapfrog for most uses.

**Why tier C:** First-party Criterion benchmarks with public code and the same hasher for every map; only the machine (M1 Pro MacBook) is stated.

## Use it when

- Many threads updating a small, fixed set of keys with 16-bit values (counters, ids)

## Skip it when

- Values larger than 2 bytes, growing maps or removals: none are supported
- General concurrent maps: the author points to leapfrog instead

## How it is fast

Each slot packs a 16-bit key offset, a 16-bit value and a 32-bit hash into one 64-bit word, so every insert or update is a single CAS with open addressing and no locks; keys live in a separate append-only lock-free array.

## What it costs

- Capacity fixed at creation (at most i16::MAX)
- No removal
- Relaxed initial lookup can miss a key just inserted by another thread

## Problems with the evidence

- Author calls it a fun project and does not recommend it
- Benchmarks test only insertion and update
- Only an M1 Pro machine

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | std HashMap | 7.9036ms | 49.750 Melem/s | | leapfrog LeapMap | 8.8983ms | 44.189 Melem/s | | folklore HashMap | 4.9738ms | 79.055 Melem/s |
>
> — [github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbba…](https://github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbbab8e1480895/README.md)

> | std HashMap (RWLock) | 58.689ms | 53.599 Melem/s | | leapfrog LeapMap | 18.841ms | 166.96 Melem/s | | folklore HashMap | 16.571ms | 189.83 Melem/s |
>
> — [github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbba…](https://github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbbab8e1480895/README.md)

> Here are the numbers I got on an M1 Pro MacBook:
>
> — [github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbba…](https://github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbbab8e1480895/README.md)

> - It cannot be grown past its initial capacity. - The capacity is limited to `i16::MAX`. - It can only store values which are exactly 2 bytes.
>
> — [github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbba…](https://github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbbab8e1480895/README.md)

> This is kind of just a fun project exploring the implementation of something I read about in an academic paper. I wouldn't really recommend using it.
>
> — [github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbba…](https://github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbbab8e1480895/README.md)

> const THREAD_COUNT: usize = 8;
>
> — [github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbba…](https://github.com/callumbirks/folklore/blob/2243b4a384364b1d6d1123ce6afbbab8e1480895/benches/parallel.rs)

</details>
