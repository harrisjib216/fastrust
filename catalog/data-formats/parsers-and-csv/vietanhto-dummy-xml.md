# dummy_xml (non-validating XML DOM parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🔴 abandoned

> Small pugixml-style XML DOM parser from 2018; 13x to 21x faster than xml-rs in its own run but no faster than quick-xml, and it decodes no entities.

| | |
|---|---|
| **Beats** | xml-rs (the common Rust XML parser in 2018), with quick-xml, xml5ever and sxd_document in the same choose-your-xml-rs run; roxmltree, today's usual read-only DOM, was not in the author's run and appears only in a third-party one |
| **Claimed result** | ns/iter, large / medium / small file: dummy_xml 2,085,654 / 613,433 / 4,531; quick-xml 2,043,964 / 489,891 / 6,982; xml5ever 8,014,460 / 7,051,655 / 45,966; xmlrs 28,106,508 / 13,045,977 / 94,883; sxd_document (medium, small) 3,351,998 / 52,789. Against xml-rs that is 13.5x, 21.3x and 20.9x faster; against quick-xml 1.02x slower, 1.25x slower and 1.54x faster (derived from page data) |
| **Workload** | Parsing three XML files (small, medium, large) from the choose-your-xml-rs suite; dummy_xml, sxd_document and xml5ever build a tree, while quick-xml and xml-rs are pull parsers walked over their events |
| **Metric** | time (ns/iter) |
| **Toolchain** | nightly cargo bench (libtest #[bench]); rustc version not stated |
| **Measured** | 2018-03-08 |
| **Last commit** | 2018-03-09 |
| **Platforms** | Any Rust target; no dependencies |
| **Install** | cargo add dummy_xml |
| **Links** | [repository](https://github.com/vietanhto/dummy_xml) · [documentation](https://docs.rs/dummy_xml) · [benchmark](https://github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4bdcdccaf0c/README.md) |

## Verdict

In the author's March 2018 run dummy_xml built a DOM 13.5x to 21.3x faster than xml-rs and 3.8x to 11.7x faster than xml5ever and sxd_document, but it tied quick-xml on the large file and was 1.25x slower on the medium one (derived from page data). The author calls it a bad, incomplete clone of pugixml: it decodes no entities, has been untouched since March 2018, and in a third-party 2018-2019 run it was 1.5x to 5.5x slower than quick-xml outside the trivial case, though 1.9x to 27x faster than roxmltree 0.4 (derived from page data).

**Why tier C:** First-party numbers from libtest benches in RazrFalcon's choose-your-xml-rs harness; no CPU, OS, rustc version or parser versions are given, and the run is from March 2018.

## Use it when

- Quick, read-mostly access to trusted, simple XML where entity references never appear, in a project that can carry an unmaintained dependency

## Skip it when

- Your XML contains entity or character references (&amp;, &#60;), CDATA you rely on, or anything you must validate
- You want a maintained read-only DOM: roxmltree; or a fast pull parser: quick-xml, which matched or beat it here

## How it is fast

A single hand-written byte scanner over the whole input with no validation, no entity decoding and no encoding handling; nodes and attributes are linked with raw parent and sibling pointers instead of the event-object allocation and checks xml-rs does per token.

## What it costs

- Non-validating and incomplete by the author's own description
- No entity decoding, so text and attribute values come back with references unexpanded

## Problems with the evidence

- Compares a tree builder against pull parsers (quick-xml, xml-rs) that only emit events, so the large xml-rs ratio is partly about xml-rs's per-event cost in 2018
- March 2018 versions of every parser; xml-rs, quick-xml and xml5ever have all changed since and the run was never repeated
- Uses unsafe raw-pointer dereferences for its parent and sibling links
- Independent check: Crate Race, Veniamin Ilmer's automated cross-crate benchmark (unaffiliated with any of the parsers), bencher on an Intel Core i5-6600 under Windows 7 with rustc 1.31.1, results committed in January 2019, parsed synthetic documents and read one text or attribute with dummy_xml 0.1.6, quick-xml 0.13.1 and roxmltree 0.4.1: 1000 serial tags 144.144 vs 95.667 vs 281.645 us, one tag with 1000 attributes 200.536 vs 36.364 vs 2667.008 us, 1000 nested tags 145.042 vs 54.551 vs 3906.095 us; dummy_xml won only the one-tag baseline (0.257 vs 0.331 us); xml-rs was not included.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-10</summary>

> A fast DOM XML parser. This is a bad incomplete clone of [pugixml](https://pugixml.org/)
>
> — [github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4b…](https://github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4bdcdccaf0c/README.md)

> //dummy_xml test dummy_xml_large     ... bench:   2,085,654 ns/iter (+/- 320,643) test dummy_xml_medium    ... bench:     613,433 ns/iter (+/- 99,178) test dummy_xml_small     ... bench:       4,531 ns/iter (+/- 867)
>
> — [github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4b…](https://github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4bdcdccaf0c/README.md)

> //quick-xml test quick_xml_large     ... bench:   2,043,964 ns/iter (+/- 237,291) test quick_xml_medium    ... bench:     489,891 ns/iter (+/- 76,405) test quick_xml_small     ... bench:       6,982 ns/iter (+/- 962)
>
> — [github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4b…](https://github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4bdcdccaf0c/README.md)

> //sxd_document test sxd_document_medium ... bench:   3,351,998 ns/iter (+/- 479,587) test sxd_document_small  ... bench:      52,789 ns/iter (+/- 8,984)
>
> — [github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4b…](https://github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4bdcdccaf0c/README.md)

> //xml5ever test xml5ever_large      ... bench:   8,014,460 ns/iter (+/- 937,028) test xml5ever_medium     ... bench:   7,051,655 ns/iter (+/- 779,365) test xml5ever_small      ... bench:      45,966 ns/iter (+/- 35,997)
>
> — [github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4b…](https://github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4bdcdccaf0c/README.md)

> //xmlrs test xmlrs_large         ... bench:  28,106,508 ns/iter (+/- 2,995,895) test xmlrs_medium        ... bench:  13,045,977 ns/iter (+/- 1,617,525) test xmlrs_small         ... bench:      94,883 ns/iter (+/- 17,121)
>
> — [github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4b…](https://github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4bdcdccaf0c/README.md)

> Benchmark using [choose-your-xml-rs](https://github.com/RazrFalcon/choose-your-xml-rs) on Mar 8, 2018
>
> — [github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4b…](https://github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4bdcdccaf0c/README.md)

> unsafe { self.parent.as_ref().map(|node| node.borrow()) }
>
> — [github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4b…](https://github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4bdcdccaf0c/src/node.rs)

> description = "Fast Non-validating XML DOM parser."
>
> — [github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4b…](https://github.com/vietanhto/dummy_xml/blob/b6c4db02859cf8f2e64d8f71ad02d4bdcdccaf0c/Cargo.toml)

> | **[quick_xml](https://crates.io/crates/quick_xml)** | 0.331 | *95.667* | *36.364* | *54.551* |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/xml_parse/README.md)

> | **[dummy_xml](https://crates.io/crates/dummy_xml)** | *0.257* | 144.144 | 200.536 | 145.042 |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/xml_parse/README.md)

> | **[roxmltree](https://crates.io/crates/roxmltree)** | 0.761 | 281.645 | 2667.008 | 3906.095 |
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/xml_parse/README.md)

> Speed units are in microseconds per iteration. Less is better.
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/xml_parse/README.md)

> dummy_xml = "0.1.6"
>
> — [raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905…](https://raw.githubusercontent.com/veniamin-ilmer/crate-race/9bda3f9dc6f8905569efb96391505d8f259fb00d/benches/xml_parse/README.md)

</details>
