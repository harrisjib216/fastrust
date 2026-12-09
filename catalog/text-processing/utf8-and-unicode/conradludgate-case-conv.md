# case-conv

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> ASCII-fast-path case conversion that measured 60x faster than std in May 2022; Rust 1.63 added the same fast path to str::to_lowercase/to_uppercase.

| | |
|---|---|
| **Beats** | std's str::to_lowercase and str::to_uppercase as of Rust 1.61/1.62 (char-by-char), and str::is_ascii |
| **Claimed result** | Ryzen 5 3600X: lowercase/ascii 8.6962 us vs lowercase/ascii_std 521.49 us; uppercase/ascii 8.7534 us vs 440.59 us; Apple M1: lowercase/ascii 4.4085 us vs 279.42 us; is_ascii 3.7584 us vs 6.9151 us (std_lib). About 60x for case conversion on the Ryzen (derived from page data). |
| **Workload** | Lowercasing and uppercasing the text of Macbeth (all ASCII, or with 4 wide UTF-8 characters at the end), and checking it for ASCII |
| **Metric** | Time per call (criterion) |
| **Hardware** | Ryzen 5 3600X on Linux; Apple M1 on macOS Monterey |
| **OS** | Linux; macOS Monterey |
| **Measured** | 2022-05 |
| **Last commit** | 2022-05-27 |
| **Platforms** | Any (pure Rust) |
| **Install** | cargo add case-conv |
| **Links** | [repository](https://github.com/conradludgate/case-conv) · [documentation](https://docs.rs/case-conv) · [benchmark](https://github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae1925cc76d2187/README.md) |

## Verdict

The 60x gap was real against the std of May 2022 (8.6962 us vs 521.49 us to lowercase Macbeth on a Ryzen 5 3600X), but Rust 1.63.0, released in August 2022, gave str::to_lowercase and to_uppercase the same trick: a convert_while_ascii pass that checks and converts a word-sized chunk of ASCII at a time before falling back to per-char Unicode mapping, and current std processes 16-byte chunks for auto-vectorization. Against today's std the crate's headline numbers no longer describe a gap, and it has not been touched since May 2022.

**Why tier C:** First-party criterion runs with CPUs named and bench code in the repository, but no rustc version; the comparison is against a std that has since changed.

## Skip it when

- Any toolchain from Rust 1.63 on: str::to_lowercase and to_uppercase already take an ASCII fast path
- Text that is mostly non-ASCII, where both fall back to per-char mapping

## How it is fast

Scans the input a machine word (or an unrolled block) at a time to confirm it is ASCII, converts those bytes with a branch-free per-byte map the compiler vectorizes, and only falls back to Unicode case mapping for the non-ASCII rest.

## What it costs

- An extra dependency for what std now does
- Unmaintained since 2022

## Problems with the evidence

- Measured against the std of Rust 1.61/1.62; std 1.63.0 shipped convert_while_ascii a few months later
- No rustc version in the README
- The "unicode" input is ASCII except for 4 characters at the end, so it exercises the ASCII path
- Whether std str::is_ascii has since closed the is_ascii gap was not measured here

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> Tests performed with a copy of the Macbeth play text. One with ascii only, the other with 4 wide UTF-8 chars directly at the end of the text.
>
> — [github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae…](https://github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae1925cc76d2187/README.md)

> Tests performed on a Ryzen 5 3600X on Linux
>
> — [github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae…](https://github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae1925cc76d2187/README.md)

> lowercase/ascii         time:   [8.6785 us 8.6962 us 8.7166 us] *
>
> — [github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae…](https://github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae1925cc76d2187/README.md)

> lowercase/ascii_std     time:   [520.37 us 521.49 us 522.65 us]
>
> — [github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae…](https://github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae1925cc76d2187/README.md)

> uppercase/ascii         time:   [8.7429 us 8.7534 us 8.7635 us] *
>
> — [github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae…](https://github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae1925cc76d2187/README.md)

> uppercase/ascii_std     time:   [439.54 us 440.59 us 441.86 us]
>
> — [github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae…](https://github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae1925cc76d2187/README.md)

> lowercase/ascii         time:   [4.4029 us 4.4085 us 4.4152 us] *
>
> — [github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae…](https://github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae1925cc76d2187/README.md)

> lowercase/ascii_std     time:   [279.34 us 279.42 us 279.50 us]
>
> — [github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae…](https://github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae1925cc76d2187/README.md)

> is_ascii/case_conv      time:   [3.7527 us 3.7584 us 3.7646 us] * is_ascii/std_lib        time:   [6.8951 us 6.9151 us 6.9367 us]
>
> — [github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae…](https://github.com/conradludgate/case-conv/blob/0663cfd8f2b895c4e612c6e8dae1925cc76d2187/README.md)

> let out = convert_while_ascii(self.as_bytes(), u8::to_ascii_lowercase);
>
> — [github.com/rust-lang/rust/blob/4b91a6ea7258a947e59c6522cd5898e7c0a6…](https://github.com/rust-lang/rust/blob/4b91a6ea7258a947e59c6522cd5898e7c0a6a88f/library/alloc/src/str.rs)

> // perform the case conversions on N bytes (gets heavily autovec'd)
>
> — [github.com/rust-lang/rust/blob/4b91a6ea7258a947e59c6522cd5898e7c0a6…](https://github.com/rust-lang/rust/blob/4b91a6ea7258a947e59c6522cd5898e7c0a6a88f/library/alloc/src/str.rs)

> // Process the input in chunks of 16 bytes to enable auto-vectorization.
>
> — [github.com/rust-lang/rust/blob/dc658f12508b07c607491bf9f8c9e63f441c…](https://github.com/rust-lang/rust/blob/dc658f12508b07c607491bf9f8c9e63f441c6832/library/alloc/src/str.rs)

</details>
