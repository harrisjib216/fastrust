# hybrid-rc (biased reference counting, against std Rc and Arc)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Garbage collection and shared ownership](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟡 stale

> Biased reference counting: one allocation usable as a non-atomic Rc on its owner thread and an atomic Arc elsewhere, at std's per-op costs.

| | |
|---|---|
| **Beats** | std::rc::Rc and std::sync::Arc |
| **Claimed result** | clone(): std Rc 1.5 ns, HybridRc Local 1.5 ns, HybridRc Shared 5.0 ns, std Arc 5.0 ns; drop(): 1.5 / 1.6 / 4.6 / 6.3 ns; downgrade(): 1.5 / 8.0 / 8.0 / 7.8 ns |
| **Workload** | Clone, drop, downgrade and upgrade of a pointer to () in a single thread |
| **Metric** | Criterion time per operation |
| **Hardware** | Intel Core i7-4790K |
| **Last commit** | 2022-02-16 |
| **Platforms** | Any (std; limited no_std mode) |
| **Install** | cargo add hybrid-rc |
| **Links** | [repository](https://gitlab.com/cg909/rust-hybrid-rc) · [documentation](https://docs.rs/hybrid-rc) · [benchmark](https://gitlab.com/cg909/rust-hybrid-rc/-/raw/2327e30599ff51d03a22c764e41707dda3977dc8/README.md) |

## Verdict

The README's claim is parity, and its table backs it: a thread-local HybridRc clones in 1.5 ns like std::rc::Rc, while a shared one clones in 5.0 ns like std::sync::Arc. The gain over Arc (3.3x per clone, derived from page data) applies only to clones on the owning thread; weak pointers are about 5x slower than Rc's. Single-threaded, uncontended micro-benchmarks on a 2014 CPU; no newer release since February 2022.

**Why tier C:** First-party; Criterion benches are in the repo and the CPU is named, but no toolchain is given and contended (multi-thread) cases aren't measured.

## Use it when

- A value is cloned mostly on one thread but occasionally shared across threads, so Arc's atomic clone cost is paid needlessly

## Skip it when

- Weak-pointer-heavy code: downgrade and upgrade cost 8-9 ns vs 1.5 ns for Rc
- Memory-tight code: about twice the per-allocation header of std (32 bytes on x86_64)

## How it is fast

Two counters per allocation (after Choi et al.'s biased reference counting): the owner thread uses a plain counter, other threads an atomic one, and the type system (Local vs Shared) picks which.

## What it costs

- Rc to Arc conversion costs an atomic increment; Arc to Rc only succeeds if no other thread holds local references

## Problems with the evidence

- Uncontended single-thread micro-benchmarks; contended Arc traffic, where biased RC helps most, isn't measured
- Numbers are from a 2014 Haswell CPU
- Unmaintained since 2022

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> | `clone()`     | 1.5 ns         | 1.5 ns               | 5.0 ns                | 5.0 ns           |
>
> — [gitlab.com/cg909/rust-hybrid-rc/-/raw/2327e30599ff51d03a22c764e4170…](https://gitlab.com/cg909/rust-hybrid-rc/-/raw/2327e30599ff51d03a22c764e41707dda3977dc8/README.md)

> | `drop()`      | 1.5 ns         | 1.6 ns               | 4.6 ns                | 6.3 ns           |
>
> — [gitlab.com/cg909/rust-hybrid-rc/-/raw/2327e30599ff51d03a22c764e4170…](https://gitlab.com/cg909/rust-hybrid-rc/-/raw/2327e30599ff51d03a22c764e41707dda3977dc8/README.md)

> | `downgrade()` | 1.5 ns         | 8.0 ns               | 8.0 ns                | 7.8 ns           |
>
> — [gitlab.com/cg909/rust-hybrid-rc/-/raw/2327e30599ff51d03a22c764e4170…](https://gitlab.com/cg909/rust-hybrid-rc/-/raw/2327e30599ff51d03a22c764e41707dda3977dc8/README.md)

> Benchmarks executed on an Intel Core i7-4790K. YMMV.
>
> — [gitlab.com/cg909/rust-hybrid-rc/-/raw/2327e30599ff51d03a22c764e4170…](https://gitlab.com/cg909/rust-hybrid-rc/-/raw/2327e30599ff51d03a22c764e41707dda3977dc8/README.md)

> `Rc::clone()` and `Arc::clone()` as well as `Rc::drop()` and `Arc::drop()` run in virtually the same time as their standard library counterparts.
>
> — [gitlab.com/cg909/rust-hybrid-rc/-/raw/2327e30599ff51d03a22c764e4170…](https://gitlab.com/cg909/rust-hybrid-rc/-/raw/2327e30599ff51d03a22c764e41707dda3977dc8/README.md)

</details>
