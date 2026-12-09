# lifeguard (object pool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Concurrency and runtime](../README.md) › [Object pools and concurrent slabs](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Single-threaded object pool that hands out recycled Strings and Vecs; 5-9x faster than fresh allocation in a macOS microbenchmark that measures nothing else.

| | |
|---|---|
| **Beats** | Plain allocation: String::with_capacity, to_owned and Vec construction through the system allocator |
| **Claimed result** | Early 2015 MacBook Pro, per benchmark iteration: allocating Strings 5,322,513 ns through the system allocator vs 565,864 ns from a Pool (784,885 ns with Rc-tracked values); initialized Strings 5,329,948 vs 927,214 ns; a Vec<Vec<String>> 1,353,906 vs 251,082 ns. That is 9.4x, 5.7x and 5.4x (derived from page data) |
| **Workload** | 10,000 loop iterations each creating and dropping five Strings with capacity 4 (empty or initialized from a &str), and building a two-dimensional Vec of initialized Strings |
| **Metric** | time per benchmark iteration (ns/iter) |
| **Hardware** | Early 2015 MacBook Pro |
| **OS** | macOS (version not stated) |
| **Toolchain** | Nightly rustc of November 2018 (version not stated) |
| **Measured** | 2018-11 |
| **Last commit** | 2020-11-23 |
| **Platforms** | All Rust targets with std |
| **Install** | cargo add lifeguard |
| **Links** | [repository](https://github.com/zslayton/lifeguard) · [documentation](https://docs.rs/lifeguard) · [benchmark](https://github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d43a8358c1/README.md) |

## Verdict

Taking Strings from a pool instead of allocating them was 9.4x faster for empty strings and 5.4-5.7x for initialized strings and nested vectors in the author's microbenchmark. That is a best case: an early-2015 MacBook Pro's allocator, tiny 4-byte buffers, and a loop doing nothing but allocate and free. The pool is single-threaded (RefCell inside), and allocators such as glibc's tcache or mimalloc make a small malloc/free pair much cheaper than the roughly 100 ns per string these numbers imply. The crate has had no change since 2020.

**Why tier C:** First-party, self-described 'highly unscientific' benchmarks with code in the repository and the machine named loosely; no OS or rustc version.

## Use it when

- A single thread creates and drops many short-lived Strings or Vecs of similar size in a hot loop, and profiling shows allocation cost.

## Skip it when

- Values cross threads: the pool is RefCell-based and not Sync.
- Your allocator is already fast for small sizes (mimalloc, jemalloc, glibc's tcache); measure before adding a pool.
- Buffers vary widely in size: recycled values keep their largest capacity and hold memory.

## How it is fast

Values returned to the pool keep their heap buffers; pool.new() pops one from a Vec and clears it instead of calling the allocator, and dropping the smart pointer pushes it back.

## What it costs

- Pooled values keep their memory until the pool is dropped or capped.
- Values are wrapped in Recycled/RcRecycled smart pointers rather than plain types.

## Problems with the evidence

- Microbenchmark of allocation only, with 4-byte capacity strings.
- Measured on macOS, whose allocator is slower than Linux allocators for this pattern; no rustc version, and whether the bench binary used jemalloc (Rust's default until 1.32) isn't stated.
- No maintenance since 2020.

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> Tests were run on an early 2015 MacBook Pro.
>
> — [github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d4…](https://github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d43a8358c1/README.md)

> tests::allocation_standard                          ... bench:   5,322,513 ns/iter (+/- 985,898) tests::allocation_pooled_rc                         ... bench:     784,885 ns/iter (+/- 95,245) tests::allocation_pooled                            ... bench:     565,864 ns/iter (+/- 66,036)
>
> — [github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d4…](https://github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d43a8358c1/README.md)

> tests::initialized_allocation_standard              ... bench:   5,329,948 ns/iter (+/- 547,725) tests::initialized_allocation_pooled_rc             ... bench:   1,151,493 ns/iter (+/- 119,293) tests::initialized_allocation_pooled                ... bench:     927,214 ns/iter (+/- 147,935)
>
> — [github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d4…](https://github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d43a8358c1/README.md)

> tests::vec_vec_str_standard                         ... bench:   1,353,906 ns/iter (+/- 142,094) tests::vec_vec_str_pooled_rc                        ... bench:     298,087 ns/iter (+/- 168,703) tests::vec_vec_str_pooled                           ... bench:     251,082 ns/iter (+/- 24,408)
>
> — [github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d4…](https://github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d43a8358c1/README.md)

> const EMPTY_STRING_CAPACITY : usize = 4;
>
> — [github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d4…](https://github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d43a8358c1/benches/lib.rs)

> use std::cell::RefCell;
>
> — [github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d4…](https://github.com/zslayton/lifeguard/blob/50f1e6484e6e9ad3a95d077c5a3a04d43a8358c1/src/lib.rs)

</details>
