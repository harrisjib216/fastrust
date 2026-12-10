# minify-html (HTML, JS and CSS minifier)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Language tooling (parsers, compilers, formatters, bundlers)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟢 active

> Rust HTML minifier with oxc and lightningcss for inline JS/CSS; a relative-speed chart puts it about 14x html-minifier, with no times or hardware.

| | |
|---|---|
| **Beats** | html-minifier 4.0.0 (Node.js, the long-standing default HTML minifier) and minimize 2.2.0 |
| **Claimed result** | README: "Advanced minification strategy beats other minifiers in effectiveness while still being much faster." Average speed chart, relative to the fastest (minify-html-onepass = 100%), read from the image (derived from page data): html-minifier about 3%, minimize about 10%, minify-html about 44%, so minify-html is roughly 14x html-minifier and 4x minimize. |
| **Workload** | Minify 13 HTML pages fetched from popular sites (Amazon, BBC, Google, Wikipedia and others), already mostly minified, with each minifier including inline CSS and JS; average relative speed. |
| **Metric** | relative speed (chart only) |
| **Measured** | 2025-03 |
| **Last commit** | 2025-11-05 |
| **Platforms** | Rust crate, CLI (minhtml), Node.js, Python, Ruby, Java and WASM bindings |
| **Install** | cargo add minify-html |
| **Links** | [repository](https://github.com/wilsonzlin/minify-html) · [documentation](https://docs.rs/minify-html) · [benchmark](https://github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1ad878f8e4f38d/bench/README.md) |

## Verdict

The only speed evidence is a bar chart of relative performance with no times: read from the image, minify-html is about 44% of its onepass variant's speed, html-minifier about 3% and minimize about 10%, which would make it roughly 14x html-minifier and 4x minimize. The chart has no hardware, date or absolute numbers, the inputs are 13 already-minified popular pages, and the comparison is against html-minifier 4.0.0, unmaintained since 2019, rather than its maintained fork html-minifier-terser.

**Why tier D:** Chart-only first-party result (PNG committed in March 2025); runnable harness in bench/, but no numbers, machine or versions on the page.

## Use it when

- You minify HTML in a build or at request time and html-minifier is a measurable cost
- You want one native tool for HTML plus inline CSS and JS from Rust, Node, Python, Ruby or Java

## Skip it when

- Your pages are already minified by a bundler; the benchmark pages already were, and gains there are in milliseconds
- You need html-minifier-terser's full option set and exact output

## How it is fast

A single Rust pass tokenizes HTML with context-aware whitespace and attribute rules instead of building and re-serialising a DOM in JavaScript, and inline CSS and JS go to lightningcss and oxc, both native. The onepass variant minifies in place in one pass and is faster still.

## What it costs

- Output differs from html-minifier; aggressive whitespace removal must match how the page uses whitespace
- Native binary or binding needed in JavaScript toolchains

## Problems with the evidence

- Chart only: relative bars without times, machine, date or versions on the page
- Compared against html-minifier 4.0.0 (2019), not the maintained html-minifier-terser
- The inputs are mostly minified already, per the bench README
- The README chart is first-party
- Independently, the turbohtml project (a competing C-based Python HTML library by tox-dev) timed minify-html's Python binding with pyperf on CPython 3.14.6 on an Apple M4 in 2026, with its CSS and JS minification off: on four real pages from 10 kB to 235 kB it took 80.8 µs to 1.92 ms, about 11-14x faster than the pure-Python htmlmin (1.12 ms to 21.5 ms, derived from page data) with 3-10% smaller output, but 1.2-2.6x slower than turbohtml itself; html-minifier-terser was only timed through its CLI, so that comparison is dominated by process startup.

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-10</summary>

> - Advanced minification strategy beats other minifiers in effectiveness while still being much faster.
>
> — [github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1a…](https://github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1ad878f8e4f38d/README.md)

> Comparison with [html-minifier](https://github.com/kangax/html-minifier) and [minimize](https://github.com/Swaagie/minimize), run on the top web pages.
>
> — [github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1a…](https://github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1ad878f8e4f38d/README.md)

> <img width="400" alt="Chart showing speed of HTML minifiers" src="./bench/graphs/average-speeds.png">
>
> — [github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1a…](https://github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1ad878f8e4f38d/README.md)

> **Note that these pages are already mostly minified.**
>
> — [github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1a…](https://github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1ad878f8e4f38d/bench/README.md)

> Results depend on the input, so charts show performance relative to minify-html as a percentage.
>
> — [github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1a…](https://github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1ad878f8e4f38d/bench/README.md)

> "html-minifier": "4.0.0"
>
> — [github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1a…](https://github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1ad878f8e4f38d/bench/runners/html-minifier/package.json)

> "minimize": "2.2.0"
>
> — [github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1a…](https://github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1ad878f8e4f38d/bench/runners/minimize/package.json)

> - Uses [oxc](https://github.com/oxc-project/oxc) and [lightningcss](https://github.com/parcel-bundler/lightningcss) for super fast JS and CSS minification.
>
> — [github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1a…](https://github.com/wilsonzlin/minify-html/blob/697c04ac49673ec6f981e7c47e1ad878f8e4f38d/README.md)

> Every number here comes from pyperf on CPython 3.14.6 (a release build) on an Apple M4 running macOS 26.
>
> — [turbohtml.readthedocs.io/en/stable/development/performance.html](https://turbohtml.readthedocs.io/en/stable/development/performance.html)

> against minify-html's Rust minifier on the same folds (its CSS and JS minification left off for a like-for-like comparison), the pure-Python htmlmin
>
> — [turbohtml.readthedocs.io/en/stable/development/performance.html](https://turbohtml.readthedocs.io/en/stable/development/performance.html)

> daring fireball (10 kB) 8.52 kB 31.1 µs 6.42 kB (0.75x) 1.18 ms (37.8x ±12%) 7.94 kB (0.93x) 80.8 µs (2.6x ±24%) 7.39 kB (0.87x) 661 µs (21.3x ±17%) 8.55 kB (1.003x) 1.12 ms (36.0x ±17%) 8.32 kB (0.98x) 110 ms (3534x ±17%)
>
> — [turbohtml.readthedocs.io/en/stable/development/performance.html](https://turbohtml.readthedocs.io/en/stable/development/performance.html)

> whatwg spec (235 kB) 208 kB 1.64 ms 199 kB (0.96x) 2.81 ms (1.8x ±12%) 203 kB (0.97x) 1.92 ms (1.2x ±14%) 227 kB (1.09x) 32.6 ms (19.9x ±13%) 210 kB (1.01x) 21.5 ms (13.2x ±16%) 210 kB (1.01x) 145 ms (88.1x ±14%)
>
> — [turbohtml.readthedocs.io/en/stable/development/performance.html](https://turbohtml.readthedocs.io/en/stable/development/performance.html)

> minify-html folds more aggressively for roughly three to ten percent smaller
>
> — [turbohtml.readthedocs.io/en/stable/development/performance.html](https://turbohtml.readthedocs.io/en/stable/development/performance.html)

</details>
