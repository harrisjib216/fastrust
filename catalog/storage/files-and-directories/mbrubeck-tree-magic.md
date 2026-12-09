# tree_magic_mini (MIME type detection by type tree; fork of tree_magic)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Files and directories](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🟢 active

> MIME detection by walking a type tree; its "much faster than file" numbers are a 2017 run of an ancestor on a private folder.

| | |
|---|---|
| **Beats** | file(1) / libmagic 5.30 (`file --mime-type`) |
| **Claimed result** | README (original tree_magic text): "This is fast. FAST." tmagic 0.2.0 real 0m0.063s against file-5.30 --mime-type real 0m0.924s on one folder, about 14.7x (derived from page data). Library microbenchmarks for tree_magic 0.2.0: from_u8 on a PNG 4,421 ns/iter, on plain text 112,578 ns/iter; no libmagic counterpart. |
| **Workload** | Detect the MIME type of every file in the author's Downloads folder with the tmagic CLI and with file --mime-type, warm cache, timed with time. |
| **Metric** | wall time (time real, single run) |
| **Hardware** | Intel Core i7 640M (dual core) |
| **OS** | openSUSE Tumbleweed |
| **Toolchain** | cargo build --release (rustc version not stated); file 5.30 from the distribution |
| **Measured** | 2017-04 |
| **Last commit** | 2025-11-14 |
| **Platforms** | Any Rust target; reads the shared-mime-info database at run time or embeds it with the GPL tree_magic_db feature |
| **Install** | cargo add tree_magic_mini |
| **Links** | [repository](https://github.com/mbrubeck/tree_magic) · [documentation](https://docs.rs/tree_magic_mini) · [benchmark](https://github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa83097872c/README.md) |

## Verdict

The only comparison is inherited from the original tree_magic README: tmagic 0.2.0 against file 5.30 over the author's private Downloads folder on a 2010 dual-core laptop, 0.063 s against 0.924 s, about 2017. It is stale (tree_magic 0.2.0 was released in April 2017; this fork is 3.2), unreproducible (private files, one warm run), not like-for-like (400 MIME types against libmagic's 855, magic numbers only), and cannot be rerun with this crate, which removed the tmagic binary.

**Why tier C:** First-party; CPU, OS and timing tool stated, but the data set is private and the numbers are for an ancestor version of a different crate.

## Use it when

- You want MIME types from the freedesktop shared-mime-info database without linking libmagic
- You need to ask whether a file is of one given type (match_u8), which skips the full tree walk

## Skip it when

- You need libmagic's coverage and detail (it knew 855 MIME types to tree_magic's 400 in the original test, plus non-MIME descriptions)
- You chose it because of the speed comparison: nothing current measures it against file or the infer crate

## How it is fast

Types from the shared-mime-info database are arranged as a tree of subclasses, so detection starts at the root and only tests the children of types that matched, checking common types first; the first 4 KiB of a file are read once and handed to every checker. libmagic instead runs its flat list of magic rules, which also cover many more types and attributes.

## What it costs

- Only magic-number and filename-free content checks from shared-mime-info; fewer types than libmagic
- Embedding the database pulls in GPL-licensed data

## Problems with the evidence

- The fork removed the tmagic binary, so the published comparison cannot be rerun with this crate
- Private input set, single warm run, measured around April 2017
- The README says its microbenchmarks are for tree_magic 0.2.0 on the same 2010 laptop

## Evidence

<details>
<summary>9 quotes from the sources, checked 2026-12-08</summary>

> This is fast. FAST.
>
> — [github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa…](https://github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa83097872c/README.md)

> This is a test of my Downloads folder (sorry, can't find a good publicly available set of random files) on OpenSUSE Tumbleweed.
>
> — [github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa…](https://github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa83097872c/README.md)

> System is a dual-core Intel Core i7 640M, and results were measured with `time`.
>
> — [github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa…](https://github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa83097872c/README.md)

> tmagic 0.2.0 | 0m0.063s | 0m0.052s | 0m0.004s file-5.30 --mime-type | 0m0.924s | 0.800s | 0.116s
>
> — [github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa…](https://github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa83097872c/README.md)

> (On my system tree_magic supports 400 types, while `/usr/share/misc/magic` contains 855 `!:mime` tags.)
>
> — [github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa…](https://github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa83097872c/README.md)

> test from_u8::image_png        ... bench:       4,421 ns/iter (+/- 1,795)     test from_u8::text_plain       ... bench:     112,578 ns/iter (+/- 11,778)
>
> — [github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa…](https://github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa83097872c/README.md)

> * Removed the optional `cli` feature and `tmagic` binary.
>
> — [github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa…](https://github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa83097872c/README.md)

> Continue reading for the original `tree_magic` documentation.
>
> — [github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa…](https://github.com/mbrubeck/tree_magic/blob/75bf1b01dc81d5c0b3377a3202792fa83097872c/README.md)

> 2017-04-15T15:47:56.092710Z
>
> — [crates.io/api/v1/crates/tree_magic/0.2.0](https://crates.io/api/v1/crates/tree_magic/0.2.0)

</details>
