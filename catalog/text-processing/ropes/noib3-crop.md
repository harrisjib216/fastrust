# crop (B-tree rope)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Ropes and text buffers](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> B-tree rope with gap-buffer leaves and O(1) clones that replayed real editing traces 3.0x to 3.8x faster than Ropey in its author's benchmark.

| | |
|---|---|
| **Beats** | Ropey 1.x as of mid-2023 (and String) |
| **Claimed result** | Editing traces, crop vs Ropey: automerge-paper 12.39 vs 44.14 ms (3.6x), rustcode 2.67 vs 7.96 ms (3.0x), sveltecomponent 0.95 vs 3.65 ms (3.8x), seph-blog1 6.47 vs 23.46 ms (3.6x); Jumprope took 12.52, 2.86, 1.08 and 6.94 ms and String 108.57, 13.40, 1.22 and 22.26 ms (ratios derived from page data). Synthetic creation, slicing, iteration and edit benchmarks: charts only. |
| **Workload** | Replaying the character-by-character editing traces from josephg/crdt-benchmarks (automerge-paper, rustcode, sveltecomponent, seph-blog1) into an empty rope; the chart-only suite covers from_str and builder construction, byte and line slicing, chunk/byte/char/line iteration, and inserting, deleting and replacing text at random offsets in 669-byte to 1.5 MB inputs. |
| **Metric** | time |
| **Hardware** | 2018 MacBook Pro, 2.2 GHz 6-core Intel Core i7 |
| **Measured** | 2023-05 |
| **Last commit** | 2026-08-23 |
| **Platforms** | Any Rust target |
| **Install** | cargo add crop |
| **Links** | [repository](https://github.com/noib3/crop) · [documentation](https://docs.rs/crop) · [benchmark](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/README.md) |

## Verdict

In the author's replay of four real editing traces crop is 3.0x to 3.8x faster than Ropey and marginally faster than Jumprope (1.01x to 1.14x). The synthetic slice, iterator and random-edit benchmarks that back the README's "extreme focus on performance" exist only as chart images.

**Why tier C:** First-party numbers with the benchmark code public (noib3/rope_benches) and the machine named, but no OS or rustc version, and the benchmark repository now builds every rope from its git HEAD rather than the 2023 versions that were measured.

## Use it when

- Text editor buffers that need line-based indexing and frequent edits
- Snapshotting the buffer for a background thread (saving, syntax highlighting) while the main thread keeps editing
- Code that already works in UTF-8 byte offsets, like String

## Skip it when

- You index by Unicode code point or need Unicode line breaks beyond LF and CRLF: Ropey supports both
- Documents are small: String was within 30% of crop on the 0.95 ms sveltecomponent trace

## How it is fast

The rope is a B-tree with up to 16 children per node whose leaves are gap buffers of up to 2 KiB, so consecutive keystrokes at one spot move only the bytes around one gap. Each node caches byte and line-break counts, so seeking by byte or line offset is O(log n), and nodes are shared through Arc, so a clone costs 16 bytes and diverging copies are copied node by node.

## What it costs

- Unsafe code in the gap buffer and tree internals
- Atomic reference counting on every node clone and drop
- MSRV 1.85
- Only LF and CRLF count as line breaks

## Problems with the evidence

- First-party benchmark from 2023 against the Ropey and Jumprope of that time; Ropey 2.0.0-beta.1 (2025) has not been measured
- The broader synthetic suite (slicing, iteration, random inserts and deletes) is published only as PNG charts
- noib3/rope_benches now depends on the git HEAD of crop, Jumprope, Ropey and others, so rerunning it does not reproduce the 2023 table
- Measured on a 2018 laptop with no OS or rustc version stated
- An independent August 2023 comparison by Troy Hinckley, who was choosing a gap buffer over ropes for his own editor project, found crop, Jumprope and his gap buffer comparable on five real editing traces with Ropey slower, and crop and Jumprope about twice as fast as Ropey with many cursors; his numbers are in charts only, and crop's memory overhead rose almost 20x after edits.

## Evidence

<details>
<summary>18 quotes from the sources, checked 2026-12-10</summary>

> The following results were obtained by running the real world, character-by-character editing traces provided by [crdt-benchmarks] on a 2018 MacBook Pro with an Intel Core i7.
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/README.md)

> | Dataset         | crop (ms) | Jumprope (ms) | Ropey (ms) | `std::string::String` (ms) |
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/README.md)

> | automerge-paper | 12.39     | 12.52         | 44.14      | 108.57                     |
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/README.md)

> | rustcode        | 2.67      | 2.86          | 7.96       | 13.40                      |
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/README.md)

> | sveltecomponent | 0.95      | 1.08          | 3.65       | 1.22                       |
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/README.md)

> | seph-blog1      | 6.47      | 6.94          | 23.46      | 22.26                      |
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/README.md)

> crop places an extreme focus on performance
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/README.md)

> Cloning a `Rope` takes up only 16 extra bytes of memory, and its copy-on-write semantics allow the actual text contents to be cloned incrementally as different clones diverge due to user edits.
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/README.md)

> Ropey can be configured to recognize all Unicode line breaks, while crop only recognizes LF and CRLF as line terminators.
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/README.md)

> All the benchmarks were run on a 2018 MacBook Pro with a (not so) mighty 2.2 GHz 6-Core Intel Core i7.
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/BENCHMARKS.md)

> [insert_char]: https://user-images.githubusercontent.com/59321248/227067924-7ca04879-7c67-423c-ba96-cd3e43d974a5.png
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/BENCHMARKS.md)

> const ARITY: usize = 16;
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/src/rope/rope.rs)

> const MAX_BYTES: usize = 2048;
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/src/rope/gap_buffer.rs)

> crop = { git = "https://github.com/noib3/crop" }
>
> — [github.com/noib3/rope_benches/blob/8728d3c1252698cc923acc1f29a07212…](https://github.com/noib3/rope_benches/blob/8728d3c1252698cc923acc1f29a072123c199f70/Cargo.toml)

> To compare editing performance we have a set of 5 real world benchmarks from the author of Jumprope.
>
> — [coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/](https://coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/)

> Aside from Ropey, all the containers have comparable performance.
>
> — [coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/](https://coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/)

> The relationship is almost perfectly linear, with Crop and Jumprope about twice as fast as Ropey but 50% slower than the gap buffer.
>
> — [coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/](https://coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/)

> Even crop, which had the lowest rope overhead in ideal conditions, has jumped almost 20x.
>
> — [coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/](https://coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/)

</details>
