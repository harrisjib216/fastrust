# syntect (Sublime Text syntax highlighting)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Text processing](../README.md) › [Syntax highlighting](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust (with the Oniguruma C library by default, or pure-Rust fancy-regex)` · `MIT` · 🟢 active

> Library that highlights code with Sublime Text grammars; in 2017 hand timings it was about 3x faster than VS Code's highlighter but about 6x slower than Sublime Text itself.

| | |
|---|---|
| **Beats** | Editor highlighting with TextMate grammars, timed by hand: TextMate 2, Spacemacs, Visual Studio Code and Atom, with Sublime Text 3 (same grammar and theme) alongside |
| **Claimed result** | Mid-2012 15" MacBook Pro, 9200 lines/247kb of jQuery 2.1: syntect 600ms; TextMate 2, Spacemacs and Visual Studio Code around 2ish seconds; Atom 6 seconds; Sublime Text 3 dev build 98ms (about 200ms click to pixels). syntect is about 3.3x faster than VS Code and 10x faster than Atom, and Sublime is about 6.1x faster than syntect (derived from page data). Other syntect timings: 34ms for a 1700 line 62kb XML file (50,000 lines/sec); about 138ms to load all default Sublime syntaxes, 23ms from the binary dump. |
| **Workload** | Highlighting jQuery 2.1 (9,200 lines, 247 KB) with Sublime's ES6 JavaScript grammar; editors timed from opening the file until highlighting finished |
| **Metric** | time |
| **Hardware** | Mid-2012 15-inch Retina MacBook Pro (a 2019 MacBook takes about 70% of these times) |
| **OS** | macOS |
| **Toolchain** | Oniguruma regex backend (the fancy-regex backend was slower on the author's benchmarks) |
| **Measured** | 2017 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Any Rust target; the fancy-regex backend avoids the C dependency, including for WebAssembly |
| **Install** | cargo add syntect |
| **Links** | [repository](https://github.com/trishume/syntect) · [documentation](https://docs.rs/syntect) · [benchmark](https://github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e217947d929d/Readme.md) |

## Verdict

On a mid-2012 MacBook Pro, syntect highlighted 9,200 lines of jQuery in 600 ms against about 2 seconds for TextMate 2, Spacemacs and VS Code and 6 seconds for Atom, roughly 3x and 10x faster (derived from page data). But Sublime Text 3, the one comparison the README calls fair, took 98 ms, about 6x faster than syntect, and the editor timings were taken with a stopwatch around 2017. The README itself says syntect is one of the faster engines, not the fastest.

**Why tier B:** The README's competitor timings are by hand with a stopwatch on 2012 hardware, but an independent benchmark with stated hardware and pinned versions re-measured syntect against Shiki, which uses a fork of the VS Code TextMate engine, and found a similar margin.

## Use it when

- You need highlighting in a Rust program or CLI (bat, delta and Typst are among its listed users) with the large existing library of Sublime and TextMate grammars
- Highlighting offline or in batch, such as static sites, where a few hundred milliseconds per large file is acceptable

## Skip it when

- You need the fastest highlighting: the README measured Sublime Text's own engine about 6x faster on the same grammar
- You want highlighting from a real parse tree rather than line-by-line regex grammars; tree-sitter highlight is the usual alternative (not measured here)

## How it is fast

Grammars are pre-linked so cross-language references (such as script tags in HTML) need no lookups while highlighting, scopes are packed into compact integers whose prefix tests are bit operations, regex match results are cached so Oniguruma is asked to search each line fewer times, and regexes are compiled lazily, so a binary dump of all syntaxes loads in about 23 ms.

## What it costs

- The default backend links the Oniguruma C library, which the README says many users struggle to build on Windows and WebAssembly; the pure-Rust fancy-regex backend was slower on the author's benchmarks

## Problems with the evidence

- Competitor times were taken by hand with a stopwatch and are approximate, as the README says
- The measurements date from 2017 on a 2012 laptop; Atom has since been discontinued and VS Code's tokenizer has changed
- No comparison with Pygments or tree-sitter-highlight is published
- The README says the comparisons other than Sublime are not entirely fair, since grammars and themes differ
- An independent end-to-end HTML highlighting benchmark by the author of the competing limn highlighter (Ryzen 7 PRO 8840HS, four 3-4 KB files in Go, JavaScript, Rust and JSON) measured syntect 5.3.0 at 1.02 to 5.00 MB/s against 0.49 to 1.56 MB/s for Shiki 4.6.0, which runs a fork of VS Code's TextMate grammar engine under Node.js, so syntect was 2.1x to 3.7x faster, in line with the README's 3x over VS Code; the same table has limn's non-TextMate scanner 66x to 189x faster than syntect (derived from page data).

## Evidence

<details>
<summary>11 quotes from the sources, checked 2026-12-10</summary>

> Currently `syntect` is one of the faster syntax highlighting engines, but not the fastest.
>
> — [github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e21794…](https://github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e217947d929d/Readme.md)

> All measurements were taken on a mid 2012 15" retina Macbook Pro, my new 2019 Macbook takes about 70% of these times.
>
> — [github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e21794…](https://github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e217947d929d/Readme.md)

> - Highlighting 9200 lines/247kb of jQuery 2.1 takes 600ms. For comparison:     - Textmate 2, Spacemacs and Visual Studio Code all take around 2ish seconds (measured by hand with a stopwatch, hence approximate).     - Atom takes 6 seconds     - Sublime Text 3 dev build takes `98ms` (highlighting only, takes `~200ms` click to pixels), despite having a super fancy javascript syntax definition.
>
> — [github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e21794…](https://github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e217947d929d/Readme.md)

> These comparisons aren't totally fair, except the one to Sublime Text since that is using the same theme and the same complex definition for ES6 syntax.
>
> — [github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e21794…](https://github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e217947d929d/Readme.md)

> It only takes 34ms to highlight a 1700 line 62kb XML file or 50,000 lines/sec.
>
> — [github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e21794…](https://github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e217947d929d/Readme.md)

> - `~138ms` to load and link all the syntax definitions in the default Sublime package set.     - but only `~23ms` to load and link all the syntax definitions from an internal pre-made binary dump with lazy regex compilation.
>
> — [github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e21794…](https://github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e217947d929d/Readme.md)

> Optionally use the fancy-regex crate. Unfortunately this isn't yet faster than oniguruma on our benchmarks but it might be in the future.
>
> — [github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e21794…](https://github.com/trishume/syntect/blob/8e5b9a72db01a99037efde3e8852e217947d929d/Readme.md)

> Measured on AMD Ryzen 7 PRO 8840HS (Linux `7.3.6` x86_64) across four ~3-4 KB source files in `bench/corpus`:
>
> — [github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d0124…](https://github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d01244/docs/benchmarks.md)

> | Rust | syntect (`5.3.0`, `onig`) | 2.54 MB/s | 1.02 MB/s | 2.05 MB/s | 5.00 MB/s | 66x to 189x slower |
>
> — [github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d0124…](https://github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d01244/docs/benchmarks.md)

> | Node.js | Shiki (`4.6.0`) | 0.68 MB/s | 0.49 MB/s | 0.72 MB/s | 1.56 MB/s | 58x to 128x slower |
>
> — [github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d0124…](https://github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d01244/docs/benchmarks.md)

> `limn`, Chroma, syntect, and Shiki emit inline styles without line numbers; Prism and highlight.js emit CSS class spans.
>
> — [github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d0124…](https://github.com/ekesti/limn/blob/c803bd31af8c1e688f677bb32d4cf16894d01244/docs/benchmarks.md)

</details>
