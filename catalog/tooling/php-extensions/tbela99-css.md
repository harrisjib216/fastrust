# tbela99/css (CSS parser and minifier extension for PHP)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered PHP extensions](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust (PHP extension, port of the @tbela99/css-parser JavaScript library)` · `MIT` · 🟢 active

> A Rust CSS parser, validator and minifier for PHP; 20-49x faster than PHP's CSS parsers but no faster than its regex minifiers, against which it wins on output size.

| | |
|---|---|
| **Beats** | matthiasmullie/minify, the usual Composer CSS minifier; also wikimedia/minify, sabberworm/php-css-parser and scssphp |
| **Claimed result** | Total time to minify the @tbela99/css-parser benchmark files: tbela99/css 145.97 ms (default) and 58.91 ms (fastMode) vs matthiasmullie/minify 146.94 ms, wikimedia/minify 24.95 ms, sabberworm/php-css-parser 2931.82 ms, scssphp 7109.52 ms. Time ratios against the default mode: ×1.01, ×0.17, ×20.08, ×48.70. Output 2,276,663 bytes (default) vs 2,690,691 (matthiasmullie) and 2,688,605 (wikimedia) |
| **Workload** | Minify a set of real-world stylesheets with each library at default settings; each file and library warmed once, then timed for at least 300 ms and 5 iterations, mean time summed over files. |
| **Metric** | time (total minification time) and output size |
| **Toolchain** | tbela99/css 2.4.0 extension; PHP version not stated |
| **Measured** | 2026 |
| **Last commit** | 2026-12-07 |
| **Platforms** | Supported PHP versions on Linux x86_64/arm64 (glibc, NTS and ZTS) and other prebuilt targets via PIE |
| **Install** | pie install tbela99/css |
| **Links** | [repository](https://github.com/tbela99/css) · [documentation](https://tbela99.github.io/css/docs) · [benchmark](https://github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330b/files/performance.md) |

## Verdict

It is far faster than PHP's CSS parsers (20x sabberworm/php-css-parser, 49x scssphp), but not than PHP's minifiers: in its default mode it takes 145.97 ms against 146.94 ms for matthiasmullie/minify, fastMode is about 2.5x faster than that (derived from page data), and wikimedia/minify is faster still at 24.95 ms. Its edge over the minifiers is output size (2,276,663 against about 2.65-2.69 MB), not speed.

**Why tier C:** First-party; the benchmark is in the repository with per-library settings and a warmup rule, but no hardware or PHP version is given.

## Use it when

- You parse, validate or transform CSS in PHP (sabberworm/php-css-parser-style work), where the gain is 20x or more
- You want smaller minified output (nesting, shorthand and colour optimisations) at about the cost of matthiasmullie/minify

## Skip it when

- You only need fast minification: wikimedia/minify is faster and is pure PHP
- You can't install PHP extensions on your hosting

## How it is fast

It tokenises and parses CSS into a typed tree in native code and prints it, where sabberworm/php-css-parser and scssphp build their trees in PHP objects. The regex minifiers skip the tree entirely, which is why they match or beat it on time while producing larger output.

## What it costs

- A native extension instead of a Composer package; version 2 has a new API (the 0.x line was pure PHP)
- fastMode trades much of the size reduction for speed (2,616,419 bytes)

## Problems with the evidence

- No hardware or PHP version given for the benchmark
- The libraries do different amounts of work; the extension also removes license comments that some minifiers keep

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> CSS parser, validator, minifier and renderer for PHP: a native extension written in Rust, the port of
>
> — [github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330…](https://github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330b/README.md)

> * **Extremely fast** - the parser is among the fastest parsers available. large files are parsed in ms.
>
> — [github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330…](https://github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330b/README.md)

> | [wikimedia/minify - 2.12.0](https://github.com/wikimedia/minify) | 2,688,605 bytes | -20.1% | ×1.18 | 24.95 ms | ×0.17 |
>
> — [github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330…](https://github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330b/files/performance.md)

> | [tbela99/css (fast) - 2.4.0](https://github.com/tbela99/css) | 2,616,419 bytes | -22.2% | ×1.15 | 58.91 ms | ×0.40 |
>
> — [github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330…](https://github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330b/files/performance.md)

> | [tbela99/css - 2.4.0](https://github.com/tbela99/css) | 2,276,663 bytes | -32.3% | ×1.00 | 145.97 ms | ×1.00 |
>
> — [github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330…](https://github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330b/files/performance.md)

> | [matthiasmullie/minify - 1.3.76](https://github.com/matthiasmullie/minify) | 2,690,691 bytes | -20.0% | ×1.18 | 146.94 ms | ×1.01 |
>
> — [github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330…](https://github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330b/files/performance.md)

> | [sabberworm/php-css-parser - 9.5.0](https://github.com/MyIntervals/PHP-CSS-Parser) | 2,664,390 bytes | -20.8% | ×1.17 | 2931.82 ms | ×20.08 |
>
> — [github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330…](https://github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330b/files/performance.md)

> | [scssphp/scssphp - 2.1.0](https://github.com/scssphp/scssphp) | 2,730,000 bytes | -18.8% | ×1.20 | 7109.52 ms | ×48.70 |
>
> — [github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330…](https://github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330b/files/performance.md)

> every (file x library) benchmark runs once to warm up (autoloading, caches), then for at least 300 ms and 5 iterations.
>
> — [github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330…](https://github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330b/files/performance.md)

> Every library runs with its default settings: some keep the license comments (`/*! ... */`), the extension removes them.
>
> — [github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330…](https://github.com/tbela99/css/blob/0c50b4a6aea625d680368589ab432ee447d8330b/files/performance.md)

</details>
