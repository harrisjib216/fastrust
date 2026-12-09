# xml-doc (read-modify-write XML tree, against xmltree, minidom and roxmltree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🔴 abandoned

> quick-xml-based mutable XML tree with UTF-16 support; faster than minidom, but its 64x win over xmltree comes from parsing an unbuffered File.

| | |
|---|---|
| **Beats** | xmltree 0.10 (the common read-modify-write XML DOM), minidom 0.12 and roxmltree 0.14 |
| **Claimed result** | Parse tiny 5KB / medium 1.5MB / large 25MB: xml-doc 81.02us / 31.08ms / 355.04ms; minidom 94.93us / 43.39ms / 610.41ms; roxmltree 52.73us / 17.23ms / 353.79ms; xmltree 4305.7 us / 1355.0 ms / 22769. ms. Buffered xml-rs event parsing of the 25MB file: 1671.8 ms |
| **Workload** | Parse three XML files (5 KB, 1.5 MB, 25 MB) into each library's tree from a path |
| **Metric** | Criterion time per parse |
| **Hardware** | GitHub Actions runner (not recorded) |
| **Measured** | 2021-11 |
| **Last commit** | 2021-11-05 |
| **Platforms** | Any |
| **Install** | cargo add xml-doc |
| **Links** | [repository](https://github.com/bluegreenmagick/xml-doc) · [documentation](https://docs.rs/xml-doc) · [benchmark](https://github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947d5b04ee112dc1/README.md) |

## Verdict

xml-doc does beat minidom (31 vs 43 ms on 1.5 MB) and ties read-only roxmltree on the 25 MB file, but the headline gap to xmltree (about 64x on 25 MB, derived from page data) is mostly a benchmark bug: the xmltree case parses an unbuffered File while the xml-rs case in the same bench file wraps it in BufReader. xmltree's ~0.9 us per byte matches one read call per byte; buffered xml-rs, the parser under xmltree, took 1671.8 ms on the same 25 MB file, so the like-for-like gap is closer to 5x. The crate has not been updated since October 2021.

**Why tier C:** First-party; the Criterion bench and inputs are in the repo and results were produced in GitHub Actions, but the runner and toolchain are not recorded and the xmltree case is mis-configured.

## Use it when

- You need to read, edit and write back XML (including UTF-16) and roxmltree's read-only tree isn't enough

## Skip it when

- Read-only parsing: roxmltree was as fast or faster
- Production use: unmaintained since 2021

## How it is fast

Builds the tree from quick-xml events into a flat arena of nodes indexed by ids, avoiding xml-rs's char-by-char lexer and per-node allocations of xmltree.

## What it costs

- Arena of node ids rather than owned element structs; API differs from xmltree's

## Problems with the evidence

- xmltree was fed an unbuffered std::fs::File in the bench, while the xml-rs case was wrapped in BufReader
- Runner hardware not recorded

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> xml-doc v0.2.0:     81.02us     31.08ms      355.04ms      33.33ms minidom v0.12.0:    94.93us     43.39ms      610.41ms roxmltree v0.14.1:  52.73us     17.23ms      353.79ms xmltree v0.10.3:  4305.7 us   1355.0 ms    22769.  ms
>
> — [github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947…](https://github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947d5b04ee112dc1/README.md)

> tiny(5KB) medium(1.5MB) large(25MB) medium(UTF-16)
>
> — [github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947…](https://github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947d5b04ee112dc1/README.md)

> xml-rs v0.8.4:     343.56us    96.17ms     1671.8 ms
>
> — [github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947…](https://github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947d5b04ee112dc1/README.md)

> fn xmltree_parse(path: &Path) {     let file = File::open(path).unwrap();     let doc = xmltree::Element::parse(file).unwrap();
>
> — [github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947…](https://github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947d5b04ee112dc1/benches/bench.rs)

> let file = File::open(path).unwrap();         let file = BufReader::new(file);          let parser = EventReader::new(file);
>
> — [github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947…](https://github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947d5b04ee112dc1/benches/bench.rs)

</details>
