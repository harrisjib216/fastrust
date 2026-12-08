# quick-xml (serde deserializer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [Parsers and CSV](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> serde support built on quick-xml's reader, about 10x faster than serde-xml-rs in its author's 2019 benchmark; no newer numbers.

| | |
|---|---|
| **Beats** | serde-xml-rs 0.3.1 (serde on top of xml-rs), as benchmarked in 2019; serde-xml-rs is now 0.8 |
| **Claimed result** | README: about 10x faster than serde-xml-rs; bench_serde_quick_xml 1,181,198 ns/iter vs bench_serde_xml_rs 15,039,564 ns/iter, 12.7x (derived from page data) |
| **Workload** | Deserialize tests/sample_rss.xml (an RSS feed with 99 items) into a derived Rss/Channel/Item struct tree with quick_xml::de::from_str vs serde_xml_rs::from_str, libtest #[bench] on nightly. |
| **Metric** | time |
| **Measured** | 2019-12-11 |
| **Last commit** | 2026-12-05 |
| **Platforms** | portable |
| **Install** | cargo add quick-xml --features serialize |
| **Links** | [repository](https://github.com/tafia/quick-xml) · [documentation](https://docs.rs/quick-xml/latest/quick_xml/de/index.html) · [benchmark](https://github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c597dcd1/README.md) |

## Verdict

The only published numbers are the quick-xml author's 2019 run: 12.7x faster than serde-xml-rs 0.3.1 deserializing one RSS file. The direction is plausible, since serde-xml-rs still sits on xml-rs, which independent runs put 7.7x-19x behind quick-xml's reader, but the figure is first-party, six years old and predates rewrites of both crates.

**Why tier C:** First-party libtest run; the bench code is public at the pinned commit, but no hardware, toolchain or date is given in the README.

## Use it when

- You map XML documents to Rust structs with serde and serde-xml-rs is slow
- Large feeds or config files where deserialization time shows up

## Skip it when

- You rely on serde-xml-rs's exact mapping conventions; quick-xml uses @attr and $text/$value special names that need renaming
- You need DTD processing or validation

## How it is fast

It drives serde from quick-xml's borrowing pull reader, which finds markup with memchr and avoids per-event allocation, instead of xml-rs's allocating event stream that serde-xml-rs uses.

## What it costs

- XML-to-serde mapping has its own conventions for attributes and text that differ from serde-xml-rs
- Not a validating parser

## Problems with the evidence

- The README numbers were added in 2019-12 against quick-xml 0.17 and serde-xml-rs 0.3.1; both have been rewritten since, and the compare crate now targets serde-xml-rs 0.8 but publishes no results
- One input file, one machine, no hardware or rustc version stated
- The README sentence says "despite not focusing on performance (there are several unnecessary copies)"; it was written in 2022 and the deserializer has changed since

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> Note that despite not focusing on performance (there are several unnecessary copies), it remains about 10x faster than serde-xml-rs.
>
> — [github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c59…](https://github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c597dcd1/README.md)

> test bench_serde_quick_xml      ... bench:   1,181,198 ns/iter (+/- 138,290)
>
> — [github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c59…](https://github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c597dcd1/README.md)

> test bench_serde_xml_rs         ... bench:  15,039,564 ns/iter (+/- 783,485)
>
> — [github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c59…](https://github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c597dcd1/README.md)

> serde-xml-rs = "0.8"
>
> — [github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c59…](https://github.com/tafia/quick-xml/blob/10d7cdad13b69c4464e76d442cb4b277c597dcd1/compare/Cargo.toml)

> serde-xml-rs = "0.3.1"
>
> — [github.com/tafia/quick-xml/blob/1898aa88b00a3227f87ad6b3d52d56938a8…](https://github.com/tafia/quick-xml/blob/1898aa88b00a3227f87ad6b3d52d56938a8d6749/compare/Cargo.toml)

> const SOURCE: &str = include_str!("../../tests/sample_rss.xml");
>
> — [github.com/tafia/quick-xml/blob/1898aa88b00a3227f87ad6b3d52d56938a8…](https://github.com/tafia/quick-xml/blob/1898aa88b00a3227f87ad6b3d52d56938a8d6749/compare/benches/bench-serde.rs)

> let rss: Rss = serde_xml_rs::from_str(SOURCE).unwrap();
>
> — [github.com/tafia/quick-xml/blob/1898aa88b00a3227f87ad6b3d52d56938a8…](https://github.com/tafia/quick-xml/blob/1898aa88b00a3227f87ad6b3d52d56938a8d6749/compare/benches/bench-serde.rs)

> assert_eq!(rss.channel.items.len(), 99);
>
> — [github.com/tafia/quick-xml/blob/1898aa88b00a3227f87ad6b3d52d56938a8…](https://github.com/tafia/quick-xml/blob/1898aa88b00a3227f87ad6b3d52d56938a8d6749/compare/benches/bench-serde.rs)

> xml = "1.0"
>
> — [github.com/RReverser/serde-xml-rs/blob/eb9d332ec4b0d4f2eb75521fc6f7…](https://github.com/RReverser/serde-xml-rs/blob/eb9d332ec4b0d4f2eb75521fc6f77fd363493cdc/Cargo.toml)

</details>
