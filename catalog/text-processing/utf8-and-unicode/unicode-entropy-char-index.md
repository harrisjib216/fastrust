# char_index (IndexedChars)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [UTF-8 and Unicode](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MPL-2.0` · 🟢 active

> Char-indexable string: 4 ns to fetch a character by index vs 126 ns for chars().nth, at half the memory of a Vec<char>.

| | |
|---|---|
| **Beats** | str::chars().nth(i) on a String, and a Vec<char> |
| **Claimed result** | Index the 200th codepoint: 4ns vs 126ns for String (chars().nth) and 0.6ns for Vec<char>; memory 2,009B vs 1,006B (String) and 4,012B (Vec<char>). |
| **Workload** | Criterion: get the character at index 200 of a shuffled string of 1,000 'e's plus three non-ASCII characters, with IndexedChars::get_char, chars().nth and Vec<char> indexing. |
| **Metric** | latency; memory |
| **Measured** | 2023-08 |
| **Last commit** | 2026-11-12 |
| **Platforms** | no_std with alloc; MSRV 1.60 |
| **Install** | cargo add char_index |
| **Links** | [repository](https://github.com/unicode-entropy/char_index) · [documentation](https://docs.rs/char_index) · [benchmark](https://github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec761093169cc3df25bb2a9d8/README.md) |

## Verdict

On the README's benchmark, fetching the 200th character took 4 ns with IndexedChars against 126 ns with chars().nth on the String, while using about half the memory of a Vec<char> (2,009 vs 4,012 bytes), which answers in 0.6 ns. The test is a single 1,003-character string that is almost all ASCII, so it shows the intended trade-off rather than its limits.

**Why tier C:** First-party criterion benchmark with the code in the repository; no hardware, compiler or date, and one input.

## Use it when

- You index into text by character position repeatedly (editors, cursor math, protocol offsets counted in chars) and a Vec<char> is too large

## Skip it when

- You index once or sequentially: chars() is fine and needs no side table
- Text is mostly three- or four-byte characters (CJK, emoji): the side table costs one byte per character, so the total approaches or exceeds a Vec<char>'s four bytes per character

## How it is fast

Next to the UTF-8 string it keeps one byte per character recording how far that character's byte offset has drifted from its index, plus a short list of the points where that drift overflows a u8. A character index becomes a byte offset with one table read and a binary search of the overflow list, instead of decoding every character up to the index.

## What it costs

- Lookups are about 7x slower than a Vec<char> (4 vs 0.6 ns, derived from page data)
- MPL-2.0 licensed (weak copyleft)

## Problems with the evidence

- One input string of 1,003 characters with three non-ASCII characters; lookup cost with many multi-byte characters (more overflow points to search) is not reported
- The String figure is a linear scan to index 200, so the gap grows with the index and shrinks near the start
- No hardware or compiler stated

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-08</summary>

> A crate for ~O(1) charwise indexing into a string, without normally using as much memory as a `Vec<char>`.
>
> — [github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec7610931…](https://github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec761093169cc3df25bb2a9d8/README.md)

> 1000 "e"'s with 3 extra non ascii chars, shuffled:
>
> — [github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec7610931…](https://github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec761093169cc3df25bb2a9d8/README.md)

> |`Vec<char>`|4,012B (+ 24B direct)|0.6ns|
>
> — [github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec7610931…](https://github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec761093169cc3df25bb2a9d8/README.md)

> |`IndexedChars`|2,009B (+ 64B direct)|4ns|
>
> — [github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec7610931…](https://github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec761093169cc3df25bb2a9d8/README.md)

> |`String`|1,006B (+ 24B direct)|126ns|
>
> — [github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec7610931…](https://github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec761093169cc3df25bb2a9d8/README.md)

> b.iter(|| black_box(base_str.chars().nth(200)))
>
> — [github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec7610931…](https://github.com/unicode-entropy/char_index/blob/9e771e27f8ce0fdec761093169cc3df25bb2a9d8/benches/char_index.rs)

</details>
