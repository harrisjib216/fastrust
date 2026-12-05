# hipstr (HipStr, shared string with 23 bytes inline)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Shared copy-on-write String alternative with 23 bytes inline: clones in about 0.7 ns vs 18 ns for String, but heap creation costs about 2.5x.

| | |
|---|---|
| **Beats** | String for creating, cloning and comparing strings |
| **Claimed result** | No numbers published in text. Chart readings, clone: about 0.7 ns vs 18 ns for String at 1 to 23 bytes, about 14 ns vs 18 to 24 ns for 24- to 504-byte heap strings (derived from page data); create from &str: about 3 to 6 ns vs 14 ns inline, about 35 to 40 ns vs 14 to 19 ns on the heap (derived from page data); equality with a clone: about 5 ns vs 2 ns inline, about 2.5 ns vs 6 ns at 504 bytes (derived from page data). |
| **Workload** | string-rosetta-rs criterion groups: HipStr::from(&str) vs String::from, cloning an existing value, == against a clone, and access, for strings of 0 to 504 bytes. |
| **Metric** | time (charts only) |
| **Measured** | 2026-03-09 |
| **Last commit** | 2026-12-01 |
| **Platforms** | 32- and 64-bit, little- and big-endian targets (23-byte inline limit on 64-bit); no_std with alloc |
| **Install** | cargo add hipstr |
| **Links** | [repository](https://github.com/polazarus/hipstr) · [documentation](https://docs.rs/hipstr) · [benchmark](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md) |

## Verdict

An independent benchmark shows the cheap clone: about 0.7 ns against about 18 ns for String up to 23 bytes, and flat for heap strings of any length. But creating a heap HipStr from &str took about 2.5 times as long as String, equality on inline strings was slower, the results are charts only, and they were measured on 0.8.0, before the 0.9.0 rewrite.

**Why tier D:** Independent criterion benchmark with public code, but the results are SVG charts with no hardware or toolchain stated; the figures here are read from the charts' plotted point coordinates.

## Use it when

- Strings are cloned or sliced far more often than they are created, such as names and tokens shared across data structures
- Many strings are 23 bytes or shorter and you want them stored without an allocation

## Skip it when

- Strings are built once from &str and rarely cloned: heap HipStr creation charted at about 2.5 times String's cost
- Hot equality checks on short strings: inline comparisons charted slower than String
- You need a settled API: 0.9.0 is a rewrite and 0.10 is in alpha

## How it is fast

A 24-byte value that holds up to 23 bytes inline, borrows a &'static str, or points to a reference-counted heap buffer. Cloning an inline value copies the 24 bytes and cloning a heap value bumps a count, where String allocates and copies; slicing a heap value shares the buffer instead of copying.

## What it costs

- Uses unsafe code for tagged pointers and bit-packed inline storage (tested with Miri and loom)
- Atomic reference counting on heap clones and drops by default; the Local* aliases use Rc
- Mutating a shared value copies it first (copy-on-write)

## Problems with the evidence

- Results are SVG charts only; the figures are read from plotted point coordinates on a log axis, accurate to a few percent
- The run (2026-03-09) used hipstr 0.8.0; 0.9.0 (2026-11-28) rewrote the crate, so current performance is unmeasured
- No hardware, OS or rustc version stated
- Microbenchmarks on fixed strings, not application workloads

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-05</summary>

> [`hipstr`](https://crates.io/crates/hipstr)           | 24 bytes | **Y** | 23 bytes | **Y**          | **Y**   | **Y** (miri) | O(1) clone, O(1) substring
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

> HipStr::from
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/clone/report/lines.svg)

> name = "hipstr" version = "0.8.0"
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab…](https://github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab9c86bd1d01294521ae/Cargo.lock)

> cheap to clone, to borrow and to slice, with small strings stored inline
>
> — [github.com/polazarus/hipstr/blob/67769c555f2d4818a265136f2bae773961…](https://github.com/polazarus/hipstr/blob/67769c555f2d4818a265136f2bae7739617bc6af/README.md)

> | 3 words (`Hip*`) | 23 bytes | yes | yes | yes (no copy) |
>
> — [github.com/polazarus/hipstr/blob/67769c555f2d4818a265136f2bae773961…](https://github.com/polazarus/hipstr/blob/67769c555f2d4818a265136f2bae7739617bc6af/README.md)

> ## [0.9.0] - 2026-11-28
>
> — [github.com/polazarus/hipstr/blob/67769c555f2d4818a265136f2bae773961…](https://github.com/polazarus/hipstr/blob/67769c555f2d4818a265136f2bae7739617bc6af/CHANGELOG.md)

> A rewrite of the crate around one generic type
>
> — [github.com/polazarus/hipstr/blob/67769c555f2d4818a265136f2bae773961…](https://github.com/polazarus/hipstr/blob/67769c555f2d4818a265136f2bae7739617bc6af/CHANGELOG.md)

</details>
