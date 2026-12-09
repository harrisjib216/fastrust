# unchecked-refcell (RefCell without release-mode borrow checks)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Interior mutability (cells)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> RefCell look-alike that checks borrows in debug builds and skips them in release: 3-4x faster per borrow, at the price of undefined behaviour if a borrow rule is ever broken.

| | |
|---|---|
| **Beats** | std::cell::RefCell |
| **Claimed result** | std_refcell_borrow 2.5345 ms vs unchecked_refcell_borrow 678.54 µs; std_refcell_borrow_mut 2.9377 ms vs unchecked_refcell_borrow_mut 1.0268 ms; README: roughly 2–4x faster than RefCell |
| **Workload** | 1,000,000 iterations of three borrow()/borrow_mut() calls on a RefCell<usize> |
| **Metric** | time per batch (Criterion) |
| **Toolchain** | Release build |
| **Last commit** | 2025-10-05 |
| **Platforms** | Any Rust target (no_std-compatible core::cell replacement) |
| **Install** | cargo add unchecked-refcell |
| **Links** | [repository](https://github.com/mcmah309/unchecked-refcell) · [documentation](https://docs.rs/unchecked-refcell) · [benchmark](https://github.com/mcmah309/unchecked-refcell/blob/29c671bfdfb13d92d9199869ec990ff6b7b61677/README.md) |

## Verdict

In the crate's Criterion bench (three nested borrows per iteration, a million iterations) the unchecked cell took 0.68 ms against RefCell's 2.53 ms for shared borrows and 1.03 ms against 2.94 ms for mutable ones, 3.7x and 2.9x (derived from page data), matching the '2-4x' claim. The speed comes from removing the borrow flag entirely in release builds, behind safe-looking methods, so a violated borrow becomes undefined behaviour instead of a panic.

**Why tier C:** First-party Criterion output with the bench file in the repository, but no CPU, OS or rustc version.

## Use it when

- Profiled hot paths where RefCell borrow bookkeeping shows up and the borrow discipline is already verified in debug and tests

## Skip it when

- Any code where a borrow conflict is possible: in release it is undefined behaviour, not a panic
- Public APIs or libraries: the unchecked methods have safe signatures, which makes the type unsound by Rust's rules

## How it is fast

In release builds borrow() and borrow_mut() hand out references without reading or updating RefCell's borrow counter, so each borrow costs nothing beyond the pointer; debug builds (or the checked feature) keep RefCell's checks.

## What it costs

- Trades RefCell's guaranteed panic on misuse for silent undefined behaviour in release builds

## Problems with the evidence

- Microbenchmark of borrow calls only
- No hardware or toolchain stated

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> In **release builds**, all borrow checks are **skipped** for maximum performance. Use this only when you are certain borrow violations cannot occur as otherwise this may lead to **undefined behavior** if multiple mutable references exist simultaneously.
>
> — [github.com/mcmah309/unchecked-refcell/blob/29c671bfdfb13d92d9199869…](https://github.com/mcmah309/unchecked-refcell/blob/29c671bfdfb13d92d9199869ec990ff6b7b61677/README.md)

> std_refcell_borrow:   [2.5263 ms 2.5345 ms 2.5427 ms]  std_refcell_borrow_mut:   [2.9351 ms 2.9377 ms 2.9406 ms]  unchecked_refcell_borrow:  [677.66 µs 678.54 µs 679.50 µs]  unchecked_refcell_borrow_mut:   [1.0260 ms 1.0268 ms 1.0276 ms]
>
> — [github.com/mcmah309/unchecked-refcell/blob/29c671bfdfb13d92d9199869…](https://github.com/mcmah309/unchecked-refcell/blob/29c671bfdfb13d92d9199869ec990ff6b7b61677/README.md)

> > In release builds without `checked`, `UncheckedRefCell` is roughly **2–4x faster** than `RefCell`.
>
> — [github.com/mcmah309/unchecked-refcell/blob/29c671bfdfb13d92d9199869…](https://github.com/mcmah309/unchecked-refcell/blob/29c671bfdfb13d92d9199869ec990ff6b7b61677/README.md)

> const ITER: usize = 1_000_000;
>
> — [github.com/mcmah309/unchecked-refcell/blob/29c671bfdfb13d92d9199869…](https://github.com/mcmah309/unchecked-refcell/blob/29c671bfdfb13d92d9199869ec990ff6b7b61677/benches/bench.rs)

</details>
