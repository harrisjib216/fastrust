# roxmltree (read-only XML tree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Read-only XML DOM that its author measured 8x-14x faster than xmltree and 2x-3.5x faster than libxml2 at building a tree.

| | |
|---|---|
| **Beats** | xmltree 0.10.3 (a mutable DOM built on xml-rs 0.8) |
| **Claimed result** | Parse to a tree, roxmltree vs xmltree: huge 2,997,887 vs 41,662,316 ns/iter; large 1,494,886 vs 13,980,228; medium 421,137 vs 4,315,974; tiny 2,522 vs 20,215. libxml2 (via rust-libxml): huge 6,850,666, tiny 8,931. xml-rs streaming events only: huge 36,258,312. 8.0x-13.9x faster than xmltree and 2.2x-3.5x faster than libxml2 (ratios derived from page data) |
| **Workload** | Parse a whole document into a tree with each library: tiny fonts.conf (429 bytes, with a DTD), medium SVG (155 KB), large plist (321 KB) and huge XML (835 KB), each read from disk once and parsed repeatedly from memory. |
| **Metric** | time |
| **Hardware** | Apple M1 Pro |
| **Measured** | 2023-11 |
| **Last commit** | 2026-11-14 |
| **Platforms** | portable; no_std with alloc |
| **Install** | cargo add roxmltree |
| **Links** | [repository](https://github.com/RazrFalcon/roxmltree) · [documentation](https://docs.rs/roxmltree) · [benchmark](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md) |

## Verdict

The README has roxmltree building a tree 8x to 14x faster than xmltree on four files, and faster than xml-rs can merely stream the same files. The numbers are from late 2023 against xmltree 0.10 and xml-rs 0.8, and the table mixes two runs, but xml-rs's later releases list only modest speedups (about 15% in 0.8.21), nowhere near enough to close an order of magnitude.

**Why tier B:** First-party libtest benchmarks with public code and the machine stated (Apple M1 Pro), plus an independent tree-parsing benchmark in xml-doc's README that also puts roxmltree far ahead of xmltree, though with older versions (roxmltree 0.14.1, xmltree 0.10.3) and no hardware stated.

## Use it when

- You need to query an XML document (config, SVG, plist, XML APIs) and do not need to modify or write it
- You use xmltree or sxd-document only to read documents

## Skip it when

- You need to edit or serialize the document: roxmltree is read-only
- The input is not UTF-8, or you need full DTD support or HTML parsing (libxml2 covers these)
- The document is too large to hold in memory: its README puts peak memory at 6-8x the file size, so stream with quick-xml

## How it is fast

The document is two flat vectors, one of nodes and one of attributes, linked by indices rather than a tree of boxed elements. Element and attribute names, comments and processing instructions are never allocated; text is borrowed from the input and copied only when it contains entities or needs normalizing. Since January 2025 it also presizes both vectors by counting '<' and '=' with memchr and uses memchr to find the bytes that need escaping work, which postdates the published numbers.

## What it costs

- Read-only: no tree modification or writing
- The Document borrows the input string, which must outlive it
- Memory overhead of roughly 6-8x the file size per its README

## Problems with the evidence

- Measured in 2023 against xmltree 0.10.3 on xml-rs 0.8; xmltree is now 0.12 on xml-rs 1.x and has no newer comparison
- The table's 'Tested version' row says roxmltree 0.20.0, but its timings were last updated in November 2023 and predate the 2025 memchr optimizations
- The table mixes runs: the roxmltree rows were updated on 2023-11-18 after it absorbed xmlparser, the other libraries' rows date from 2023-09-30
- A later edit overwrote huge_quick_xml in the streaming table with roxmltree's figure (the 2023-09-30 run had quick-xml at 2,396,037 ns), so that table is unreliable
- First-party libtest benchmarks on one laptop, no toolchain stated; the README itself says benchmarking libraries with different XML support is 'a bit pointless'
- The libxml2 used was the Apple-provided build, called through the rust-libxml wrapper
- An independent tree-parsing benchmark in the README of xml-doc, a read-write XML DOM crate by GitHub user BlueGreenMagick that competes only partly with roxmltree, had roxmltree 0.14.1 at 52.73 µs, 17.23 ms and 353.79 ms on 5 KB, 1.5 MB and 25 MB files against 4305.7 µs, 1355.0 ms and 22769 ms for xmltree 0.10.3 (about 64x to 82x, derived from page data), and ahead of xml-doc and minidom too; it is an old run (roxmltree 0.14.1), with results linked to a GitHub Actions job and no hardware stated.

## Evidence

<details>
<summary>22 quotes from the sources, checked 2026-12-10</summary>

> test huge_roxmltree      ... bench:   2,997,887 ns/iter (+/- 48,976)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test huge_libxml2        ... bench:   6,850,666 ns/iter (+/- 306,180)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test huge_xmltree        ... bench:  41,662,316 ns/iter (+/- 850,360)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test large_roxmltree     ... bench:   1,494,886 ns/iter (+/- 30,384)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test large_xmltree       ... bench:  13,980,228 ns/iter (+/- 229,363)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test medium_roxmltree    ... bench:     421,137 ns/iter (+/- 13,855)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test medium_xmltree      ... bench:   4,315,974 ns/iter (+/- 31,849)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test tiny_roxmltree      ... bench:       2,522 ns/iter (+/- 31)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test tiny_libxml2        ... bench:       8,931 ns/iter (+/- 235)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test tiny_xmltree        ... bench:      20,215 ns/iter (+/- 303)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> test huge_xmlrs          ... bench:  36,258,312 ns/iter (+/- 180,438)
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> | Tested version                  | 0.20.0           | Apple-provided      | 0.10.3           | 0.3.2            |
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> The benchmarks were taken on a Apple M1 Pro.
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> Since all libraries have a different XML support, benchmarking is a bit pointless.
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> On average, the overhead is around 6-8x the file size.
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/README.md)

> xmltree = "0.10"
>
> — [github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d2…](https://github.com/RazrFalcon/roxmltree/blob/6c9f2f6082e6164baafc34fcffb0d212478c5a09/benches/Cargo.toml)

> test huge_quick_xml      ... bench:   2,396,037 ns/iter (+/- 39,752)
>
> — [github.com/RazrFalcon/roxmltree/blob/2e925bf0f1b7ab0ce53251d36cf37f…](https://github.com/RazrFalcon/roxmltree/blob/2e925bf0f1b7ab0ce53251d36cf37fc57bcf0364/README.md)

> * ~15% performance improvement
>
> — [github.com/kornelski/xml-rs/blob/45504757c87d47b094d798d1374bd7c8ce…](https://github.com/kornelski/xml-rs/blob/45504757c87d47b094d798d1374bd7c8ce7f524c/Changelog.md)

> tiny(5KB) medium(1.5MB) large(25MB) medium(UTF-16)
>
> — [github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947…](https://github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947d5b04ee112dc1/README.md)

> roxmltree v0.14.1:  52.73us     17.23ms      353.79ms
>
> — [github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947…](https://github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947d5b04ee112dc1/README.md)

> xmltree v0.10.3:  4305.7 us   1355.0 ms    22769.  ms
>
> — [github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947…](https://github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947d5b04ee112dc1/README.md)

> Only roxmltree which doesn't support writing, is considerably faster than xml_doc.
>
> — [github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947…](https://github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947d5b04ee112dc1/README.md)

</details>
