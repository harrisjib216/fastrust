# flexstr (LocalStr/SharedStr, borrowed, inline, ref-counted or boxed string)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> String replacement that is borrowed, inline, Rc/Arc or boxed: optimized values clone 18x faster than String at 10 bytes and at Rc/Arc speed on the heap.

| | |
|---|---|
| **Beats** | String for cloning; Cow<str> for importing a String |
| **Claimed result** | Clone, 10,000 clones per iteration: 12.470 µs vs 225.04 µs for String at 10 bytes (inline, about 18x, derived from page data); 40.403 µs (LocalStr, Rc) and 95.073 µs (SharedStr, Arc) vs 222.91 µs at 100 bytes, the same as Rc<str> at 40.558 µs and Arc<str> at 94.727 µs; 40.312 µs vs 492.98 µs at 500 bytes. Unoptimized Boxed values: 261.35 µs vs 222.91 µs at 100 bytes. Importing a String and calling optimize: 65.632 ns vs 36.119 ns for Cow<str> at 100 bytes, against 39.875 ns without optimize. |
| **Workload** | Criterion groups: cloning one value 10,000 times per iteration (String, Rc<str>, Arc<str>, FlexStr 0.9 and 0.10 variants) at 0, 10, 20, 100 and 500 bytes; converting an owned String into each type and dropping it. |
| **Metric** | time (mean per iteration) |
| **Hardware** | Apple MacBook Pro, M1 Max, 32 GB RAM |
| **OS** | macOS 15.7.1 |
| **Toolchain** | rustc 1.92.0 (aarch64-apple-darwin), cargo bench with the default bench profile plus debug info |
| **Measured** | 2025-12-22 |
| **Last commit** | 2026-09-13 |
| **Platforms** | All Rust targets (22-byte inline limit on 64-bit, 10 on 32-bit); optional no_std; str, CStr, OsStr, Path and [u8] variants |
| **Install** | cargo add flexstr |
| **Links** | [repository](https://github.com/nu11ptr/flexstr) · [documentation](https://docs.rs/flexstr) · [benchmark](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/benchmarks/README.md) |

## Verdict

The project's committed criterion run bears out the clone claim once a value is optimized: 10,000 clones took 12.470 µs against 225.04 µs for String at 10 bytes (inline), and 40.403 µs against 222.91 µs at 100 bytes (Rc). On heap strings that is exactly Rc<str> and Arc<str> speed, and the README itself warns that the Boxed variant a String converts into clones in O(n); at 100 bytes it was slower than String.

**Why tier A:** First-party, but the benchmark code and the full criterion output are in the repository, with the machine, OS and rustc version stated.

## Use it when

- Strings are created once and cloned many times, and you can call optimize() (or build ref-counted values) at creation
- A mix of literals, short strings and long shared strings should share one type, the way Cow mixes borrowed and owned

## Skip it when

- Values stay in the Boxed variant that a String converts into: each clone copies the bytes and was slower than String at 100 and 500 bytes
- Strings are created and dropped without being cloned: importing a String with optimize() cost 65.632 ns against 36.119 ns for Cow<str> at 100 bytes
- Only heap strings are cloned: Rc<str> or Arc<str> alone measured the same

## How it is fast

FlexStr is a 3-word enum of a borrowed reference, an inline string of up to 22 bytes, an Rc<str> or Arc<str>, or a Box<str>. Cloning a borrowed or inline value copies the words and cloning a ref-counted one bumps a count; optimize() moves a boxed string inline or into a single shared allocation, so later clones never copy the bytes.

## What it costs

- Uses unsafe code by default (checked with Miri per string-rosetta-rs); the safe feature forbids it at a performance cost
- Callers must know which variant a value holds to get the speed: the README says naive usage may not help
- Most string-construction and mutation APIs are not yet in the rewritten crate; build a String first and convert

## Problems with the evidence

- Measured on FlexStr 0.10 in December 2025; 0.11 (January 2026) removed the lifetime from the main types and added a boxed-string module, and the run has not been repeated
- Clone times are for 10,000 clones per iteration, so per-clone costs are about 1.25 ns inline, 4 ns with Rc and 9.5 ns with Arc against about 22 ns for String (derived from page data)
- One machine (Apple M1 Max) and one run; the author's earlier benchmark notes called microbenchmark results unreliable
- The independent string-rosetta-rs benchmark covers flexstr 0.11.7 only through borrowed values (SharedStr::from_borrowed), which says nothing about owned clones

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-08</summary>

> A flexible, simple to use, clone-efficient `String` replacement for Rust.
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/README.md)

> NOTE: first `clone` when variant is `Boxed` is O(n)
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/README.md)

> A naive usage of this crate may or may not result in increased performance/efficiency
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/README.md)

> The benchmarks were run on a Macbook Pro M1 Max with 32GB of RAM:
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/benchmarks/README.md)

> release: 1.92.0
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/benchmarks/README.md)

> os: Mac OS 15.7.1 [64-bit]
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/benchmarks/README.md)

> const ITERATIONS: usize = 10_000;
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/benchmarks/benches/clone.rs)

> let lengths = vec![0usize, 10, 20, 100, 500];
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/benchmarks/benches/clone.rs)

> Mean 224.60 µs 225.04 µs 225.56 µs
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Clone/String/10/report/index.html)

> Mean 12.455 µs 12.470 µs 12.488 µs
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Clone/FlexStr%200.10%20(LocalStr%20-%20Optimized)/10/report/index.html)

> Mean 222.67 µs 222.91 µs 223.16 µs
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Clone/String/100/report/index.html)

> Mean 40.277 µs 40.403 µs 40.616 µs
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Clone/FlexStr%200.10%20(LocalStr%20-%20Optimized)/100/report/index.html)

> Mean 94.989 µs 95.073 µs 95.174 µs
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Clone/FlexStr%200.10%20(SharedStr%20-%20Optimized)/100/report/index.html)

> Mean 40.354 µs 40.558 µs 40.830 µs
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Clone/Rc_str_/100/report/index.html)

> Mean 94.634 µs 94.727 µs 94.837 µs
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Clone/Arc_str_/100/report/index.html)

> Mean 492.03 µs 492.98 µs 493.94 µs
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Clone/String/500/report/index.html)

> Mean 40.266 µs 40.312 µs 40.366 µs
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Clone/FlexStr%200.10%20(LocalStr%20-%20Optimized)/500/report/index.html)

> Mean 261.05 µs 261.35 µs 261.68 µs
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Clone/FlexStr%200.10%20(LocalStr%20-%20Boxed)/100/report/index.html)

> Mean 35.240 ns 36.119 ns 36.989 ns
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Import%20as%20owned%20and%20destroy/Cow_'_,%20str_/100/report/index.html)

> Mean 64.787 ns 65.632 ns 66.489 ns
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Import%20as%20owned%20and%20destroy/FlexStr%200.10%20(LocalStr%20-%20Optimized)/100/report/index.html)

> Mean 39.107 ns 39.875 ns 40.630 ns
>
> — [github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee…](https://github.com/nu11ptr/flexstr/blob/757873497c42c8811c59feb7bba0d5943ee26c63/docs/criterion/Import%20as%20owned%20and%20destroy/FlexStr%200.10%20(LocalStr%20-%20As%20is)/100/report/index.html)

> let uut = flexstr::SharedStr::from_borrowed(*fixture);
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/benches/clone.rs)

</details>
