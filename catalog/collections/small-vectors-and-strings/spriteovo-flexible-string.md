# flexible-string (stack-first String)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> String that keeps up to a const-generic capacity inline before spilling to the heap; its 6x-7x wins over String are allocation avoidance on Windows, and half its benchmarks were optimized away.

| | |
|---|---|
| **Beats** | std::string::String |
| **Claimed result** | i9-10900KF, Windows 10: clone 7 vs 46 ns/iter, from_str 6 vs 40 ns/iter; push and push_str 0 ns/iter vs 41 and 39 ns/iter. |
| **Workload** | Cloning and constructing a 47-byte string, and pushing a char or a short str onto a new empty string |
| **Metric** | time per iteration (libtest bench) |
| **Hardware** | Intel i9-10900KF @ 3.70GHz |
| **OS** | Windows 10 64-bit |
| **Toolchain** | nightly (cargo +nightly bench) |
| **Measured** | 2022-01 |
| **Last commit** | 2022-01-19 |
| **Platforms** | Any Rust target |
| **Install** | cargo add flexible-string |
| **Links** | [repository](https://github.com/SpriteOvO/flexible-string) · [documentation](https://docs.rs/flexible-string) · [benchmark](https://github.com/SpriteOvO/flexible-string/blob/7caef7c2b241080732295ad3590f203887ac0216/README.md) |

## Verdict

The README's nightly benchmarks show clone and from_str at 7 and 6 ns versus 46 and 40 ns for String, which is the cost of skipping a heap allocation for a 47-byte string held in a 250-byte inline buffer on Windows. The push and push_str results of 0 ns mean the compiler removed the work, so they measure nothing. The crate is a single January 2022 release; maintained small-string crates (smallstr, compact_str, smol_str) do the same with smaller inline sizes.

**Why tier C:** First-party libtest bench output with CPU and OS stated and the benchmark code in the repository; no rustc version, and half the rows were optimized away.

## Use it when

- Short-lived strings of a known small maximum length built in hot paths, such as log line formatting (where spdlog-rs uses it)

## Skip it when

- Strings stored in large collections: a 250-byte inline buffer inflates every value
- You want a maintained crate: compact_str or smallstr

## How it is fast

Strings up to the const-generic CAPACITY bytes live in an inline array, so creating and cloning them never calls the allocator; longer strings move to a heap String.

## What it costs

- Every value occupies the full inline capacity on the stack

## Problems with the evidence

- push and push_str report 0 ns, so the benchmark optimized them away
- Windows' heap allocator is comparatively slow, which magnifies allocation-avoidance gains
- No rustc version stated

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> The following results are generated with `Windows 10 64 bit` and `Intel i9-10900KF CPU @ 3.70GHz`.
>
> — [github.com/SpriteOvO/flexible-string/blob/7caef7c2b241080732295ad35…](https://github.com/SpriteOvO/flexible-string/blob/7caef7c2b241080732295ad3590f203887ac0216/README.md)

> test bench_clone    ... bench:           7 ns/iter (+/- 0)    test bench_from_str ... bench:           6 ns/iter (+/- 0)    test bench_push     ... bench:           0 ns/iter (+/- 0)    test bench_push_str ... bench:           0 ns/iter (+/- 0)
>
> — [github.com/SpriteOvO/flexible-string/blob/7caef7c2b241080732295ad35…](https://github.com/SpriteOvO/flexible-string/blob/7caef7c2b241080732295ad3590f203887ac0216/README.md)

> test bench_clone    ... bench:          46 ns/iter (+/- 0)    test bench_from_str ... bench:          40 ns/iter (+/- 0)    test bench_push     ... bench:          41 ns/iter (+/- 0)    test bench_push_str ... bench:          39 ns/iter (+/- 0)
>
> — [github.com/SpriteOvO/flexible-string/blob/7caef7c2b241080732295ad35…](https://github.com/SpriteOvO/flexible-string/blob/7caef7c2b241080732295ad3590f203887ac0216/README.md)

> BenchStringType::new().push(black_box('r'));
>
> — [github.com/SpriteOvO/flexible-string/blob/7caef7c2b241080732295ad35…](https://github.com/SpriteOvO/flexible-string/blob/7caef7c2b241080732295ad3590f203887ac0216/benches/common/string.in.rs)

> type BenchStringType = flexible_string::FlexibleString<250>;
>
> — [github.com/SpriteOvO/flexible-string/blob/7caef7c2b241080732295ad35…](https://github.com/SpriteOvO/flexible-string/blob/7caef7c2b241080732295ad3590f203887ac0216/benches/flexible_string.rs)

</details>
