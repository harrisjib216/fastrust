# imstr (ImString)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> Arc<String> plus a range: clones charted 1.7-2.2x faster than String but no faster than std's Arc<str>, and creation about 2.3x slower.

| | |
|---|---|
| **Beats** | String, with std's Arc<str> as the obvious shared alternative |
| **Claimed result** | No numbers published in text. Chart readings, clone: about 10.9 ns at every length, the same as Arc<str>, vs 18 to 19 ns for String at 1 to 64 bytes and 24 ns at 500 bytes (derived from page data); create from &str: about 33 to 34 ns vs 14 to 15 ns for String at 1 to 64 bytes, 38 vs 19 ns at 500 bytes and 22 vs under 1 ns for an empty string (derived from page data); equality about 2.8 ns vs 1.9 ns (derived from page data). Size: 24 bytes, like String. |
| **Workload** | string-rosetta-rs criterion benchmarks, one thread: create from a &str (new), clone an existing value, and compare a value with itself (self_eq), for fixtures of 0, 1, 8, 15, 16, 22, 23, 24, 25, 64 and 500 bytes. |
| **Metric** | time (ns per operation, read from charts) |
| **Toolchain** | Not stated; criterion 0.8 with the repository's release profile; imstr 0.2.0 |
| **Measured** | 2026-03-09 |
| **Last commit** | 2024-01-28 |
| **Platforms** | All Rust targets with std; storage generic over Arc<String> or Rc<String> |
| **Install** | cargo add imstr |
| **Links** | [repository](https://github.com/xfbs/imstr) · [documentation](https://docs.rs/imstr) · [benchmark](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md) |

## Verdict

In string-rosetta-rs's March 2026 run, cloning an ImString charted at a flat 10.9 ns at every length against 18 to 19 ns for String (24 ns at 500 bytes), so the cheap clone holds; but std's Arc<str> charted the same 10.9 ns, and creating an ImString from &str cost about 33 to 34 ns against 14 to 15 ns for String, since it allocates a String and then the Arc around it. Its one advantage over Arc<str>, zero-copy slicing, was not benchmarked, and the crate has had no release since April 2023.

**Why tier D:** Independent criterion benchmark with public code, but the results are SVG charts with no hardware or toolchain stated; the figures here are read from the charts' plotted point coordinates.

## Use it when

- A parser cuts one large input into many owned substrings that must outlive the borrow of the input
- You want an owned, cheaply cloned string with String's API and copy-on-write mutation, with Rc storage where atomics are not needed

## Skip it when

- You only need cheap clones: std's Arc<str> or Rc<str> charted the same clone time and allocates once instead of twice
- Strings are created far more often than cloned
- You want a maintained dependency

## How it is fast

An ImString is a shared pointer to a String plus a byte range into it, so cloning bumps a reference count and slicing narrows the range, neither copying bytes. Mutating a string that is not shared happens in place; a shared one is copied first.

## What it costs

- Two allocations per new string (the String buffer and the shared pointer around it), and no small-string inline storage
- A slice keeps the whole original buffer alive

## Problems with the evidence

- Only chart data, read from plotted coordinates on log-scale axes, with no hardware or toolchain stated
- The README lists the features that set it apart (zero-copy slices, generic storage) but publishes no numbers; the rosetta benchmark measures only create, clone, access and equality
- The rosetta README's feature table still shows question marks for imstr

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-08</summary>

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

> [`imstr`](https://crates.io/crates/imstr)             | 24 bytes | ?     | ?        | ?              | ?       | ?  | ?
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> group.bench_with_input(BenchmarkId::new("Arc<str>", len), &len, |b, _| {
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/benches/clone.rs)

> ImString::from
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/clone/report/lines.svg)

> ImString::from
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/new/report/lines.svg)

> name = "imstr" version = "0.2.0"
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab…](https://github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab9c86bd1d01294521ae/Cargo.lock)

> Internally, the crate uses a standard library string stored in a smart pointer, and a range into that `String`.  This allows for cheap zero-copy cloning and slicing of the string.
>
> — [github.com/xfbs/imstr/blob/e9c1cf95efc403c84401e35db3a1dff8ee573a72…](https://github.com/xfbs/imstr/blob/e9c1cf95efc403c84401e35db3a1dff8ee573a72/README.md)

> **Efficient Cloning**: The crate's architecture enables low-cost (zero-copy) clone and slice creation, making it ideal for parsing strings that are widely shared.
>
> — [github.com/xfbs/imstr/blob/e9c1cf95efc403c84401e35db3a1dff8ee573a72…](https://github.com/xfbs/imstr/blob/e9c1cf95efc403c84401e35db3a1dff8ee573a72/README.md)

</details>
