# fastdiv (division by a runtime-constant divisor)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Elementary math functions](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> Precomputes a multiplier for a divisor known only at run time so u32/u64 division and remainder run about 3x faster than the hardware divide on an i5-11400.

| | |
|---|---|
| **Beats** | Hardware integer division (the / and % operators on a divisor only known at run time) |
| **Claimed result** | i5-11400: u32 division 484.74 ps vs 1.3685 ns, u64 division 683.97 ps vs 2.2792 ns, u32 remainder 641.03 ps vs 1.3675 ns, u64 remainder 1.0264 ns vs 2.2792 ns; division by a literal 569.92 ps (u64). That is 2.8x and 3.3x faster division (ratios derived from page data). |
| **Workload** | Dividing (and taking the remainder of) one value by divisor 3 that is hidden from the optimizer with black_box |
| **Metric** | time per operation (criterion) |
| **Hardware** | Intel Core i5-11400 @ 2.60GHz |
| **Measured** | 2022-03 |
| **Last commit** | 2022-03-29 |
| **Platforms** | Any Rust target (uses 128-bit multiplication) |
| **Install** | cargo add fastdiv |
| **Links** | [repository](https://github.com/kitegi/fastdiv) · [documentation](https://docs.rs/fastdiv) · [benchmark](https://github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371da1b2/README.md) |

## Verdict

The criterion numbers in the README (benchmark code in the repository) show precomputed division 2.8x faster for u32 and 3.3x for u64 than the / operator on an Intel i5-11400, close to what the compiler emits for a literal divisor. The gain depends on the CPU's divider and only pays off when one divisor is reused many times; the crate is a single 2022 release, and strength_reduce covers the same ground with more types.

**Why tier C:** First-party criterion output with the CPU named and the benchmark source in the repository, but no rustc version or flags.

## Use it when

- Hot loops dividing or taking remainders by the same runtime divisor (hash table bucket counts, strides, modular indexing)

## Skip it when

- The divisor is a compile-time constant: the compiler already does this
- Each divisor is used only a few times, since precomputing costs more than one division
- You need signed, u16 or usize types: strength_reduce supports more

## How it is fast

Lemire-style direct computation: precompute_div stores a 64-bit (u32) or 128-bit (u64) reciprocal M = ceil(2^N / d), after which n / d is a widening multiply and a shift, and n % d is a second multiply of the low bits by d, avoiding the slow DIV instruction.

## What it costs

- Extra state per divisor (8 bytes for u32, 16 for u64) that must be kept next to the divisor

## Problems with the evidence

- Measured on one Rocket Lake CPU, whose divider is already faster than older Intel and AMD parts; the gap changes with the CPU
- The first 'const mod u32' row in the README is the literal-divisor division case (a labelling slip in the output)
- precompute_div asserts the divisor is greater than 1
- Since Rust 1.87, std's inherent u32/u64::is_multiple_of takes precedence over the trait method in method-call syntax, so the README's n.is_multiple_of(m) example needs FastDiv::is_multiple_of(n, m)

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> The results on my `i5-11400 @ 2.60GHz` are:
>
> — [github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371d…](https://github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371da1b2/README.md)

> fast div u32            time:   [484.54 ps 484.74 ps 484.93 ps]
>
> — [github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371d…](https://github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371da1b2/README.md)

> slow div u32            time:   [1.3677 ns 1.3685 ns 1.3697 ns]
>
> — [github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371d…](https://github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371da1b2/README.md)

> fast mod u32            time:   [640.64 ps 641.03 ps 641.47 ps]
>
> — [github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371d…](https://github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371da1b2/README.md)

> slow mod u32            time:   [1.3670 ns 1.3675 ns 1.3681 ns]
>
> — [github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371d…](https://github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371da1b2/README.md)

> fast div u64            time:   [683.69 ps 683.97 ps 684.31 ps]
>
> — [github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371d…](https://github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371da1b2/README.md)

> slow div u64            time:   [2.2783 ns 2.2792 ns 2.2803 ns]
>
> — [github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371d…](https://github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371da1b2/README.md)

> const div u64           time:   [566.71 ps 569.92 ps 573.22 ps]
>
> — [github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371d…](https://github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371da1b2/README.md)

> fast mod u64            time:   [1.0259 ns 1.0264 ns 1.0270 ns]
>
> — [github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371d…](https://github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371da1b2/README.md)

> assert!(self > 1);
>
> — [github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371d…](https://github.com/kitegi/fastdiv/blob/6835496276d3355cdce6fd8820fc0fed371da1b2/src/lib.rs)

</details>
