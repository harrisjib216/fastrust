# compact_str (CompactString, 24-byte inline string)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Mutable String replacement that stores strings up to 24 bytes inline in the same 24 bytes; avoids allocations for short strings.

| | |
|---|---|
| **Beats** | String for short strings |
| **Claimed result** | No numbers published in text. Stores up to 24 bytes inline in a value the same size as String. |
| **Workload** | string-rosetta-rs: creating, cloning, accessing and comparing strings of varying length (charts only). |
| **Metric** | memory; time (charts only) |
| **Measured** | 2026-03-09 |
| **Adoption** | 877 stars |
| **Last commit** | 2026-07-13 |
| **Platforms** | All Rust targets (12-byte inline limit on 32-bit); no_std |
| **Install** | cargo add compact_str |
| **Links** | [repository](https://github.com/ParkMyCar/compact_str) · [documentation](https://docs.rs/compact_str) · [benchmark](https://github.com/rosetta-rs/string-rosetta-rs) |

## Verdict

The memory property is certain: strings up to 24 bytes are stored inline in a type the size of String, so they need no allocation. The README's claim that this makes it more performant has no published numbers, and the third-party comparison it points to shows results only as charts.

**Why tier B:** Independent text numbers exist: rust-string-bench, a public criterion suite from outside the compact_str project, published compact_str 0.9 against String with the date, Rust version, CPU and OS. The project itself publishes no numbers, and string-rosetta-rs shows only charts.

## Use it when

- Parsing or deserializing many short strings that you may later mutate.
- Option<CompactString> fields where the niche keeps the size at 24 bytes.

## Skip it when

- Strings are cloned far more than created: clone is O(n); an O(1)-clone type such as ecow or arcstr fits better.
- Profiling has not shown string allocation as a cost: the rosetta-rs maintainers suggest String by default.

## How it is fast

The last byte of the 24-byte value doubles as a discriminant and length, so up to 24 bytes of text fit inline with no heap pointer. Short-string creation and clone copy with two overlapping fixed-width loads and stores instead of calling memcpy, and accesses use branchless selection between inline and heap layouts.

## What it costs

- Uses unsafe code (tested with miri, proptest and fuzzing per string-rosetta-rs).
- Heap strings grow by 1.5x rather than 2x, which can mean more reallocations for strings built by repeated pushes.

## Problems with the evidence

- Speed claims are unquantified in text; string-rosetta-rs results (run 2026-03-09) are SVG charts.
- string-rosetta-rs notes one competitor (smartstring) was skipped in the access benchmark for being slow, which shows inline-string designs differ a lot; measure before switching.
- rust-string-bench, a criterion comparison from outside the compact_str project (2026-02-23, Rust 1.93.1, AMD 5800X, Arch Linux), timed compact_str 0.9 against String on 12-byte strings: construction from &str 5.4 vs 7.2 ns and clone 0.5 vs 6.5 ns, but replace 15.8 vs 10.8 ns and to_lowercase 129.6 vs 32.8 ns; at 1,000 bytes clone was 15.8 vs 10.6 ns.

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-10</summary>

> Stores up to 24 bytes on the stack
>
> — [github.com/ParkMyCar/compact_str/blob/main/compact_str/README.md](https://github.com/ParkMyCar/compact_str/blob/main/compact_str/README.md)

> don't have to heap allocate so it's more performant.
>
> — [github.com/ParkMyCar/compact_str/blob/main/compact_str/README.md](https://github.com/ParkMyCar/compact_str/blob/main/compact_str/README.md)

> *(`smartstring` is skipped due to how slow it is)*
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/master/README.md](https://github.com/rosetta-rs/string-rosetta-rs/blob/master/README.md)

> _2026-02-23, rust 1.93.1, Arch Linux, AMD 5800X_
>
> — [github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2…](https://github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2f1b50ffd1a227ecd981/README.md)

> from &str len=12                  1.00      5.4±0.01ns    2.46     13.4±0.02ns    2.52     13.7±0.04ns    1.36      7.4±0.01ns    1.32      7.2±0.00ns    1.84     10.0±0.36ns
>
> — [github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2…](https://github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2f1b50ffd1a227ecd981/README.md)

> clone len=12                      1.00      0.5±0.00ns    1.99      0.9±0.00ns    1.94      0.9±0.00ns    6.14      2.8±0.00ns    14.33     6.5±0.02ns    15.08     6.8±0.00ns
>
> — [github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2…](https://github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2f1b50ffd1a227ecd981/README.md)

> &str to_lowercase self len=12     4.83    129.6±0.27ns    1.47     39.5±0.48ns    1.00     26.9±0.09ns    1.41     37.9±0.04ns    1.22     32.8±0.02ns    1.39     37.4±0.20ns
>
> — [github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2…](https://github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2f1b50ffd1a227ecd981/README.md)

> &str replace len=12               2.19     15.8±0.01ns    2.79     20.1±0.11ns    1.00      7.2±0.01ns    2.44     17.6±0.01ns    1.50     10.8±0.05ns    1.84     13.3±0.13ns
>
> — [github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2…](https://github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2f1b50ffd1a227ecd981/README.md)

> clone len=1000                    5.17     15.8±0.07ns    5.43     16.6±0.01ns    1.87      5.7±0.01ns    1.00      3.1±0.03ns    3.48     10.6±0.02ns    2.23      6.8±0.03ns
>
> — [github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2…](https://github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2f1b50ffd1a227ecd981/README.md)

> compact_str = "0.9"
>
> — [github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2…](https://github.com/alexheretic/rust-string-bench/blob/617252a3ec947475c15f2f1b50ffd1a227ecd981/Cargo.toml)

</details>
