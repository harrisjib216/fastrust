# psl2 (Public Suffix List lookups)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [HTTP, DNS and wire-protocol parsing](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> A Public Suffix List crate using a data trie instead of generated code; its own benchmark shows lookups 3-6x slower than the psl crate, traded for unmeasured build-time savings.

| | |
|---|---|
| **Beats** | The psl crate (the Public Suffix List compiled to generated match code): psl::suffix_str and psl::domain_str |
| **Claimed result** | Median per-lookup time on one x86-64 dev machine, psl2::lookup vs psl: tld (com) ~23 ns vs ~3.7 ns (psl ~6× faster); www.example.co.uk ~44 ns vs ~16 ns (~2.8×); a.b.c.d.e.f.example.co.uk ~50 ns vs ~16 ns (~3.1×). Without the default fast-lookup index psl2 is roughly 2× slower again. The compile-time saving (avoiding ~100k lines of generated match code) is described but not measured. |
| **Workload** | Allocation-free suffix and registrable-domain lookups of pre-lowercased ASCII hostnames of three depths |
| **Metric** | latency (ns per lookup) |
| **Hardware** | One unnamed x86-64 dev machine |
| **Measured** | 2026-06 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Any; no_std and no_alloc core |
| **Install** | cargo add psl2 |
| **Links** | [repository](https://github.com/KarpelesLab/psl2) · [documentation](https://docs.rs/psl2) · [benchmark](https://github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62995e18/compare-psl/README.md) |

## Verdict

psl2's speed pitch is cheaper builds, and it publishes no compile-time measurement. Its only head-to-head numbers, in compare-psl, show the default psl crate 2.8-6x faster per lookup (about 3.7-16 ns against 23-50 ns), which the README acknowledges. At runtime it is slower than the default, not faster.

**Why tier C:** First-party criterion comparison in the repository (compare-psl), reported as indicative medians from one unnamed x86-64 dev machine with no rustc version or date.

## Use it when

- Compile time of the psl crate's generated code hurts and 20-50 ns per lookup is fast enough
- You want Unicode hostnames normalized for you (built-in IDNA)

## Skip it when

- Per-lookup latency matters: the psl crate is 3-6x faster
- Binary size matters and you keep fast-lookup on (about 42 KB of rodata)

## How it is fast

The list is normalized at publish time and embedded as a flattened reversed-label trie via include_bytes!, decoded into native node and edge arrays at compile time; an optional per-edge prefix index (fast-lookup, about 42 KB) roughly halves lookup time. There is no build script or generated match code to compile.

## What it costs

- Slower lookups than psl in exchange for cheaper compiles
- Bundles the IDNA/ICU dependency tree by default (MSRV 1.88)

## Problems with the evidence

- The build-time advantage, its main selling point, has no published measurement
- Lookup numbers are labelled indicative, from one unnamed machine

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> Absolute numbers vary by machine; ratios are the point. On one x86-64 dev machine, median per-lookup times (psl2 with the default `fast-lookup` index):
>
> — [github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62…](https://github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62995e18/compare-psl/README.md)

> | tld (`com`) | ~23 ns | ~3.7 ns | ~6× | | typical (`www.example.co.uk`) | ~44 ns | ~16 ns | ~2.8× | | deep (`a.b.c.d.e.f.example.co.uk`) | ~50 ns | ~16 ns | ~3.1× |
>
> — [github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62…](https://github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62995e18/compare-psl/README.md)

> **`psl` is still faster per lookup** — roughly 3–6× — because its list is compiled straight to branch/jump-table code with no memory indirection, whereas `psl2` walks a binary trie.
>
> — [github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62…](https://github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62995e18/compare-psl/README.md)

> Without `fast-lookup` (`default-features = false`), `psl2` is roughly 2× slower again
>
> — [github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62…](https://github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62995e18/compare-psl/README.md)

> `psl2` does *not* aim to beat `psl` on   raw latency (`psl` compiles the list straight to branch code), trading some   speed for far cheaper compiles, built-in IDNA, and a clean API.
>
> — [github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62…](https://github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62995e18/README.md)

> costs almost nothing in compile time — a few hundred lines of code plus an   opaque data blob, versus the ~100k lines of generated `match` code the
>
> — [github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62…](https://github.com/KarpelesLab/psl2/blob/fc7571c83be666841b31e4894b6a2c6f62995e18/README.md)

</details>
