# static_map (compile-time round-robin hash map, against phf)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md) › [Maps and sets](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0/MIT` · 🔴 abandoned

> A compile-time round-robin hash map using rustc's Fx hasher that beat phf 0.7 on two of three lookup benchmarks in 2017 and lost on the third.

| | |
|---|---|
| **Beats** | phf 0.7 (phf_map! perfect-hash static maps), as of mid-2017 |
| **Claimed result** | Looking up every key once per iteration, phf vs static_map: CSS colors 2,027 vs 935 ns/iter, codepoints 44,502 vs 13,097 ns/iter, TeX symbols 20,382 vs 24,589 ns/iter; about 2.2x and 3.4x faster on the first two and 0.83x on TeX symbols (derived from page data) |
| **Workload** | Lookups of all keys in three static maps: about 150 CSS color names to RGB, about 4,500 u32 codepoints to glyph metrics, about 1,500 TeX symbol names to codepoints |
| **Metric** | time per iteration (libtest #[bench], ns/iter) |
| **Measured** | 2017-06 |
| **Last commit** | 2017-07-29 |
| **Platforms** | Any target Rust supports; the static_map! procedural macro was written against 2017 nightly procedural-macro APIs |
| **Install** | cargo add static_map static_map_macros |
| **Links** | [repository](https://github.com/cbreeden/static-map) · [documentation](https://docs.rs/static_map) · [benchmark](https://github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f226876f8b/README.md) |

## Verdict

The README's own three benchmarks split: static_map looked up every key 2.2x and 3.4x faster than phf on CSS colors and font codepoints, but 1.2x slower on TeX symbols, and it can use up to twice the memory. The numbers are from 2017 against phf 0.7, and the crate never left 0.2.0-beta.

**Why tier C:** First-party cargo bench output with the benchmark files in the repository, but no hardware or compiler version.

## Use it when

- You need a large compile-time map from integers or short strings and lookup time matters more than table size
- You can measure against phf on your own key set

## Skip it when

- You want a maintained crate: use phf, or a newer generator such as hashify
- Memory for the table matters; the README warns of up to 2x the size of a perfect hash

## How it is fast

The macro builds an open-addressing table at compile time and hashes keys with FxHash, a multiply-and-rotate hash, instead of the SipHash-based two-level displacement scheme phf 0.7 used. Cheaper hashing pays off on short keys and integers; a perfect hash needs exactly one probe, which wins back on other key sets.

## What it costs

- Requires a Default value to fill empty slots
- Up to twice the memory of a perfect hash map
- Lookups probe more than once in the worst case

## Problems with the evidence

- Three microbenchmarks from 2017 against phf 0.7; phf has had several releases since
- Slower than phf on one of the three key sets
- No hardware or compiler details
- The crate stayed at 0.2.0-beta and needs an old proc-macro setup

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> test bench_phf        ... bench:       2,027 ns/iter (+/- 224) test bench_static_map ... bench:         935 ns/iter (+/- 90)
>
> — [github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f…](https://github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f226876f8b/README.md)

> test bench_phf        ... bench:      44,502 ns/iter (+/- 3,971) test bench_static_map ... bench:      13,097 ns/iter (+/- 2,768)
>
> — [github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f…](https://github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f226876f8b/README.md)

> test bench_phf        ... bench:      20,382 ns/iter (+/- 133) test bench_static_map ... bench:      24,589 ns/iter (+/- 188)
>
> — [github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f…](https://github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f226876f8b/README.md)

> `static_map!` may use upto 2x as much memory in the worst case scenario.
>
> — [github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f…](https://github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f226876f8b/README.md)

> This benchmark contains about 4500 `u32 -> GlyphMetrics` entries.
>
> — [github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f…](https://github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f226876f8b/README.md)

> phf = "0.7"
>
> — [github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f…](https://github.com/cbreeden/static-map/blob/14cada499fcbdeacf0735775978320f226876f8b/static_map_macros/Cargo.toml)

</details>
