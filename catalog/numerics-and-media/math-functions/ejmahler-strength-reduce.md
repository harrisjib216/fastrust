# strength_reduce (division by a runtime-constant divisor via multiply and shift)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Elementary math functions](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟡 stale

> Runtime-constant integer division by multiply and shift; independently 5.5x faster than hardware u64 division on a 2017 Intel, 2.2x when divisors vary.

| | |
|---|---|
| **Beats** | Hardware integer division (the / and % operators on a divisor only known at run time) |
| **Claimed result** | README: "Benchmarking shows a 5-10x speedup on integer division and modulo operations." Independent, 10^4 u64 divisions, i7 7Y75 @ 1.3 GHz: by 7, hardware 96.096 us vs strength_reduce 17.582 us (compiled constant 10.666 us); by 11, 95.733 us vs 17.318 us; by 2, 95.762 us vs 2.9190 us; unpredictable divisors, 93.211 us vs 41.581 us. Ratios 5.5x, 5.5x, 33x and 2.2x (derived from page data). |
| **Workload** | 10,000 independent u64 divisions in a tight loop by one precomputed divisor (2, 7 or 11), and by divisors cycling unpredictably among 2, 3, 7 and 11. |
| **Metric** | time (criterion, per 10,000 divisions) |
| **Hardware** | Intel Core i7-7Y75 @ 1.3 GHz |
| **Toolchain** | criterion.rs (rustc version not stated) |
| **Measured** | 2021-05 |
| **Last commit** | 2025-06-23 |
| **Platforms** | Any Rust target; no_std |
| **Install** | cargo add strength_reduce |
| **Links** | [repository](https://github.com/ejmahler/strength_reduce) · [documentation](https://docs.rs/strength_reduce) · [benchmark](https://pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/) |

## Verdict

The README gives only "a 5-10x speedup" with no data, but an independent criterion run by Paul Khuong (written while building the competing reciprocal crate) agrees at the low end: 10,000 u64 divisions by 7 took 17.6 µs against 96.1 µs for hardware division (5.5x), by 11 17.3 µs against 95.7 µs (5.5x), and by 2 2.9 µs (33x, a shift). When the divisor changes unpredictably between 2, 3, 7 and 11 the gain drops to 2.2x, and code with the divisor known at compile time is still 1.65x faster than strength_reduce.

**Why tier B:** Independent of the crate author (though from the author of a competing crate), criterion figures with the CPU stated; the benchmark source is not linked from the post.

## Use it when

- A hot loop divides or takes remainders by the same divisor that is only known at run time (hash table sizes, image strides, FFT index maps)
- You run on CPUs with slow 64-bit division, such as Intel before Ice Lake

## Skip it when

- The divisor is a compile-time constant; the compiler already does this, and did it faster in the test
- You divide by a handful of different divisors in an unpredictable order, or only a few times per divisor (the README puts break-even at 3 to 4 divisions)

## How it is fast

StrengthReducedU64::new precomputes a fixed-point reciprocal of the divisor (128-bit for u64), so each division becomes a widening multiply and a shift instead of a DIV instruction that takes tens of cycles on many CPUs; powers of two take a separate branch that is a plain shift.

## What it costs

- Setup cost per divisor; one branch on power-of-two divisors makes performance depend on the mix of divisors
- Stores a 128-bit multiplier per u64 divisor

## Problems with the evidence

- The independent run is from May 2021 on a low-power 2017 Kaby Lake; newer CPUs (Ice Lake, Zen 2 and later) have much faster hardware division, so the gain is smaller there
- The measurement comes from the author of the competing reciprocal crate, which beat strength_reduce on non-power-of-two divisors
- The crate's own README gives no numbers

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> Benchmarking shows a 5-10x speedup on integer division and modulo operations.
>
> — [github.com/ejmahler/strength_reduce/blob/10c15455b0ed5e92446973609f…](https://github.com/ejmahler/strength_reduce/blob/10c15455b0ed5e92446973609fa16265d58c8fff/README.md)

> Benchmarking has shown that takes 3 to 4 repeated divisions with the same StengthReduced## instance to be worth it.
>
> — [github.com/ejmahler/strength_reduce/blob/10c15455b0ed5e92446973609f…](https://github.com/ejmahler/strength_reduce/blob/10c15455b0ed5e92446973609fa16265d58c8fff/README.md)

> when measuring the throughput of independent divisions on my i7 7Y75 @ 1.3 GHz
>
> — [pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/](https://pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/)

> hardware_u64_div_7      time:   [95.244 us 96.096 us 97.072 us] compiled_u64_div_by_7   time:   [10.564 us 10.666 us 10.778 us]
>
> — [pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/](https://pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/)

> strength_reduce_u64_div_by_7                         time:   [17.366 us 17.582 us 17.827 us]
>
> — [pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/](https://pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/)

> hardware_u64_div_11     time:   [95.199 us 95.733 us 96.213 us]
>
> — [pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/](https://pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/)

> strength_reduce_u64_div_by_11                         time:   [17.026 us 17.318 us 17.692 us]
>
> — [pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/](https://pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/)

> hardware_u64_div_2      time:   [92.297 us 95.762 us 100.32 us]
>
> — [pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/](https://pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/)

> strength_reduce_u64_div_by_2                         time:   [2.8679 us 2.9190 us 2.9955 us]
>
> — [pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/](https://pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/)

> hardware_u64_div        time:   [91.592 us 93.211 us 95.125 us]
>
> — [pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/](https://pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/)

> strength_reduce_u64_div time:   [40.477 us 41.581 us 42.891 us]
>
> — [pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/](https://pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/)

> and that strength_reduce is only faster than Reciprocal when dividing by powers of two
>
> — [pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/](https://pvk.ca/Blog/2021/05/14/baseline-implementations-should-be-predictable/)

</details>
