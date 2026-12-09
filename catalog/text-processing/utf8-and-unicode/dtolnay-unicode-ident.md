# unicode-ident (XID_Start / XID_Continue lookup)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `(MIT OR Apache-2.0) AND Unicode-3.0` · 🟢 active

> Unicode identifier-character lookup (UAX #31) that answers XID_Start/XID_Continue in under half a nanosecond, 4.5x to 10.6x faster than unicode-xid in its author's benchmark.

| | |
|---|---|
| **Beats** | The unicode-xid crate (binary search over a sorted table of character ranges), measured from a fork updated to Unicode 18.0.0 |
| **Claimed result** | Cost per call at 0%, 1%, 10% and 100% non-ASCII input: unicode-ident 0.36, 0.37, 0.37 and 0.43 ns; unicode-xid 1.63, 1.70, 1.82 and 4.56 ns, so about 4.5x, 4.6x, 4.9x and 10.6x faster (derived from page data). ucd-trie took 1.01 to 1.09 ns, roaring 1.91 to 2.67 ns and fst 22.0 ns at 0% non-ASCII. Static tables: 10.4 K for unicode-ident against 12.2 K for unicode-xid. |
| **Workload** | is_xid_start and is_xid_continue on every char of a 500,000-character random string, at 0%, 1%, 10% and 100% non-ASCII; time per call is criterion time minus a loop that only decodes the chars, divided by one million calls |
| **Metric** | time per call (ns) |
| **Toolchain** | cargo criterion (rustc version not stated in the README) |
| **Measured** | 2026-02 |
| **Last commit** | 2026-12-06 |
| **Platforms** | Any Rust target; no_std; MSRV 1.71 |
| **Install** | cargo add unicode-ident |
| **Links** | [repository](https://github.com/dtolnay/unicode-ident) · [documentation](https://docs.rs/unicode-ident) · [benchmark](https://github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1f98847501d1/README.md) |

## Verdict

In the README's criterion table one XID_Start plus XID_Continue check costs 0.36 to 0.43 ns against 1.63 to 4.56 ns for unicode-xid, about 4.5x faster on ASCII-heavy input and 10.6x on all-non-ASCII input, with slightly less static storage. It also beat ucd-trie, fst and roaring at every mix.

**Why tier C:** First-party criterion benchmark whose source is in the repository, but the README names no CPU, OS or rustc version; the per-call figures are computed by subtracting a baseline loop.

## Use it when

- Lexers, parsers and proc-macro tooling that classify identifier characters on hot paths
- You want the fastest of the published options with no dependencies and no_std support

## Skip it when

- You need Unicode properties other than XID_Start and XID_Continue (for example ID_Start or general categories)
- Your identifiers are ASCII-only, where a byte-range check is simpler

## How it is fast

Both properties live in a single two-level trie: one index level points into leaf bitmaps of 512-bit chunks, deduplicated and shared between XID_Start and XID_Continue (137 unique chunks), so a lookup is two table loads and a bit test. unicode-xid instead binary-searches a sorted array of character ranges.

## What it costs

- Only the two identifier properties; other Unicode properties need another crate
- Tables are tied to one Unicode version per release

## Problems with the evidence

- First-party numbers with no hardware or toolchain on the page; the commit that last updated the timings (511b905, 2026-02-15) says Rust 1.93.1 and a Threadripper 9975WX, but the README does not
- The baseline is a dtolnay-contrib branch of unicode-xid updated to Unicode 18.0.0 (patched in Cargo.toml), not the published crate
- Sub-nanosecond figures come from subtracting a decode-only baseline loop, so small differences are within noise; the static-storage column was updated for Unicode 18 later than the timings

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> | **`unicode-ident`** | 10.4 K | 0.36 ns | 0.37 ns | 0.37 ns | 0.43 ns |
>
> — [github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1…](https://github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1f98847501d1/README.md)

> | **`unicode-xid`** | 12.2 K | 1.63 ns | 1.70 ns | 1.82 ns | 4.56 ns |
>
> — [github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1…](https://github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1f98847501d1/README.md)

> | **`ucd-trie`** | 10.8 K | 1.01 ns | 0.73 ns | 0.97 ns | 1.09 ns |
>
> — [github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1…](https://github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1f98847501d1/README.md)

> | **`fst`** | 149 K | 22.0 ns | 21.9 ns | 20.9 ns | 10.5 ns |
>
> — [github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1…](https://github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1f98847501d1/README.md)

> | **`roaring`** | 66.1 K | 1.91 ns | 1.90 ns | 1.94 ns | 2.67 ns |
>
> — [github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1…](https://github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1f98847501d1/README.md)

> | | static storage | 0% nonascii | 1% | 10% | 100% nonascii |
>
> — [github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1…](https://github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1f98847501d1/README.md)

> Source code for the benchmark is provided in the *bench* directory of this repo and may be repeated by running `cargo criterion`.
>
> — [github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1…](https://github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1f98847501d1/README.md)

> The non-baseline bench functions // each make one million function calls (2 calls per character, 500K characters // in the strings created by gen_string).
>
> — [github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1…](https://github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1f98847501d1/benches/xid.rs)

> unicode-xid = { git = "https://github.com/dtolnay-contrib/unicode-xid", branch = "unicode18.0.0" }
>
> — [github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1…](https://github.com/dtolnay/unicode-ident/blob/af52e0d5559b264be031e00755ce1f98847501d1/Cargo.toml)

</details>
