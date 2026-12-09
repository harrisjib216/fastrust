# Selma (lol_html HTML sanitizer and rewriter for Ruby)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Ruby gems](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust (lol_html; Ruby extension through magnus and rb-sys)` · `MIT` · 🟢 active

> An HTML sanitizer and CSS-selector rewriter for Ruby on Cloudflare's streaming lol_html; 8-28x faster than the sanitize gem and 3.8-6.9x faster than Nokogiri rewrites.

| | |
|---|---|
| **Beats** | The sanitize gem (Nokogiri-based, the usual Ruby HTML sanitizer) with its RELAXED config, and Nokogiri (libxml2) for CSS-selector rewriting |
| **Claimed result** | Sanitization vs sanitize (RELAXED): 25,309-byte document 1277.9 vs 157.6 i/s (8.11x slower), 86,686 bytes 333.0 vs 40.0 (8.32x), 7,172,510 bytes 3.963 vs 0.141 i/s (28.03x). Rewriting vs Nokogiri: 3.79x, 4.89x and 6.88x slower than Selma; Nokolexbor 1.27x faster than Selma on the small input and 2.53x slower on the large one |
| **Workload** | benchmark-ips (30 s runs) on three HTML documents of 25 KB, 87 KB and 7.2 MB: full sanitization with each library's RELAXED config, and a rewrite that changes link hrefs, appends a div after each span and removes images. |
| **Metric** | throughput |
| **Hardware** | Apple Silicon Mac (arm64-darwin23; model not stated) |
| **OS** | macOS |
| **Toolchain** | Ruby 3.3.0; Selma on Cloudflare's lol_html via magnus |
| **Measured** | 2024-07-15 |
| **Last commit** | 2026-11-30 |
| **Platforms** | CRuby 3.2 to 4.x; precompiled native gems for common platforms |
| **Install** | gem 'selma' (Selma::Rewriter.new(sanitizer: Selma::Sanitizer.new(Selma::Sanitizer::Config::RELAXED)).rewrite(html)) |
| **Links** | [repository](https://github.com/gjtorikian/selma) · [documentation](https://rubygems.org/gems/selma) · [benchmark](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md) |

## Verdict

Sanitizing with equivalent RELAXED configs, Selma runs 8.11x faster than sanitize on a 25 KB document, 8.32x on 87 KB and 28.03x on 7.2 MB. For select-and-rewrite it is 3.79x to 6.88x faster than Nokogiri; Nokolexbor, a C (lexbor) parser, beats it on the two smaller inputs and loses on the 7.2 MB one.

**Why tier C:** First-party; the harness and inputs are in the repository and the Ruby version is stated, but the machine is given only as arm64-darwin23 and the README results date from July 2024 on Ruby 3.3.0.

## Use it when

- You sanitize user-supplied HTML (comments, Markdown output) with sanitize or Loofah and it shows in profiles
- You apply simple selector-based rewrites (rewrite links, strip tags, add attributes) to large documents

## Skip it when

- You need DOM queries that look ahead, at siblings or at parents: a streaming rewriter can't
- Small documents where Nokolexbor is already faster for rewriting

## How it is fast

lol_html is a streaming rewriter: it tokenises HTML once, matches CSS selectors as tags stream past, and writes output without ever building a DOM. sanitize and Nokogiri parse the whole document into a libxml2 tree, wrap nodes as Ruby objects and walk them in Ruby, so their cost grows faster with document size, which is why the gap widens to 28x on the 7.2 MB input.

## What it costs

- Streaming model: handlers see one element at a time and can't inspect the rest of the document
- A native extension in place of the widely used Nokogiri stack

## Problems with the evidence

- First-party numbers from Ruby 3.3.0 on an unnamed Apple Silicon machine; not rerun for current releases
- Selma's RELAXED config mirrors sanitize's, but the two sanitizers are separate implementations whose output is not guaranteed identical

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-09</summary>

> It's mostly an idiomatic wrapper around Cloudflare's [lol-html](https://github.com/cloudflare/lol-html) project.
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md)

> input size = 25309 bytes, 0.03 MB
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md)

> ruby 3.3.0 (2023-12-25 revision 5124f9ac75) [arm64-darwin23]
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md)

> selma-sm: 1277.9 i/s sanitize-sm: 157.6 i/s - 8.11x slower
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md)

> input size = 86686 bytes, 0.09 MB
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md)

> selma-md: 333.0 i/s sanitize-md: 40.0 i/s - 8.32x slower
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md)

> input size = 7172510 bytes, 7.17 MB
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md)

> sanitize-lg 0.141 (± 0.0%) i/s - 5.000 in 35.426127s selma-lg 3.963 (± 0.0%) i/s - 119.000 in 30.037386s
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md)

> sanitize-lg: 0.1 i/s - 28.03x slower
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md)

> nokolexbor-sm: 3033.1 i/s selma-sm: 2386.3 i/s - 1.27x slower nokogiri-sm: 800.5 i/s - 3.79x slower
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md)

> nokogiri-md: 85.0 i/s - 4.89x slower
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md)

> selma-lg: 5.5 i/s nokolexbor-lg: 2.2 i/s - 2.53x slower nokogiri-lg: 0.8 i/s - 6.88x slower
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/README.md)

> Sanitize.document(html, Sanitize::Config::RELAXED)
>
> — [github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b5…](https://github.com/gjtorikian/selma/blob/afdb63cfc8deb37086024d6759219264b598c3d2/test/benchmark.rb)

</details>
