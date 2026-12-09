# optional (OptionBool and Optioned<T>)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Space-efficient optional values](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> OptionBool and Optioned<T>, space-saving stand-ins for Option; the compiler now packs Option<bool> into one byte itself, and the 2016 speed numbers are mixed.

| | |
|---|---|
| **Beats** | std Option<bool> and Option<T> for integers and floats |
| **Claimed result** | Rust 1.8.0-nightly (2016-01-22) on a Core 2 Quad Q8400: OptionBool is_some 1,443 ns/iter vs 1,659 ns for Option<bool>; unwrap_or 1,653 vs 2,124 ns; but iter 2,212 vs 1,553 ns and or_else 1,766 vs 1,529 ns. Optioned<u32> is_some 1,677 vs 1,465 ns for Option<u32> |
| **Workload** | Per-method microbenchmarks over optional values (is_some, map, unwrap_or, iter and so on) |
| **Metric** | time per iteration (ns/iter) |
| **Hardware** | Intel Core 2 Quad Q8400 @ 2.66GHz |
| **OS** | Lubuntu 15.04, Linux 3.19.0-23 |
| **Toolchain** | Rust 1.8.0-nightly (2016-01-22) |
| **Measured** | 2016-01-22 |
| **Last commit** | 2025-02-23 |
| **Platforms** | All Rust targets |
| **Install** | cargo add optional |
| **Links** | [repository](https://github.com/llogiq/optional) · [documentation](https://docs.rs/optional) · [benchmark](https://github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672bd5beb/README.md) |

## Verdict

The 2016 README says OptionBool saves space over Option<bool> and that most methods are 'a little faster'. The space saving is gone: the compiler now stores Option<bool> in one byte too, as the crate's own docs say. The speed numbers, from a Rust 1.8 nightly on a Core 2 Quad, are mixed (some methods 10-20% faster, iter and or_else slower), and Optioned<T>'s is_some was slower than Option<T>'s. What remains is Optioned<T>'s space saving for integers and floats, which is not a speed claim.

**Why tier C:** First-party cargo bench output with CPU, OS, kernel and nightly date stated; benchmark code in the repository, but the toolchain is ten years old.

## Skip it when

- For Option<bool>: std's Option<bool> is already one byte.
- For integers that can't be zero, Option<NonZero<T>> gives the same size saving in std.

## How it is fast

OptionBool is a one-byte enum with three states, so it needs no separate discriminant; Optioned<T> reserves one value of T (MAX for unsigned, MIN for signed, NaN for floats) as None, keeping the size of T. Smaller values mean more per cache line; the methods themselves do the same work as Option's.

## What it costs

- Optioned<T> gives up one value of T (MAX, MIN or NaN) to mean None.
- No iter_mut or as_mut_slice on OptionBool.

## Problems with the evidence

- The benchmark ran on a 2016 nightly; codegen for both sides has changed since.
- Results are within about 20% in both directions; the README reports only a selection of the per-type results.

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Not only does `OptionBool` improve space efficiency as opposed to  `Option<bool>`, most methods also perform a little faster in my benchmarks. On  nightly, On an Intel(R) Core(TM)2 Quad CPU Q8400 @  2.66GHz running LUbuntu 15.04 with a 3.19.0-23-generic kernel and Rust  1.8.0-nightly as of 2016-01-22, I get the following results:
>
> — [github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672b…](https://github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672bd5beb/README.md)

> test bench_is_some_opt         ... bench:       1,443 ns/iter (+/- 17) test bench_is_some_std         ... bench:       1,659 ns/iter (+/- 17) test bench_iter_opt            ... bench:       2,212 ns/iter (+/- 39) test bench_iter_std            ... bench:       1,553 ns/iter (+/- 22)
>
> — [github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672b…](https://github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672bd5beb/README.md)

> test bench_or_else_opt         ... bench:       1,766 ns/iter (+/- 24) test bench_or_else_std         ... bench:       1,529 ns/iter (+/- 13)
>
> — [github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672b…](https://github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672bd5beb/README.md)

> test bench_unwrap_or_opt       ... bench:       1,653 ns/iter (+/- 23) test bench_unwrap_or_std       ... bench:       2,124 ns/iter (+/- 30)
>
> — [github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672b…](https://github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672bd5beb/README.md)

> test bench_is_some_opt_u32       ... bench:       1,677 ns/iter (+/- 25)
>
> — [github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672b…](https://github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672bd5beb/README.md)

> test bench_is_some_std_u32       ... bench:       1,465 ns/iter (+/- 18)
>
> — [github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672b…](https://github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672bd5beb/README.md)

> However, since this crate was originally authored, [improvements in the //! compiler](https://users.rust-lang.org/t/list-of-fundamental-crates/17806/5?u=ryan) //! have built in this optimization for `Option<bool>` as well.
>
> — [github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672b…](https://github.com/llogiq/optional/blob/5e3da046845a48b6eecf0035827a648672bd5beb/src/lib.rs)

</details>
