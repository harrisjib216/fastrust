# kstring (KString, inline key string)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> Deprecated map-key string: 1- to 15-byte keys are created 2.5 to 5x faster than String and clone in 1.3 ns vs 18 ns; longer keys gain little.

| | |
|---|---|
| **Beats** | String for short map keys |
| **Claimed result** | No numbers published in text. Chart readings, create from &str: about 2.7 to 6.1 ns vs 13.8 to 15.4 ns for String at 1 to 15 bytes, about 15 ns vs 14 ns from 16 to 64 bytes (derived from page data); clone: about 1.3 ns vs 7 to 18.5 ns at 0 to 15 bytes, about 16 to 17 ns vs 18 to 19 ns from 16 to 64 bytes (derived from page data); == against a clone: about 0.3 ns vs 1.9 to 2.3 ns inline, about 2.8 ns vs 1.9 ns from 16 to 25 bytes (derived from page data). |
| **Workload** | string-rosetta-rs criterion groups: KString::from_ref(&str) vs String::from, cloning an existing value, and == against a clone, for strings of 0 to 504 bytes, with kstring's default features (15-byte inline limit, Box<str> heap storage). |
| **Metric** | time (charts only) |
| **Measured** | 2026-03-09 |
| **Last commit** | 2026-09-18 |
| **Platforms** | All Rust targets (15-byte inline limit by default, 22 with max_inline) |
| **Install** | cargo add kstring |
| **Links** | [repository](https://github.com/cobalt-org/kstring) · [documentation](https://docs.rs/kstring) · [benchmark](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md) |

## Verdict

An independent criterion benchmark bears out the inline path: for 1- to 15-byte strings a KString was created in about 3 to 6 ns against 14 to 15 ns for String and cloned in 1.3 ns against 18. Past 15 bytes it is a Box<str>, with creation on par, clones about 10% cheaper and equality slower, and its author deprecated the crate in September 2026.

**Why tier D:** Independent criterion benchmark with public code, but the results are SVG charts with no hardware or toolchain stated; the figures here are read from the charts' plotted point coordinates.

## Use it when

- Existing code already uses it and most keys are 15 bytes or shorter
- Many keys are struct field names or other &'static str that should not be copied

## Skip it when

- New code: the author deprecated it and points to string-rosetta-rs for alternatives such as compact_str and hipstr
- Keys are mostly longer than 15 bytes: creation charted on par with String and equality slower
- Empty strings dominate: String::new charted at about 0.75 ns against 4.6 ns for an empty KString (derived from page data)

## How it is fast

KString keeps strings of up to 15 bytes (22 with max_inline) inside its 24-byte value, holds &'static str without copying, and stores longer strings as a Box<str> (or Arc<str> with the arc feature). Short keys therefore need no allocation to create or clone.

## What it costs

- Uses unsafe code by default through its unsafe feature (checked with Miri and proptest per string-rosetta-rs)
- Immutable
- Deprecated: no further development expected

## Problems with the evidence

- Results are SVG charts only; the figures are read from plotted point coordinates on a log axis, accurate to a few percent
- No hardware, OS or rustc version stated; the run (2026-03-09) used kstring 2.0.2, and the changelog lists only an assert change and the deprecation since
- The benchmark uses default features; max_inline and arc change both the inline limit and the clone cost
- Microbenchmarks on fixed strings, not application workloads

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> `String`                                              | 24 bytes | **Y** | \-       | N              | **Y**   | \-     | Universal
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> [`kstring`](https://crates.io/crates/kstring)         | 24 bytes | **Y** | 15 bytes | **Y**          | N       | Optional (miri, proptest)  | Optional O(1) clone, optional 22 byte small string, Ref/Cow API for preserving `&'static str`
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> [!`new`]
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> [!`clone`]
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> [!`self_eq`]
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> Average time (ns)
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/clone/report/lines.svg)

> KString::from_ref
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/clone/report/lines.svg)

> KString::from_ref
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/new/report/lines.svg)

> KString::from_ref
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/self_eq/report/lines.svg)

> // kstring's max small-string size
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/benches/fixture.rs)

> name = "kstring" version = "2.0.2"
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab…](https://github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab9c86bd1d01294521ae/Cargo.lock)

> Key String: Optimized for map keys.
>
> — [github.com/cobalt-org/kstring/blob/8a6ac9b0345569cbb03b60a218dfe54d…](https://github.com/cobalt-org/kstring/blob/8a6ac9b0345569cbb03b60a218dfe54dfa9684b5/README.md)

> Inline small strings rather than going to the heap.
>
> — [github.com/cobalt-org/kstring/blob/8a6ac9b0345569cbb03b60a218dfe54d…](https://github.com/cobalt-org/kstring/blob/8a6ac9b0345569cbb03b60a218dfe54dfa9684b5/README.md)

> Use `Box<str>` rather than `String` to use less memory.
>
> — [github.com/cobalt-org/kstring/blob/8a6ac9b0345569cbb03b60a218dfe54d…](https://github.com/cobalt-org/kstring/blob/8a6ac9b0345569cbb03b60a218dfe54dfa9684b5/README.md)

> Deprecated, for alternatives, see https://github.com/rosetta-rs/string-rosetta-rs
>
> — [github.com/cobalt-org/kstring/blob/8a6ac9b0345569cbb03b60a218dfe54d…](https://github.com/cobalt-org/kstring/blob/8a6ac9b0345569cbb03b60a218dfe54dfa9684b5/README.md)

> ## [2.0.5] - 2026-09-18
>
> — [github.com/cobalt-org/kstring/blob/8a6ac9b0345569cbb03b60a218dfe54d…](https://github.com/cobalt-org/kstring/blob/8a6ac9b0345569cbb03b60a218dfe54dfa9684b5/CHANGELOG.md)

</details>
