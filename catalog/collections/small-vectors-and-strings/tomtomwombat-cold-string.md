# cold-string (ColdString)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Small vectors and strings](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> One-word immutable string, 8 bytes inline: collections 12-75% smaller and short strings 3-6x faster to create, but reads and longer strings are slower.

| | |
|---|---|
| **Beats** | String (24 bytes), with compact_str, smartstring, smol_str, smallstr and compact_string also measured |
| **Claimed result** | README tables, ns per operation, String vs ColdString. new: 29.64 vs 10.77 for random lengths 0..=4, 28.58 vs 6.25 at exactly 4 bytes, 28.80 vs 5.04 at 8 bytes, but 29.55 vs 33.79 at 16 bytes and 33.59 vs 37.48 at 255. as_str: 0.69 vs 1.66 at 0..=4 and 0.69 vs 0.77 at 16 bytes. eq at 4 bytes, never equal: 2.33 vs 1.31; at 16 bytes, always equal: 2.81 vs 5.72; at 32 bytes, always equal: 2.62 vs 6.68. Memory, Vec RSS bytes per string with lengths 0..=8: 37.4 for std vs 8.0. Ratios: creation 2.8x to 5.7x faster up to 8 bytes and 1.1x slower beyond, as_str 2.4x slower inline (ratios derived from page data). string-rosetta-rs charts (cold-string 0.2.0): clone about 2.8 ns vs 18 ns for String up to 8 bytes but about 24 ns vs 18 to 19 ns on the heap (derived from page data); self-equality about 5.3 ns vs 1.9 ns on the heap (derived from page data). |
| **Workload** | cold-string's own criterion benches: each iteration creates (from_str), reads (as_str), compares or measures 1,000 random strings of a length range; memory as RSS per insertion into Vec, HashSet and BTreeSet. string-rosetta-rs: create, clone and self-compare single fixtures of 0 to 500 bytes. |
| **Metric** | time (ns per operation); memory (RSS bytes per string) |
| **Hardware** | AMD Ryzen 9 5900X (README); string-rosetta-rs hardware not stated |
| **OS** | 64-bit Windows is stated for the reference-counting and Arc tables; not stated for the String comparison tables |
| **Toolchain** | Not stated; criterion 0.5, release mode |
| **Measured** | 2026-10 |
| **Last commit** | 2026-10-14 |
| **Platforms** | All Rust targets, no_std; 4 bytes and 4 inline bytes on 32-bit targets; MSRV 1.60 |
| **Install** | cargo add cold-string |
| **Links** | [repository](https://github.com/tomtomwombat/cold-string) · [documentation](https://docs.rs/cold-string) · [benchmark](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md) |

## Verdict

The memory claim stands: 8 bytes per value and 12% to 75% smaller Vec, HashSet and BTreeSet footprints in the README's RSS tables. The speed claim of '3x faster operations on inlined strings' holds for creating strings of up to 8 bytes (2.8x to 5.7x faster than String) and for comparing them (1.8x to 2.3x), but as_str on those same inline strings is 2.4x slower than String, creating heap strings is up to 1.1x slower, and comparing equal or half-equal 16- and 32-byte strings is about 1.6x to 2.5x slower. The independent string-rosetta-rs charts (version 0.2.0) also show heap clones and self-comparison slower than String.

**Why tier C:** First-party criterion benchmarks with the code in the repository and the CPU named, but no rustc version or OS for the String comparison tables; an independent string-rosetta-rs run of an older version is chart-only.

## Use it when

- You hold millions of mostly short strings (keys, tags, tokens) and memory or cache density matters more than per-access speed
- Many strings are 8 bytes or shorter and are created and compared more than read

## Skip it when

- Hot paths read the bytes (as_str) or compare longer strings: both measured slower than String
- You need to mutate strings: ColdString is immutable
- Strings are usually longer than 8 bytes and memory is not the constraint

## How it is fast

A ColdString is one tagged pointer. Up to 8 bytes live in the pointer itself, with the length recovered from trailing 0xFF bytes, so short strings need no allocation and compare as a single word. Longer strings store a variable-length length prefix and the bytes on the heap, which keeps the handle at 8 bytes but means reading the length or the bytes costs a decode and an extra memory access.

## What it costs

- Uses unsafe pointer tagging (strict provenance, tested under Miri)
- Immutable: changing a value means building a new one
- Plain ColdString clones copy heap strings; ArcColdString is needed for shared clones

## Problems with the evidence

- First-party numbers; the hardware is named but not the OS or compiler for the String tables, and String creation at about 30 ns suggests a slow system allocator (string-rosetta-rs charts String creation at about 14 ns)
- The independent string-rosetta-rs run is of version 0.2.0 from March 2026; 0.5.0 sped up equality and length decoding since
- The '3x faster' sentence in the README is not tied to a specific table

## Evidence

<details>
<summary>16 quotes from the sources, checked 2026-12-08</summary>

> A 1-word (8-byte) sized representation of immutable UTF-8 strings that in-lines up to 8 bytes.
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> In practice, the `len()` cost is only marginally slower than inline storage and is typically negligible compared to memory savings, cache density improvements, and 3x faster operations on inlined strings.
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> Benchmarks were measured using an AMD Ryzen 9 5900X 12-Core Processor (3.70 GHz).
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> Overall, `ColdString` can lead to substantial memory savings over both `String` and other short-string crates: - **12% – 67%** smaller `Vec<S>` - **35% – 67%** smaller `HashSet<S>` - **30% – 75%** smaller `BTreeSet<S>` (vs `String`) - **13% – 63%** smaller `BTreeSet<S>` (vs other crates)
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> Vec               |   0..=4 |   0..=8 |  0..=16 |  0..=32 |  0..=64 :---              |  :---:  |  :---:  |  :---:  |  :---:  |  :---:  | cold-string       |     8.0 |     8.0 |    23.2 |    33.7 |    53.4
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> std               |    35.8 |    37.4 |    45.8 |    54.2 |    70.5
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> ### Benchmark: `new` (ns/op)  | Type                             | len=0..=4 | len=0..=8 | len=0..=16 | len=0..=32 | len=0..=255 | len=4..=4 | len=8..=8 | len=16..=16 | len=32..=32 | len=255..=255 | | -------------------------------- | --------- | --------- | ---------- | ---------- | ----------- | --------- | --------- | ----------- | ----------- | ------------- | | `String`                      …
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> ### Benchmark: `as_str` (ns/op)  | Type                             | len=0..=4 | len=0..=8 | len=0..=16 | len=0..=32 | len=0..=255 | len=4..=4 | len=8..=8 | len=16..=16 | len=32..=32 | len=255..=255 | | -------------------------------- | --------- | --------- | ---------- | ---------- | ----------- | --------- | --------- | ----------- | ----------- | ------------- | | `String`                   …
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> ### Benchmark: `eq` (ns/op) Average comparison speed with a 0%, 50%, and 100% chance of them being equal. | Type                             | len=4, eq=0 | len=4, eq=0.5 | len=4, eq=1 | len=8, eq=0 | len=8, eq=0.5 | len=8, eq=1 | len=16, eq=0 | len=16, eq=0.5 | len=16, eq=1 | len=32, eq=0 | len=32, eq=0.5 | len=32, eq=1 | len=255, eq=0 | len=255, eq=0.5 | len=255, eq=1 | | -----------------------…
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> RSS bytes per unique string in a pre-sized `Vec`, measured on 64-bit Windows
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/cold-string/README.md)

> criterion = "0.5"
>
> — [github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73…](https://github.com/tomtomwombat/cold-string/blob/7d092f5c272e457d605bdf4c73e3903273089d29/bench/Cargo.toml)

> [`cold-string`](https://crates.io/crates/cold-string) | 8 bytes  | **Y** | 8 bytes  | N              | N       | **Y** (miri, proptest) | Optional O(1) clone, space optimized for `Option<_>`, compact variable-sized length encoding
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/README.md)

> ColdString::new
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/clone/report/lines.svg)

> ColdString::new
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/self_eq/report/lines.svg)

> name = "cold-string" version = "0.2.0"
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab…](https://github.com/rosetta-rs/string-rosetta-rs/blob/da18eba7da94904bbd14ab9c86bd1d01294521ae/Cargo.lock)

> Average time (ns)
>
> — [github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf83998…](https://github.com/rosetta-rs/string-rosetta-rs/blob/0715925c8a0ff3ecf8399870bcc0c40adddd5d24/runs/2026-03-09/clone/report/lines.svg)

</details>
