# jumprope (skip-list rope)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Ropes and text buffers](README.md)</sub>

**Tier B** (independent measurement) · ✅ Holds up · Open source · `Rust` · `ISC OR Apache-2.0` · 🔴 abandoned

> Skip-list rope with gap-buffer nodes that replayed real editing traces 2.8x to 3.9x faster than ropey, in its author's run and in an independent one.

| | |
|---|---|
| **Beats** | ropey 1.x (1.3 in the author's 2021 run; the mid-2023 release in crop's independent run) |
| **Claimed result** | Author's run on a Ryzen 5800X, jumprope vs ropey: automerge-paper 6.66 vs 25.16 ms (3.8x), rustcode 1.66 vs 4.71 ms (2.8x), sveltecomponent 0.59 vs 2.31 ms (3.9x), seph-blog1 3.81 vs 13.04 ms (3.4x); README: "about 3x faster than ropey". Independent run by crop's author: automerge-paper 12.52 vs 44.14 ms (3.5x), rustcode 2.86 vs 7.96 ms (2.8x), sveltecomponent 1.08 vs 3.65 ms (3.4x), seph-blog1 6.94 vs 23.46 ms (3.4x); String took 108.57, 13.40, 1.22 and 22.26 ms (ratios derived from page data) |
| **Workload** | Replaying four real character-by-character editing traces from josephg/crdt-benchmarks (automerge-paper, the 260K-edit recording of an academic paper being written; rustcode; sveltecomponent; seph-blog1) into an empty rope, timed with criterion. |
| **Metric** | time |
| **Hardware** | Author: AMD Ryzen 5800X, single core; independent run: 2018 MacBook Pro, 2.2 GHz 6-core Intel Core i7 |
| **Toolchain** | Author: workspace release profile with lto = true, codegen-units = 1; rustc version not stated in either run |
| **Measured** | 2021-10 |
| **Last commit** | 2023-05-20 |
| **Platforms** | Any Rust target; the author ships a WASM build (18 kB brotli) |
| **Install** | cargo add jumprope |
| **Links** | [repository](https://github.com/josephg/jumprope-rs) · [documentation](https://docs.rs/jumprope) · [benchmark](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/README.md) |

## Verdict

The README's "about 3x faster than ropey" holds in the author's 2021 trace replay (2.8x to 3.9x) and in an independent 2023 run by crop's author (2.8x to 3.5x). Ropey is no longer the only fast option: in that same run crop was 1% to 14% faster than jumprope, and neither run measured ropey 2.0.

**Why tier B:** Independent run by the author of a competing rope (crop) with public benchmark code (noib3/rope_benches) and the machine named loosely, but no OS or rustc version; the author's own table names the CPU and the repository's release profile but not the rustc version.

## Use it when

- Applying keystroke-level edits to large documents, such as an editor buffer or the text of a CRDT
- Code that indexes by Unicode character or, with the wchar_conversion feature, by UTF-16 offsets from JavaScript
- WASM bundle size matters: the README puts it at 18 kB brotli against ropey's 30 kB

## Skip it when

- Strings are under about 100 bytes: the README itself recommends String or a small-string crate
- You need line/column indexing or O(1) clones for snapshots: ropey and crop have both, and crop matched jumprope's speed in the independent run
- You need an actively maintained dependency: the last commit and release are from 2023

## How it is fast

The rope is a skip list whose nodes each hold a gap buffer of up to 392 bytes, so a run of keystrokes in one place is a short memmove inside one node, and each skip-list link records the character count it spans, so finding a character offset takes O(log n). JumpRopeBuf goes further by merging adjacent keystrokes before applying them.

## What it costs

- Unsafe code in the node layout and gap buffers
- Cloning copies the whole text, unlike ropey and crop's shared nodes
- UTF-16 position conversion is opt-in and slows edits by about 15% per the README
- No line-based API in the released crate

## Problems with the evidence

- Both runs are old: the author's table dates from October 2021 against ropey 1.3, and crop's from 2023; ropey 2.0.0-beta.1 (2025) has not been measured
- The author's "Raw string" column (3,908 ms on automerge-paper) finds each byte offset by scanning chars from the start; crop's String replay of the same trace took 108.57 ms, so the README's String figures overstate the gap
- In crop's run String was nearly as fast as jumprope on the small sveltecomponent trace (1.22 vs 1.08 ms)
- The independent run was made by the author of a competing rope, on a 2018 laptop, with no OS or rustc version stated

## Evidence

<details>
<summary>19 quotes from the sources, checked 2026-12-08</summary>

> jumprope is about 3x faster than ropey when processing real editing operations (see below) and jumprope compiles to a smaller wasm bundle. (Ropey is 30kb brotli compressed, vs 18kb for jumprope).
>
> — [github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe1…](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/README.md)

> Running on a single core of a Ryzen 5800X:
>
> — [github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe1…](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/README.md)

> | automerge-paper | 3908.13 ms | 518.75 ms | 25.16 ms | 16.28 ms    | 6.66 ms  |
>
> — [github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe1…](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/README.md)

> | rustcode        | 569.44 ms  | DNF       | 4.71 ms  | 3.93 ms     | 1.66 ms  |
>
> — [github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe1…](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/README.md)

> | sveltecomponent | 41.05 ms   | 24.83 ms  | 2.31 ms  | 1.59 ms     | 0.59 ms  |
>
> — [github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe1…](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/README.md)

> | seph-blog1      | 1238.44 ms | DNF       | 13.04 ms | 10.01 ms    | 3.81 ms  |
>
> — [github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe1…](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/README.md)

> If your strings are very small (less than 100 bytes), you should probably just use Rust's built in
>
> — [github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe1…](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/README.md)

> the extra bookkeeping slows down jumprope by about 15%.
>
> — [github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe1…](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/README.md)

> Instead of simply being implemented as a skiplist, jumprope is a skiplist where each leaf node contains a [Gap Buffer]
>
> — [github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe1…](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/README.md)

> [profile.release] lto = true codegen-units = 1
>
> — [github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe1…](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/Cargo.toml)

> pub(crate) const NODE_STR_SIZE: usize = 392;
>
> — [github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe1…](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/src/jumprope.rs)

> let byte_pos = self.char_indices().skip(char_pos).next()
>
> — [github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe1…](https://github.com/josephg/jumprope-rs/blob/3981256e4e741d8b19efe26ffcfcfe178332eda0/rope_benches/src/edittablestr.rs)

> The following results were obtained by running the real world, character-by-character editing traces provided by [crdt-benchmarks] on a 2018 MacBook Pro with an Intel Core i7.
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

> whereas cloning a `JumpRope` involves re-allocating the actual text contents, just like it would with a regular `String`.
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/README.md)

> All the benchmarks were run on a 2018 MacBook Pro with a (not so) mighty 2.2 GHz 6-Core Intel Core i7.
>
> — [github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b…](https://github.com/noib3/crop/blob/291ebca637a1cf8b548adb61ffcff08132009d0b/BENCHMARKS.md)

</details>
