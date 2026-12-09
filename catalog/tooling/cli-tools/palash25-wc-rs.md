# wc-rs

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> A first-Rust-project wc clone reported 2.7x faster than GNU wc, but it counts ASCII words and bytes rather than doing wc's locale-aware work.

| | |
|---|---|
| **Beats** | GNU wc (coreutils version and locale not stated) |
| **Claimed result** | hyperfine, wc big-file-1 big-file-2: GNU wc 24.849 s ± 1.183 s vs wc-rs 9.298 s ± 0.224 s, about 2.7x (derived from page data) |
| **Workload** | Count lines, words and characters of two large text files |
| **Metric** | Wall-clock time (hyperfine mean of 10 runs) |
| **OS** | Linux (distribution not stated) |
| **Toolchain** | cargo build --release (opt-level 3) |
| **Measured** | 2019-10 |
| **Last commit** | 2020-01-16 |
| **Platforms** | Any Rust target |
| **Install** | cargo install wc-rs |
| **Links** | [repository](https://github.com/palash25/wc-rs) · [documentation](https://docs.rs/crate/wc-rs/latest) · [benchmark](https://github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633af58/README.md) |

## Verdict

The README's hyperfine runs give GNU wc 24.849 s against wc-rs 9.298 s on two unnamed big files, about 2.7x (derived from page data). wc-rs does less work than wc: it reads the whole file into one String (so invalid UTF-8 aborts the count), splits words on ASCII whitespace only, and its -m 'chars' count is contents.len(), which is bytes. GNU wc in a UTF-8 locale decodes multibyte characters to find word boundaries, which is where its time goes; the locale is not stated. The 'Time test' block compares two builds of wc-rs, not wc. GNU wc has also been sped up since: coreutils 9.5 (2024) made it much faster in single-byte locales and somewhat faster in multi-byte ones.

**Why tier C:** First-party hyperfine output with 10 runs each; the files, wc version, locale, hardware and toolchain are not given.

## Use it when

- Learning: it is a short, readable example of a Rust CLI

## Skip it when

- You need correct character counts or Unicode whitespace handling
- Files may be larger than memory or not valid UTF-8
- You have GNU coreutils 9.5 or later, whose wc was made much faster in single-byte locales

## How it is fast

It reads the file into a String and counts with str::lines and split_ascii_whitespace, never decoding characters, while GNU wc in a UTF-8 locale calls the multibyte conversion routines to classify whitespace.

## What it costs

- Memory use equals file size plus vectors of every line and word slice

## Problems with the evidence

- Not the same work: ASCII-only word splitting and byte counts reported as characters
- Whole file loaded into memory; invalid UTF-8 aborts the count
- wc's locale and version not stated
- The 'Time test' block compares an installed wc-rs with a release build of wc-rs

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-09</summary>

> To my surprise this naive implementation turned out to be faster than the original C implementation of `wc`, take a look at some [numbers](#Stats).
>
> — [github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633…](https://github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633af58/README.md)

> Time (mean ± σ):     24.849 s ±  1.183 s    [User: 24.538 s, System: 0.309 s]
>
> — [github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633…](https://github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633af58/README.md)

> Benchmark #1: ./Projects/wc/target/release/wc-rs big-file-1 big-file-2
>
> — [github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633…](https://github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633af58/README.md)

> Time (mean ± σ):      9.298 s ±  0.224 s    [User: 6.519 s, System: 2.777 s]
>
> — [github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633…](https://github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633af58/README.md)

> let words: Vec<&str> = contents.split_ascii_whitespace().collect();
>
> — [github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633…](https://github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633af58/src/main.rs)

> self.total.characters += contents.len();
>
> — [github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633…](https://github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633af58/src/main.rs)

> match fd.read_to_string(&mut contents) {
>
> — [github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633…](https://github.com/palash25/wc-rs/blob/2b74703e56b54879c4df470f22427466b633af58/src/main.rs)

> wc is now much faster in single-byte locales and somewhat faster in   multi-byte locales.
>
> — [github.com/coreutils/coreutils/blob/21901bd6ee481e1ab4233bed192f5cb…](https://github.com/coreutils/coreutils/blob/21901bd6ee481e1ab4233bed192f5cb2eda07426/NEWS)

</details>
