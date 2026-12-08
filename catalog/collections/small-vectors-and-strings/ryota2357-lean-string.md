# lean_string (LeanString)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier D** (directional only) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Two-word clone-on-write String with 16 bytes inline; clones charted 1.5-3.3x faster than String, though heap strings are about 1.5x slower to create.

| | |
|---|---|
| **Beats** | String (24 bytes, deep-copying clone) |
| **Claimed result** | No numbers published in text. Chart readings, clone: about 5.6 ns vs 18 to 19 ns for String at 1 to 16 bytes, about 12.7 ns vs 18 to 24 ns for 22- to 500-byte heap strings (derived from page data); create from &str: about 10 to 11 ns vs 14 to 15 ns at 1 to 15 bytes, about 21 to 26 ns vs 14 to 19 ns on the heap (derived from page data); equality on par with String. Size: 16 bytes against 24. |
| **Workload** | string-rosetta-rs criterion benchmarks, one thread: create from a &str (new), clone an existing value, and compare a value with itself (self_eq), for fixtures of 0, 1, 8, 15, 16, 22, 23, 24, 25, 64 and 500 bytes. |
| **Metric** | time (ns per operation, read from charts) |
| **Toolchain** | Not stated; criterion 0.8 with the repository's release profile; lean_string 0.5.1 |
| **Measured** | 2026-03-09 |
| **Last commit** | 2026-10-12 |
| **Platforms** | All Rust targets, no_std with alloc; 16 bytes inline on 64-bit, 8 on 32-bit; MSRV 1.88 |
| **Install** | cargo add lean_string |
| **Links** | [repository](https://github.com/ryota2357/lean_string) · [documentation](https://docs.rs/lean_string) · [benchmark](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md) |

## Verdict

In the independent string-rosetta-rs run of March 2026 (lean_string 0.5.1), cloning a LeanString charted at about 5.6 ns up to its 16-byte inline limit and a flat 12.7 ns for heap strings of any length, against 18 to 19 ns for String (24 ns at 500 bytes), which bears out the O(1) shared-buffer clone. Creating one from &str was quicker than String inline (about 10 to 11 ns against 14 to 15 ns) but about 1.5 times slower on the heap, and equality was level. Inline creation has been reworked twice since, with first-party claims of 2x to 5x over the measured version that have not been checked against String.

**Why tier D:** Independent criterion benchmark with public code, but the results are SVG charts with no hardware or toolchain stated; the figures here are read from the charts' plotted point coordinates, and the measured version is three releases old.

## Use it when

- Strings are cloned often (AST identifiers, config keys, values shared between structures) and many are 16 bytes or shorter
- Memory matters: 16 bytes per value against 24, with Option<LeanString> the same size

## Skip it when

- Strings are built once and never cloned: heap creation charted slower than String
- Shared strings are mutated often, which copies the buffer each time it is shared
- You need String's exact growth and capacity behaviour (the heap buffer grows 1.5x, not 2x)

## How it is fast

A LeanString is two words: strings up to 16 bytes are stored in those words, longer ones in a reference-counted heap buffer, and &'static str is referenced without copying. Cloning a heap string bumps the count instead of allocating and copying, and mutating a shared buffer copies it first (clone on write).

## What it costs

- Uses unsafe code for the packed representation
- Heap strings carry a reference count, and every clone or drop of a heap string is an atomic operation

## Problems with the evidence

- Only chart data: string-rosetta-rs publishes SVG line charts, so the values are read from plotted coordinates on log-scale axes
- Measured lean_string 0.5.1; 0.7.0 and 0.8.0 claim inline creation 2x to 5x faster than before, which may now beat String by more, but nothing independent has re-measured it
- Microbenchmarks of single operations on one machine with unknown hardware and toolchain

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> `String`                                              | 24 bytes | **Y** | \-       | N              | **Y**   | \-     | Universal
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

> [`lean_string`](https://crates.io/crates/lean_string) | 16 bytes | **Y** | 16 bytes | **Y**          | **Y**   | **Y** (miri, proptest)  | O(1) clone unless mutated, Space optimized for `Option<_>`
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> LeanString::from
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/clone/report/lines.svg)

> LeanString::from
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/new/report/lines.svg)

> name = "lean_string" version = "0.5.1"
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab…](https://github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab9c86bd1d01294521ae/Cargo.lock)

> // lean_string's max small-string size     "1234567890123456",
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/benches/fixture.rs)

> When a `LeanString` is cloned, the heap buffer is shared.
>
> — [github.com/ryota2357/lean_string/blob/5dd94ea84b9cb3e53737a5d7d4f10…](https://github.com/ryota2357/lean_string/blob/5dd94ea84b9cb3e53737a5d7d4f10d74a8f6285c/README.md)

> Performance-oriented, tuned by inspecting the generated assembly.
>
> — [github.com/ryota2357/lean_string/blob/5dd94ea84b9cb3e53737a5d7d4f10…](https://github.com/ryota2357/lean_string/blob/5dd94ea84b9cb3e53737a5d7d4f10d74a8f6285c/README.md)

> Heap based string grows at a rate of 1.5x
>
> — [github.com/ryota2357/lean_string/blob/5dd94ea84b9cb3e53737a5d7d4f10…](https://github.com/ryota2357/lean_string/blob/5dd94ea84b9cb3e53737a5d7d4f10d74a8f6285c/README.md)

> Creating a string short enough to be stored inline is even faster on 64-bit little-endian targets, as it is now assembled in registers instead of copied with `memcpy` (about 2x for lengths near the inline limit on aarch64, and about 5x for most lengths on x86_64).
>
> — [github.com/ryota2357/lean_string/blob/5dd94ea84b9cb3e53737a5d7d4f10…](https://github.com/ryota2357/lean_string/blob/5dd94ea84b9cb3e53737a5d7d4f10d74a8f6285c/CHANGELOG.md)

</details>
