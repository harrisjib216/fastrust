# arcstr (ArcStr, thin reference-counted string)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT OR Zlib` · 🟡 stale

> Thin (8-byte) reference-counted string with const literals: clones in about 15 ns vs 18 to 24 ns for String, but slower than Arc<str>'s 11 ns.

| | |
|---|---|
| **Beats** | Arc<str>, which it aims to replace, and String for cloning shared strings |
| **Claimed result** | No numbers published in text. Chart readings, clone: about 15 ns for 1- to 504-byte strings vs 11 ns for Arc<str> and 18 to 24 ns for String (derived from page data); create from &str: about 23 to 29 ns, the same as Arc<str>, vs 14 to 19 ns for String (derived from page data); == against a clone: about 0.3 ns at any length vs 1.9 to 6.6 ns for Arc<str> and String (derived from page data). Size: 8 bytes against 24. |
| **Workload** | string-rosetta-rs criterion groups: ArcStr::from(&str) vs String::from and Arc<str>::from, cloning an existing value, and == against a clone, for strings of 0 to 504 bytes. arcstr::literal! values are not benchmarked. |
| **Metric** | time (charts only); memory |
| **Measured** | 2026-03-09 |
| **Last commit** | 2024-05-06 |
| **Platforms** | All Rust targets; no_std with alloc; MSRV 1.57 |
| **Install** | cargo add arcstr |
| **Links** | [repository](https://github.com/thomcc/arcstr) · [documentation](https://docs.rs/arcstr) · [benchmark](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md) |

## Verdict

In an independent criterion benchmark an ArcStr clone charted at about 15 ns at every length, cheaper than String's 18 to 24 ns but slower than Arc<str>'s 11 ns, against the docs' claim of lower reference-counting overhead than Arc. Equality with a clone was near-free and creation matched Arc<str>, at about 1.6 times String's cost.

**Why tier D:** Independent criterion benchmark with public code, but the results are SVG charts with no hardware or toolchain stated; the figures here are read from the charts' plotted point coordinates.

## Use it when

- Immutable strings are shared and cloned often, or many are stored and 8 bytes per handle matters
- Many values are compile-time literals: arcstr::literal! gives them without allocation or atomic operations (not covered by the benchmark)
- Clones of the same string are compared for equality often

## Skip it when

- Clone speed on dynamic strings is the goal: Arc<str> charted faster, and ecow or hipstr inline short strings as well
- Strings are created once and rarely cloned: creation charted at about 1.6 times String's cost (derived from page data)
- You need mutation, Weak references or make_mut

## How it is fast

ArcStr is a single pointer to a heap block holding a reference count and a length (each carrying a static-data flag bit) followed by the bytes, so it takes 8 bytes where Arc<str> and String take 16 and 24. Cloning bumps the count instead of copying, values from arcstr::literal! live in read-only memory and skip the atomics entirely, and comparing two clones can stop at pointer equality.

## What it costs

- Uses unsafe code for its custom heap layout
- Atomic reference counting on dynamic clones and drops
- Immutable, with no Weak or make_mut

## Problems with the evidence

- Results are SVG charts only; the figures are read from plotted point coordinates on a log axis, accurate to a few percent
- No hardware, OS or rustc version stated; one run (2026-03-09) with arcstr 1.2.0, which is still the current release
- The ArcStr docs say clone carries an extra branch for static values, which may explain the gap to Arc<str>; the benchmark does not test the literal path that branch exists for
- Microbenchmarks on fixed strings, not application workloads

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> `String`                                              | 24 bytes | **Y** | \-       | N              | **Y**   | \-     | Universal
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> [`arcstr`](https://crates.io/crates/arcstr)           | 8 bytes  | ?     | ?        | ?              | ?       | ?      | ?
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> O(1) clones are important when doing a lot of clones.  For one-off allocations, they are slower.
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

> ArcStr::from
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/clone/report/lines.svg)

> ArcStr::from
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/new/report/lines.svg)

> ArcStr::from
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/self_eq/report/lines.svg)

> name = "arcstr" version = "1.2.0"
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab…](https://github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab9c86bd1d01294521ae/Cargo.lock)

> It's essentially trying to be a better `Arc<str>` or `Arc<String>`, at least for most use cases.
>
> — [github.com/thomcc/arcstr/blob/faa7692b0d6662bb177b3aefa80a6a13f8975…](https://github.com/thomcc/arcstr/blob/faa7692b0d6662bb177b3aefa80a6a13f897554d/README.md)

> Lower reference counting operations are lower overhead because we don't
>
> — [github.com/thomcc/arcstr/blob/faa7692b0d6662bb177b3aefa80a6a13f8975…](https://github.com/thomcc/arcstr/blob/faa7692b0d6662bb177b3aefa80a6a13f897554d/src/arc_str.rs)

> and it imposes a extra branch in both `clone` and `drop`.
>
> — [github.com/thomcc/arcstr/blob/faa7692b0d6662bb177b3aefa80a6a13f8975…](https://github.com/thomcc/arcstr/blob/faa7692b0d6662bb177b3aefa80a6a13f897554d/src/arc_str.rs)

</details>
