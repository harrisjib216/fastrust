# ecow (EcoString, 16-byte clone-on-write string)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> 16-byte clone-on-write string from the Typst compiler: clones in a flat 11 ns at any heap length, or 0.5 ns inline, vs 18 to 24 ns for String.

| | |
|---|---|
| **Beats** | String for creating and cloning strings |
| **Claimed result** | No numbers published in text. Chart readings, clone: about 0.5 ns vs 18 ns for String at 1 to 15 bytes, about 11 ns vs 18 to 24 ns for 16- to 504-byte heap strings (derived from page data); create from &str: about 6 to 7 ns vs 14 ns inline, about 22 to 28 ns vs 14 to 19 ns on the heap (derived from page data); equality and access on par with String. Size: 16 bytes against 24. |
| **Workload** | string-rosetta-rs criterion groups: EcoString::from(&str) vs String::from, cloning an existing value, == against a clone, and access, for strings of 0 to 504 bytes. |
| **Metric** | time (charts only); memory |
| **Measured** | 2026-03-09 |
| **Last commit** | 2026-11-19 |
| **Platforms** | All Rust targets; no_std with alloc |
| **Install** | cargo add ecow |
| **Links** | [repository](https://github.com/typst/ecow) · [documentation](https://docs.rs/ecow) · [benchmark](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md) |

## Verdict

In an independent criterion benchmark, cloning an EcoString charted at about 0.5 ns up to 15 bytes and a flat 11 ns for heap strings of any length, against 18 to 24 ns for String, which bears out the README's claim that it is cheap to clone even when spilled. Creating a heap EcoString cost about 1.5 times String, which the claim does not cover.

**Why tier D:** Independent criterion benchmark with public code, but the results are SVG charts with no hardware or toolchain stated; the figures here are read from the charts' plotted point coordinates.

## Use it when

- Values are cloned often and rarely mutated, such as identifiers in a compiler or interpreter
- Memory per value matters: 16 bytes against 24 for String, and Option<EcoString> stays the same size

## Skip it when

- Strings are created once and not cloned: heap EcoString creation charted about 1.5 times slower than String
- Most strings are 16 to 23 bytes: EcoString spills to the heap at 16 bytes where hipstr and compact_str keep 23 or 24 inline

## How it is fast

EcoString stores up to 15 bytes inline in a 16-byte value; longer strings become an EcoVec<u8>, two words pointing at a single allocation that holds a reference count, the capacity and the bytes. Cloning copies the 16 bytes or bumps the count, and the bytes are copied only when a shared string is mutated.

## What it costs

- Uses unsafe code (checked with Miri per string-rosetta-rs)
- Atomic reference counting on heap clones and drops
- Mutating a shared string copies it first

## Problems with the evidence

- Results are SVG charts only; the figures are read from plotted point coordinates on a log axis, accurate to a few percent
- The run used ecow 0.2.6; the current release is 0.3.1, whose changes are API additions rather than a new representation
- No hardware, OS or rustc version stated
- The rosetta-rs maintainers note that O(1)-clone types are slower for one-off allocations

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-05</summary>

> `String`                                              | 24 bytes | **Y** | \-       | N              | **Y**   | \-     | Universal
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> [`ecow`](https://crates.io/crates/ecow)               | 16 bytes | **Y** | 15 bytes | N              | **Y**   | **Y** (miri) | O(1) clone unless mutated, Space optimized for `Option<_>`
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> O(1) clones are important when doing a lot of clones.  For one-off allocations, they are slower.
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> [!`clone`]
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> Average time (ns)
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/clone/report/lines.svg)

> EcoString::from
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/clone/report/lines.svg)

> name = "ecow" version = "0.2.6"
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab…](https://github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab9c86bd1d01294521ae/Cargo.lock)

> It takes up 16 bytes of space. It has 15 bytes of inline storage and starting from 16 bytes it becomes an `EcoVec<u8>`.
>
> — [github.com/typst/ecow/blob/3b35b3b9e890e57f38be58302ba9bd49caf1a63c…](https://github.com/typst/ecow/blob/3b35b3b9e890e57f38be58302ba9bd49caf1a63c/README.md)

> is efficient to clone even when spilled, and at the same time mutable.
>
> — [github.com/typst/ecow/blob/3b35b3b9e890e57f38be58302ba9bd49caf1a63c…](https://github.com/typst/ecow/blob/3b35b3b9e890e57f38be58302ba9bd49caf1a63c/README.md)

</details>
