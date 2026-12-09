# html5ever (Servo's HTML5 parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md) › [HTML and Markdown](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `MIT OR Apache-2.0` · 🟢 active

> Servo's spec-compliant HTML5 parser: the README's C-like speed held against Gumbo (1.36x faster) but not MyHTML (6.2x slower) in the only C comparison, from 2016.

| | |
|---|---|
| **Beats** | Spec-compliant HTML5 parsers written in C: Google's Gumbo and MyHTML (the predecessor of lexbor), the comparison html5ever's README invites |
| **Claimed result** | Claimed: the high-grade performance you would expect from an HTML parser written in C, with no numbers. All 466 pages parsed in 1 process, overall time: html5ever 4.50536 vs Gumbo 6.12951, MyHTML single mode 0.72160, MyHTML (multi-threaded) 0.50890, libhubbub 2.23302; memory at the end 30715904 vs 29319168 (Gumbo) and 31805440 (MyHTML single mode) bytes. 1.36x faster than Gumbo, 6.2x slower than MyHTML single mode, 2.0x slower than libhubbub (ratios derived from page data) |
| **Workload** | Full parsing (tokenizer plus tree builder) of 466 home pages from the Alexa top 500, all in one process; html5ever driven from C through a wrapper written for the test. |
| **Metric** | total time (seconds, units not printed on the page); memory in bytes |
| **Hardware** | Intel Core i7-3615QM @ 2.30GHz, 8 GB DDR3 (MacBook Pro) |
| **OS** | macOS (Darwin 15.3.0) |
| **Toolchain** | Apple LLVM 7.0.2 (clang-700.1.81) for the C parsers; Rust version and html5ever version not stated (early 2016) |
| **Measured** | 2016-03 |
| **Last commit** | 2026-11-14 |
| **Platforms** | portable |
| **Install** | cargo add html5ever (or scraper for a DOM with CSS selectors) |
| **Links** | [repository](https://github.com/servo/html5ever) · [documentation](https://docs.rs/html5ever) · [benchmark](https://lexborisov.github.io/benchmark-html-parsers/) |

## Verdict

The README promises the performance you would expect from a C HTML parser. The only published head-to-head with C parsers, from 2016, found html5ever 1.36x faster than Gumbo but 6.2x slower than single-threaded MyHTML and 2.0x slower than libhubbub over 466 Alexa top-500 pages, and nothing newer measures it against lexbor.

**Why tier B:** Independent of html5ever's authors, with the benchmark code linked and the CPU and C compiler stated; run by MyHTML's author through a C wrapper, and ten years old.

## Use it when

- You need browser-grade, spec-compliant HTML5 parsing in Rust (malformed markup handled the way browsers do), for example through scraper.
- Memory safety on untrusted HTML matters more than the last factor of a few in speed.

## Skip it when

- You only need to rewrite or scan HTML in a stream: lol-html's tokenizer was 4x-8x faster than html5ever's in a 2022 Rust benchmark.
- Parsing throughput is the bottleneck and C bindings are acceptable: MyHTML, and now lexbor, were built to be much faster than html5ever in the C comparison.

## How it is fast

The tokenizer is a hand-written state machine over tendrils, reference-counted byte buffers whose substrings share the input without copying, and tag and attribute names are interned atoms (string_cache), so comparing names is a pointer comparison. The tree builder calls into a TreeSink trait, so the DOM representation is up to the caller rather than a fixed heap of nodes.

## What it costs

- Full spec compliance (adoption agency, foster parenting, document.write hooks) costs speed compared with lenient tokenizers.
- No built-in DOM: you supply a TreeSink or use markup5ever_rcdom or scraper.

## Problems with the evidence

- The numbers are from March 2016; html5ever, Gumbo (since archived) and MyHTML (replaced by lexbor) have all changed since, and no current html5ever-vs-lexbor benchmark was found.
- The run was published by MyHTML's author; html5ever was called through a C wrapper written by a helper for the test, which may add overhead.
- The page prints overall times without units and without stating the html5ever or rustc version.
- The C parsers' results include MyHTML's multi-threaded mode (0.50890); the single-mode figure is the fair comparison.

## Evidence

<details>
<summary>14 quotes from the sources, checked 2026-12-08</summary>

> Being built with Rust also makes the library come with the high-grade performance you would expect from an HTML parser written in C.
>
> — [github.com/servo/html5ever/blob/492f52a02fd07c2321e59ccff90038e26b9…](https://github.com/servo/html5ever/blob/492f52a02fd07c2321e59ccff90038e26b9c90bc/README.md)

> Let's measure time/memory for 466 HTML files by Alexa TOP500.
>
> — [lexborisov.github.io/benchmark-html-parsers/](https://lexborisov.github.io/benchmark-html-parsers/)

> Ex vivo test result. Running all (466) pages in 1 process:
>
> — [lexborisov.github.io/benchmark-html-parsers/](https://lexborisov.github.io/benchmark-html-parsers/)

> MyHTML: Overall time: 0.50890;
>
> — [lexborisov.github.io/benchmark-html-parsers/](https://lexborisov.github.io/benchmark-html-parsers/)

> MyHTML Single Mode: Overall time: 0.72160; Memory at the beginning: 1052672; Memory at the end: 31805440
>
> — [lexborisov.github.io/benchmark-html-parsers/](https://lexborisov.github.io/benchmark-html-parsers/)

> Gumbo: Overall time: 6.12951; Memory at the beginning: 1052672; Memory at the end: 29319168
>
> — [lexborisov.github.io/benchmark-html-parsers/](https://lexborisov.github.io/benchmark-html-parsers/)

> HTML5Ever: Overall time: 4.50536; Memory at the beginning: 1052672; Memory at the end: 30715904
>
> — [lexborisov.github.io/benchmark-html-parsers/](https://lexborisov.github.io/benchmark-html-parsers/)

> libhubbub: Overall time: 2.23302;
>
> — [lexborisov.github.io/benchmark-html-parsers/](https://lexborisov.github.io/benchmark-html-parsers/)

> The undisputed leader in speed is MyHTML. Gumbo is the memory leader, not surprisingly. HTML5Ever has fallen flat, to put it mildly.
>
> — [lexborisov.github.io/benchmark-html-parsers/](https://lexborisov.github.io/benchmark-html-parsers/)

> Alexey agreed (kudos to him!) and made a C wrapper for parser testing.
>
> — [lexborisov.github.io/benchmark-html-parsers/](https://lexborisov.github.io/benchmark-html-parsers/)

> Intel® Core(TM) i7-3615QM CPU @ 2.30GHz
>
> — [lexborisov.github.io/benchmark-html-parsers/](https://lexborisov.github.io/benchmark-html-parsers/)

> Apple LLVM version 7.0.2 (clang-700.1.81)
>
> — [lexborisov.github.io/benchmark-html-parsers/](https://lexborisov.github.io/benchmark-html-parsers/)

> As MyHTML's author, I found it morally hard doing such testing.
>
> — [lexborisov.github.io/benchmark-html-parsers/](https://lexborisov.github.io/benchmark-html-parsers/)

> Mar 16 2016
>
> — [habr.com/en/articles/279409/](https://habr.com/en/articles/279409/)

</details>
