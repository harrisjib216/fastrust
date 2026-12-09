# content_inspector (binary-or-text and BOM detection)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT/Apache-2.0` · 🔴 abandoned

> Guesses whether a buffer is binary or text (and which UTF BOM it has) from its first 1 KB; its README says about 250x faster than file --mime, with no benchmark behind the number.

| | |
|---|---|
| **Beats** | file --mime (libmagic) used to decide whether a file is binary or text |
| **Claimed result** | About a factor of 250 faster than `file --mime` for deciding whether something is a binary or a text file. |
| **Workload** | Not stated; the README's CLI example inspects files such as JPEG, PNG, PDF and UTF-8/16/32 text with and without a BOM |
| **Metric** | time (ratio only) |
| **Measured** | 2018-06 |
| **Last commit** | 2018-11-04 |
| **Platforms** | All Rust targets |
| **Install** | cargo add content_inspector |
| **Links** | [repository](https://github.com/sharkdp/content_inspector) · [documentation](https://docs.rs/content_inspector) · [benchmark](https://github.com/sharkdp/content_inspector/blob/2b4d04be93df3b51f4c20b9773944750097246a7/README.md) |

## Verdict

The one published number, about 250x faster than file --mime, is plausible but compares a NUL-byte scan of the first 1024 bytes plus a BOM check against libmagic's full format identification, which answers a much bigger question. No workload, method or machine is given, and the README itself warns the heuristic can be wrong.

**Why tier D:** A single first-party sentence with no benchmark code, inputs, method, hardware or date beyond the 2018 commit that added it.

## Use it when

- You only need a grep-style binary/text decision, for example to skip binary files in a pager, search or diff tool
- You want to recognise UTF-16 or UTF-32 text by its BOM before decoding

## Skip it when

- You need the actual file type or MIME type: it only says binary, UTF-8 or one of the BOM encodings
- Text may contain NUL bytes or binary formats may lack them in the first kilobyte (the README names binary PGM): the heuristic then answers wrongly

## How it is fast

It checks for a byte order mark and otherwise looks for a NUL byte in at most the first 1024 bytes, which is the same cheap test grep and git diff use. libmagic instead walks a large database of magic patterns to identify the exact format.

## What it costs

- Heuristic: only the first 1024 bytes are scanned when no BOM is found, so later binary content is missed
- No format detection beyond binary versus text

## Problems with the evidence

- The 250x figure has no published benchmark, input set or machine
- file --mime does far more work (full format identification); the comparison measures the cost of asking a narrower question
- A reported encoding is not checked: the README says a UTF_16LE result is no guarantee the buffer decodes as UTF-16LE

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> If you only want to detect whether something is a binary or text file, this is about a factor of 250 faster than `file --mime ...`.
>
> — [github.com/sharkdp/content_inspector/blob/2b4d04be93df3b51f4c20b977…](https://github.com/sharkdp/content_inspector/blob/2b4d04be93df3b51f4c20b9773944750097246a7/README.md)

> Also, for performance reasons, only the first 1024 bytes are checked for the NULL-byte (if no BOM was detected).
>
> — [github.com/sharkdp/content_inspector/blob/2b4d04be93df3b51f4c20b977…](https://github.com/sharkdp/content_inspector/blob/2b4d04be93df3b51f4c20b9773944750097246a7/README.md)

> Note that **this analysis can fail**.
>
> — [github.com/sharkdp/content_inspector/blob/2b4d04be93df3b51f4c20b977…](https://github.com/sharkdp/content_inspector/blob/2b4d04be93df3b51f4c20b9773944750097246a7/README.md)

> If this library reports a certain type of encoding (say `UTF_16LE`), there is **no guarantee** that the binary buffer can actually be decoded as UTF-16LE.
>
> — [github.com/sharkdp/content_inspector/blob/2b4d04be93df3b51f4c20b977…](https://github.com/sharkdp/content_inspector/blob/2b4d04be93df3b51f4c20b9773944750097246a7/README.md)

> const MAX_SCAN_SIZE: usize = 1024;
>
> — [github.com/sharkdp/content_inspector/blob/2b4d04be93df3b51f4c20b977…](https://github.com/sharkdp/content_inspector/blob/2b4d04be93df3b51f4c20b9773944750097246a7/src/lib.rs)

</details>
