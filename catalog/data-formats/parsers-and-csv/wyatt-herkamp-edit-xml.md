# edit-xml (editable XML DOM, against minidom, roxmltree and xmltree)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Editable XML tree forked from xml-doc; its README speed table is xml-doc's 2021 numbers relabelled, where roxmltree was already as fast or faster.

| | |
|---|---|
| **Beats** | Other Rust XML tree parsers: minidom, roxmltree and xmltree |
| **Claimed result** | Parse tiny(5KB)/medium(1.5MB)/large(25MB): edit-xml (xml-doc v0.2.0 figures) 81.02us/31.08ms/355.04ms; minidom v0.12.0 94.93us/43.39ms/610.41ms; roxmltree v0.14.1 52.73us/17.23ms/353.79ms; xmltree v0.10.3 4305.7 us/1355.0 ms/22769. ms |
| **Workload** | Parsing XML files of 5 KB, 1.5 MB and 25 MB (and a UTF-16 file) into a tree |
| **Metric** | time per parse (Criterion) |
| **Measured** | 2021 |
| **Last commit** | 2026-11-21 |
| **Platforms** | Any Rust target |
| **Install** | cargo add edit-xml |
| **Links** | [repository](https://github.com/wyatt-herkamp/edit-xml) · [documentation](https://docs.rs/edit-xml) · [benchmark](https://github.com/wyatt-herkamp/edit-xml/blob/3a9f6af7e7d0fee7db20f7fccdf3233e07a768d1/README.md) |

## Verdict

The README's performance table labelled 'edit-xml v0.1.0' (81.02us, 31.08ms, 355.04ms for 5 KB, 1.5 MB and 25 MB files) is the table from xml-doc v0.2.0, the October 2021 crate edit-xml was forked from, with only the name changed; the baselines are also 2021 versions (minidom 0.12, roxmltree 0.14, xmltree 0.10), while the repository's own comparison harness now builds against minidom 0.16, roxmltree 0.20 and xmltree 0.11 and its results are not published. Even in the inherited table, roxmltree is faster on small and medium files and level on the large one (353.79 ms vs 355.04 ms); only xmltree, at 22.8 s for 25 MB, is far behind.

**Why tier D:** The only numbers are copied from the predecessor crate's README of 2021 and do not describe edit-xml's own code; a harness exists but no current results.

## Use it when

- You need to read, modify and write XML in place, including UTF-16 input

## Skip it when

- Read-only parsing, where roxmltree was faster in the same table
- You need current, measured numbers before choosing

## How it is fast

Parses with quick-xml into a flat arena of nodes addressed by index, with parent links, avoiding per-node reference counting.

## What it costs

- Nodes can't be moved between documents

## Problems with the evidence

- Benchmark table inherited from xml-doc v0.2.0 (2021)
- Baseline crate versions are four to six minor releases old
- No hardware stated

## Evidence

<details>
<summary>4 quotes from the sources, checked 2026-12-09</summary>

> One of the fastest XML tree-like parser & writer.
>
> — [github.com/wyatt-herkamp/edit-xml/blob/3a9f6af7e7d0fee7db20f7fccdf3…](https://github.com/wyatt-herkamp/edit-xml/blob/3a9f6af7e7d0fee7db20f7fccdf3233e07a768d1/README.md)

> tiny(5KB) medium(1.5MB) large(25MB) medium(UTF-16) edit-xml v0.1.0:    81.02us     31.08ms      355.04ms      33.33ms minidom v0.12.0:    94.93us     43.39ms      610.41ms roxmltree v0.14.1:  52.73us     17.23ms      353.79ms xmltree v0.10.3:  4305.7 us   1355.0 ms    22769.  ms
>
> — [github.com/wyatt-herkamp/edit-xml/blob/3a9f6af7e7d0fee7db20f7fccdf3…](https://github.com/wyatt-herkamp/edit-xml/blob/3a9f6af7e7d0fee7db20f7fccdf3233e07a768d1/README.md)

> xml-doc v0.2.0:     81.02us     31.08ms      355.04ms      33.33ms
>
> — [github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947…](https://github.com/bluegreenmagick/xml-doc/blob/a239dd78357f0df354de71a0947d5b04ee112dc1/README.md)

> minidom = "0.16" roxmltree = "0.20" xmltree = "0.11"
>
> — [github.com/wyatt-herkamp/edit-xml/blob/3a9f6af7e7d0fee7db20f7fccdf3…](https://github.com/wyatt-herkamp/edit-xml/blob/3a9f6af7e7d0fee7db20f7fccdf3233e07a768d1/perf-comparison/Cargo.toml)

</details>
