# quick-xml (streaming XML reader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Pull-based XML reader and writer, 7.7x-19x faster than xml-rs in a 2023 third-party run; its own 50x figure is from 2019.

| | |
|---|---|
| **Beats** | xml-rs 0.8 EventReader (pull parser) |
| **Claimed result** | README: around 50 times faster than xml-rs (198,866 vs 14,468,930 ns/iter). roxmltree's run: huge 2,396,037 (the original run; the current README repeats roxmltree's 2,997,887 in its place) vs 36,258,312 ns/iter, large 1,250,053 vs 11,239,516, medium 206,232 vs 3,975,916, tiny 2,233 vs 17,155; 7.7x-19x (ratios derived from page data) |
| **Workload** | Stream every event of four files (tiny fonts.conf, medium SVG, large plist, huge XML) with namespace resolution and text unescaping in quick-xml, against xml-rs's EventReader. |
| **Metric** | time |
| **Hardware** | Apple M1 Pro |
| **Measured** | 2023-09-30 |
| **Last commit** | 2026-12-05 |
| **Platforms** | portable |
| **Install** | cargo add quick-xml |
| **Links** | [repository](https://github.com/tafia/quick-xml) · [documentation](https://docs.rs/quick-xml) · [benchmark](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md) |

## Verdict

It is much faster than xml-rs, but not by the 50x its README states: roxmltree's independent 2023 run measured 7.7x-19x across four files. The README figure dates from 2019, and xml-rs has since been rewritten as 1.0 with no published comparison.

**Why tier B:** Third-party benchmark (roxmltree's) with public code and the machine stated; no rustc version or flags given.

## Use it when

- Streaming large XML documents where xml-rs is the bottleneck
- You want serde (de)serialization of XML with far less overhead than serde-xml-rs

## Skip it when

- You need DTD validation or automatic expansion of DTD-declared entities; quick-xml hands the DOCTYPE back as raw text
- You want a DOM-style tree: roxmltree builds one at near quick-xml speed in the same run

## How it is fast

It borrows event slices from the input buffer instead of allocating strings per event, finds markup delimiters with memchr, and leaves unescaping, attribute parsing and namespace resolution to explicit calls rather than doing them for every event.

## What it costs

- Lower-level API than xml-rs: events borrow from the buffer and unescaping is explicit
- Not a validating parser: comments are unchecked by default and DTDs are not processed

## Problems with the evidence

- The README's 50x numbers were last updated in 2019 against the xml-rs of the time; the newest third-party data is from 2023 (quick-xml 0.30, xml-rs 0.8)
- xml-rs 1.0 (2025) has not been benchmarked against quick-xml in any published result; the quick-xml compare crate now targets it but publishes no numbers
- roxmltree's current README shows huge_quick_xml as 2,997,887 ns, which is roxmltree's own huge figure from the tree table: a November 2023 edit overwrote the row. The September 2023 run it came from measured 2,396,037 ns, 15.1x faster than xml-rs (derived from page data)
- libtest bench numbers on one laptop, no toolchain stated

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> Here on my particular file, quick-xml is around **50 times faster** than [xml-rs](https://crates.io/crates/xml-rs) crate.
>
> — [github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c59…](https://github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c597dcd1/README.md)

> test bench_quick_xml            ... bench:     198,866 ns/iter (+/- 9,663)
>
> — [github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c59…](https://github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c597dcd1/README.md)

> test bench_xml_rs               ... bench:  14,468,930 ns/iter (+/- 321,171)
>
> — [github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c59…](https://github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c597dcd1/README.md)

> xml-rs = "1.0"
>
> — [github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c59…](https://github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c597dcd1/compare/Cargo.toml)

> When comparing to streaming XML parsers `roxmltree` is slightly slower than `quick-xml`, but still way faster than `xmlrs`.
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test huge_quick_xml      ... bench:   2,396,037 ns/iter (+/- 39,752)
>
> — [github.com/RazrFalcon/roxmltree/blob/2e925bf0f1b7ab0ce53251d36cf37f…](https://github.com/RazrFalcon/roxmltree/blob/2e925bf0f1b7ab0ce53251d36cf37fc57bcf0364/README.md)

> test huge_xmlrs          ... bench:  36,258,312 ns/iter (+/- 180,438)
>
> — [github.com/RazrFalcon/roxmltree/blob/2e925bf0f1b7ab0ce53251d36cf37f…](https://github.com/RazrFalcon/roxmltree/blob/2e925bf0f1b7ab0ce53251d36cf37fc57bcf0364/README.md)

> test huge_quick_xml      ... bench:   2,997,887 ns/iter (+/- 48,976)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test huge_xmlrs          ... bench:  36,258,312 ns/iter (+/- 180,438)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test large_quick_xml     ... bench:   1,250,053 ns/iter (+/- 21,943)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test large_xmlrs         ... bench:  11,239,516 ns/iter (+/- 76,937)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test medium_quick_xml    ... bench:     206,232 ns/iter (+/- 2,157)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test medium_xmlrs        ... bench:   3,975,916 ns/iter (+/- 44,967)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test tiny_quick_xml      ... bench:       2,233 ns/iter (+/- 70)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test tiny_xmlrs          ... bench:      17,155 ns/iter (+/- 429)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test huge_roxmltree      ... bench:   2,997,887 ns/iter (+/- 48,976)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> The benchmarks were taken on a Apple M1 Pro.
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> quick-xml = "0.30"
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/benches/Cargo.toml)

> xml-rs = "0.8"
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/benches/Cargo.toml)

</details>
